Download a [Raspbian image](https://www.raspberrypi.org/downloads/raspbian/) (or Raspbian Lite, which doesn't include a GUI) and follow the official installation guide to copy it to an SD card.

In short (for Linux):

    sudo dd bs=4M if=raspbian-jessie.img of=/dev/mmcblk0

where `/dev/mmcblk0` is the SD card and `raspbian-jessie.img` the unzipped Raspbian image.

Then insert the SD card into the Raspberry Pi.

## Upgrade

    sudo apt-get update
    sudo apt-get dist-upgrade

## Raspberry Pi Configuration

(Timezone, GPIO, Boot, ...)

   sudo raspi-config

## Change keyboard layout (e.g. to German)

    sudo dpkg-reconfigure keyboard-configuration

