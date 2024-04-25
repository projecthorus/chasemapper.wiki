Some notes made while setting up a RPi3 for a visitor to use on an upcoming balloon launch.

## Hardware
* Raspberry Pi 3B
* RTLSDR (NESDR Smart V5)
* GPS Receiver (some kind of uBlox receiver, appears as /dev/ttyACM0)

## Installing Raspbian
* I used the [Raspberry Pi Imager](https://core-electronics.com.au/guides/raspberry-pi-imager/)
* I used the Raspbian 32-bit Lite OS (available from the Operating system selection, under "Raspberry Pi OS (Other)".
* Within the Imager options (gear icon) I also configured:
  * Enabled SSH, and set the user to `pi` and password to `raspberry`.
  * Enabled WiFi, and configured my home wifi network. The RPi3 only does 2.4 GHz WiFi.
  * Set the hostname to `chasebox` (so I can spot the RPi easily on my DHCP server)
* I then wrote the image to a 32GB Sandisk Pro MicroSD Card

## RPi Initial Setup
* Found the RPi's IP address from my local DHCP server info.
* SSH'd into the RPi from another machine (`ssh pi@ip-address`). If you're lucky then hostname lookup might work and you can use `ssh pi@chasebox.local`

Update APT repositories and upgrade any out-of-date packages:
```console
sudo apt-get update
sudo apt-get upgrade
```

Install the packages we need for HorusBinary:
```console
sudo apt-get install cmake build-essential libusb-1.0-0-dev git python3-venv python3-crcmod python3-requests python3-pip sox bc rtl-sdr libatlas-base-dev libopenblas-dev
```

Install docker (which we need for Chasemapper):
```console
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

Setup some permissions required for the pi user to be able to access serial ports, docker, and the RTLSDR:
```console
sudo usermod -aG docker $(whoami)
sudo usermod -aG dialout $(whoami)
sudo wget -O /etc/udev/rules.d/20-rtlsdr.rules https://raw.githubusercontent.com/osmocom/rtl-sdr/master/rtl-sdr.rules
```

Plug in the RTLSDR and the GPS receiver, and reboot. 




