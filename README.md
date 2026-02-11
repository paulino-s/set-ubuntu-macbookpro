# set-ubuntu-macbookpro
# MacBook Linux WiFi Fix Guide: Broadcom BCM4360

This guide provides a step-by-step solution for fixing WiFi issues when installing Ubuntu on older MacBooks equipped with Broadcom chipsets (specifically BCM4360).

## Supported Hardware
This solution has been verified on:
- **Model:** MacBook Pro (Retina, 15-inch, Mid 2014)
- **WiFi Chipset:** Broadcom BCM4360 802.11ac (PCI ID: `14e4:43a0`)
- **Ubuntu Version:** 24.04 LTS

## The Kernel 6.17 Issue
Currently, the proprietary `broadcom-sta-dkms` driver (module `wl`) is **incompatible** with Linux Kernel 6.17.0-14 (included in recent Ubuntu 24.04 updates).

### Symptoms:
- Installing `broadcom-sta-dkms` fails with "error exit status 10".
- WiFi option does not appear in the network menu.
- `dkms status` shows compilation errors.

## Step-by-Step Solution

### 1. Boot with a Stable Kernel (6.11)
The fastest solution is to use Kernel 6.11, which is fully compatible with the driver.

1. Restart your computer.
2. In the GRUB boot menu, select **"Advanced options for Ubuntu"**.
3. Choose **"Ubuntu, with Linux 6.11.0-17-generic"**.

### 2. Install Drivers
Once booted into kernel 6.11, run the following commands in the terminal:

```bash
# Update package lists
sudo apt update

# Remove previous failed installations
sudo apt purge -y broadcom-sta-dkms bcmwl-kernel-source

# Install the correct driver
sudo apt install -y broadcom-sta-dkms

# Load the module manually if it doesn't activate automatically
sudo modprobe wl
```

### 3. Prevent Driver Conflicts
Ensure other drivers are not blocking the network card:

```bash
echo -e "blacklist b43\nblacklist b43legacy\nblacklist ssb\nblacklist bcm43xx\nblacklist brcmfmac\nblacklist brcmsmac" | sudo tee /etc/modprobe.d/blacklist-wifi.conf
```

## Verification
To confirm everything is working:
- `nmcli device status`: Should show `wlp3s0` (or another wifi interface) as `disconnected` or `connected`.
- `iwconfig`: Should show wireless extensions for the interface.

## Pro-Tips
- **Make Kernel 6.11 Default:** If you want the system to always boot with this kernel, edit `/etc/default/grub` and change `GRUB_DEFAULT=0` to `GRUB_DEFAULT="Advanced options for Ubuntu>Ubuntu, with Linux 6.11.0-17-generic"`, then run `sudo update-grub`.
- **No Internet Connectivity?** Use **USB Tethering** from an Android or iPhone to download the required packages if you don't have an Ethernet adapter.

---
*Contributions and reports for other MacBook models are welcome.*
