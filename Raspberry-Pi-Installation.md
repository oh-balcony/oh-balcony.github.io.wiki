Download a [Raspbian image](https://www.raspberrypi.org/downloads/raspbian/) (or Raspbian Lite, which doesn't include a GUI) and follow the official installation guide to copy it to an SD card.

In short (for Linux):

    sudo dd bs=4M if=raspbian-jessie.img of=/dev/mmcblk0

where `/dev/mmcblk0` is the SD card and `raspbian-jessie.img` the unzipped Raspbian image.

Then insert the SD card into the Raspberry Pi.

### Upgrade

    sudo aptitude update
    sudo aptitude full-upgrade

### Raspberry Pi Configuration

(Timezone, GPIO, Boot, Change password, ...)

    sudo raspi-config

### Change keyboard layout (e.g. to German)

    sudo dpkg-reconfigure keyboard-configuration

### Configure Wifi

Follow the [instructions](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md). In short:

Scan for networks:

    sudo iwlist wlan0 scan

Add to the bottom of the file `/etc/wpa_supplicant/wpa_supplicant.conf`:

    network={
        ssid="The_ESSID_from_earlier"
        psk="Your_wifi_password"
    }

Then:

    sudo ifdown wlan0
    sudo ifup wlan0

To check if IP address has been assigned:

    ifconfig wlan0
