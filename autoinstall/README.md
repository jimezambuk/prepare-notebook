# Autoinstall

This section includes scripts to install basic Ubuntu Desktop on Buk developer's notebooks using [Autoinstall](https://canonical-subiquity.readthedocs-hosted.com/en/latest/intro-to-autoinstall.html) facility.

This are its main features:

1. It focus on operative system installation, not in software installation.
2. It deletes the data on the whole disk.
3. Define environment values for user:
   * UI language
   * Locale
   * Timezone
   * Keyboard layout
4. Install non-free codecs and drivers.
5. Creates a `buk` user.
6. Set the hostname (based on the `service tag`).
7. Add corporative WiFi networks (optional).
8. Creates an encrypted disk layout.
9. Forces the password change of `buk` after first login.
10. Set a swap file with size according the physical RAM amount.
11. Starts default firewall with no rules.
12. Remove installation artifacts.

## Usage

1. Boot Ubuntu's installation media
2. Connect to wired/WiFi network
3. Select Autoinstall instalation method
4. Select the desired Autoinstall configuration file
    - Copy the file on USB drive
    - Access it using a HTTP server
5. Enjoy!

After installation finishes, the system reboots.  Login into the newly installed operative system using the following values.

1. LUKS disk password: `HeyWelcomeBuk`
2. `buk` user's password' is `FirstTime`.  You must change it after login.

### After first login

Follow the next configuration steps.

1. Change the LUKS disk password.

```bash
$ sudo cryptsetup luksChangeKey /dev/nvme0n1p3
```

If you used a diferent partition's schema (root and home), check the disks/partitions using LUKS.

```bash
$ sudo blkid | grep crypto_LUKS
```

And check the count of password asignated to slots.

```bash
$ sudo cryptsetup luksDump /dev/nvme0n1p3
```

## Customization

### Environment

| Key | Possible values |
| --- | --- |
| `locale` | UI language and locale | `en_US.UTF-8` |
| `timezone` | `America/Bogota`, `America/Santiago`, `America/Mexico_City`, `America/Lima` |
| `keyboard` | English international with dead keys: `layout: us, toggle: null, variant: intl` |

### Networks

| Key | Possible values |
| --- | --- |
| `access-points:` <br /> &nbsp;&nbsp;`CHANGE-SID:` <br /> &nbsp;&nbsp;&nbsp;&nbsp;`password:` | Replace `CHANGE-SID` with you WiFi's name and `CHANGE-PASSWORD` with your network's password |

### Storage

| Key | Possible values |
| --- | --- |
| `disk0/partition-0` is `/boot/efi`,<br /> `disk1/partition-1` is `/boot`,<br /> `buk-lv-root` is `/`,<br /> `buk-lv-home` is `/home` | Check the proposed `size` values: <br /><br /> 1. `1G` <br /> 2. `2G` <br /> 3. `350G` <br /> 4. Remaining space |

## Disk layout

| Id | Type | Size | Description |
| --- | --- | --- | --- |
| 0 | FAT32 | 1 GB | EFI Partition |
| 1 | EXT4 | 2 GB | `/boot` |
| 2 | LUKS/LVM | * | Encrypted partition |

The encrypted partition (`dm_crypt-0`) has a Volume Group (`buk-vg`) with the following logical volumes.

| Id | Type | Size | Description |
| --- | --- | --- | --- |
| `buk-lv-root` | EXT4 | 350 GB | Root Partition |
| `buk-lv-home` | EXT4 | * | Home Partition |


## Resources

- [Autoinstall oficial documentation](https://canonical-subiquity.readthedocs-hosted.com/en/latest/intro-to-autoinstall.html).
