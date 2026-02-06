# Jetson-Nano-AX200-Tutorial
Archived build notes and troubleshooting guide for compiling Intel AX200 (iwlwifi backport) on NVIDIA Jetson Nano (L4T 32.7.2, kernel 4.9.253).

---

# Intel AX200 (iwlwifi backport) on Jetson Nano — build & archive notes

> If you’re reading this again, it means one thing:  
> you once made it work… and then forgot how.  
> This file exists to save future you from repeating the same mistakes.

## Purpose of this document

This repository is a personal archive of the trial-and-error process involved in getting an Intel AX200 working on a Jetson Nano running Ubuntu 20.04 with overclock enabled.

The original idea came from Hypergeek, but in practice it was not a one-shot or one-step setup. Many unexpected issues showed up along the way, including kernel header problems, build tree mismatches, permission errors, and gaps in existing documentation.

These notes are mainly for future reference. They record what was tried, what failed, why it failed, and what finally worked, so the same debugging process does not have to be repeated again.

---

## Target environment

- Device: NVIDIA Jetson Nano
- Kernel (running): `4.9.253`
- Jetson Linux / L4T: `32.7.2`
- Architecture: `aarch64`
- Wi-Fi chipset: Intel AX200

You can confirm your kernel with:
```bash
uname -r
````

---

## 1. Install required build dependencies

These are required for both kernel tooling and the iwlwifi backport build system.

```bash
sudo apt update
sudo apt install -y \
  build-essential \
  bc \
  flex \
  bison \
  libssl-dev \
  libelf-dev
```

---

## 2. Clone iwlwifi backport source

```bash
cd ~
git clone --single-branch --branch release/core45 \
  https://git.kernel.org/pub/scm/linux/kernel/git/iwlwifi/backport-iwlwifi.git
cd backport-iwlwifi
```

---

## 3. Verify kernel modules directory

Before doing anything else, confirm what kernel trees exist on the system.

```bash
uname -r
ls -l /lib/modules
ls -l /lib/modules/$(uname -r)
ls -la /lib/modules/$(uname -r) | egrep 'build|source'
```

Typical Jetson Nano setup shows:

* `/lib/modules/4.9.253`
* `/lib/modules/4.9.253-tegra`

---

## 4. Install Jetson kernel headers

Jetson uses NVIDIA’s L4T kernel headers, not standard Ubuntu headers.

```bash
sudo apt install -y nvidia-l4t-kernel-headers
```

Confirm installation:

```bash
ls -l /usr/src | egrep '4\.9|tegra|linux'
```

Expected directory:

```
/usr/src/linux-headers-4.9.253-tegra-ubuntu18.04_aarch64
```

---

## 5. IMPORTANT: Fix the kernel build tree symlink

The headers package **does not expose the kernel tree at the top level**.
The real kernel source lives inside the `kernel-4.9/` subdirectory.

Correct target:

```
/usr/src/linux-headers-4.9.253-tegra-ubuntu18.04_aarch64/kernel-4.9
```

Fix symlinks:

```bash
sudo ln -sfn \
  /usr/src/linux-headers-4.9.253-tegra-ubuntu18.04_aarch64/kernel-4.9 \
  /lib/modules/$(uname -r)/build

sudo ln -sfn \
  /usr/src/linux-headers-4.9.253-tegra-ubuntu18.04_aarch64/kernel-4.9 \
  /lib/modules/$(uname -r)/source
```

Verify:

```bash
ls -l /lib/modules/$(uname -r)/build/Makefile
```

If `Makefile` does not exist → the build tree is wrong.

---

## 6. Why `make prepare` fails on Jetson headers (important context)

Running:

```bash
make olddefconfig
make prepare modules_prepare
```

often fails with errors like:

```
drivers/net/ethernet/nvidia/Kconfig: can't open eqos/Kconfig
```

This is **not your fault**.

The NVIDIA kernel headers package is **incomplete for full Kconfig regeneration**.
It is sufficient for external modules, but **not sufficient to regenerate configs**.

Because of this, the correct approach is:

**Do NOT run `make prepare` on this tree**
**Use an existing prepared kernel build tree instead**

---

## 7. Use the `4.9.253-tegra` build tree instead

Jetson Nano ships with a prepared kernel tree for the `-tegra` variant.

Use it directly as `KLIB_BUILD`.

```bash
cd ~/backport-iwlwifi
make \
  KLIB=/lib/modules/4.9.253 \
  KLIB_BUILD=/lib/modules/4.9.253-tegra/build \
  defconfig-iwlwifi-public
```

---

## 8. Fix permission errors (very common)

If you see:

```
mkdir: cannot create directory '.tmp_XXXXX': Permission denied
```

It means the repo was previously touched by `sudo`.

Fix ownership:

```bash
sudo chown -R $USER:$USER ~/backport-iwlwifi
chmod -R u+rwX ~/backport-iwlwifi
rm -rf .tmp_* 2>/dev/null
```

Then rerun step 7 **without sudo**.

Rule:

* Never run `make` as root
* Only `sudo make install`

---

## 9. Apply required iwlwifi config change

Disable vendor commands (required for AX200 stability):

```bash
sed -i \
  's/CPTCFG_IWLMVM_VENDOR_CMDS=y/# CPTCFG_IWLMVM_VENDOR_CMDS is not set/' \
  .config
```

---

## 10. Build and install iwlwifi

```bash
make -j4
sudo make install
sudo depmod -a
```

Do **not reboot yet** — firmware must be installed first.

---

## 11. Install AX200 firmware (REQUIRED)

The driver will not work correctly without the proper firmware.

### Clone firmware repository

```bash
cd ~
git clone \
  https://git.kernel.org/pub/scm/linux/kernel/git/iwlwifi/linux-firmware.git \
  --branch iwlwifi-fw-2019-07-20 \
  --single-branch
```

### Install firmware

```bash
cd linux-firmware
sudo cp iwlwifi-cc-a0-48.ucode /lib/firmware/
```

Verify:

```bash
ls -l /lib/firmware/iwlwifi-cc-a0-48.ucode
```

---

## 12. Reboot

```bash
sudo reboot
```

After reboot:

```bash
dmesg | grep iwlwifi
ip link
```

You should see:

* iwlwifi loading firmware successfully
* a new wireless interface (e.g. `wlan0`)

---

## Common failure modes & diagnosis

### “kernel headers incomplete”

* `build` symlink points to wrong directory
* missing `kernel-4.9` subdirectory

### `olddefconfig` / `prepare` fails

* Expected on Jetson
* Headers package is not a full kernel tree

### Permission denied `.tmp_*`

* Repo was built with `sudo` earlier
* Fix ownership and rebuild

### iwlwifi loads but no Wi-Fi

* Firmware not installed
* Wrong `.ucode` version

---

## Final notes

* This process is **repeatable**
* No steps are optional
* Deviating from the kernel build tree used here will usually fail
* This README exists so you don’t have to rediscover that again

Good luck :)
