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

You could do all the following setup by plugging in a screen and keyboard, but since we're not going to have that available in the car, I find it best to log in via SSH.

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

Plug in the RTLSDR and the GPS receiver, and reboot (`sudo reboot`). 

## Testing the RTLSDR and GPS Receiver
SSH back into the RPi.

Test the RTLSDR using rtl_test. Ctrl-C to stop the testing.
```console
$ rtl_test
Found 1 device(s):
  0:  Nooelec, NESDR SMArt v5, SN: 00000001

Using device 0: Generic RTL2832U OEM
Detached kernel driver
Found Rafael Micro R820T tuner
Supported gain values (29): 0.0 0.9 1.4 2.7 3.7 7.7 8.7 12.5 14.4 15.7 16.6 19.7 20.7 22.9 25.4 28.0 29.7 32.8 33.8 36.4 37.2 38.6 40.2 42.1 43.4 43.9 44.5 48.0 49.6 
[R82XX] PLL not locked!
Sampling at 2048000 S/s.

Info: This tool will continuously read from the device, and report if
samples get lost. If you observe no further output, everything is fine.

Reading samples in async mode...
Allocating 15 zero-copy buffers
lost at least 76 bytes
^CSignal caught, exiting!

User cancel, exiting...
```

Test the GPS output using `cat /dev/ttyACM0`:
```console
$ cat /dev/ttyACM0
$GPRMC,013316.00,A,3443.00000,S,13841.00000,E,0.089,,250424,,,D*67

$GPVTG,,T,,M,0.089,N,0.164,K,D*24

$GPGGA,013316.00,3443.00000,S,13841.00000,E,2,07,1.54,103.1,M,-2.8,M,,0000*5A

$GPGSA,A,3,03,21,02,31,04,16,28,,,,,,2.98,1.54,2.56*09

$GPGSV,3,1,10,02,35,339,38,03,70,193,43,04,54,245,36,06,05,213,25*73

$GPGSV,3,2,10,16,15,046,26,21,24,353,38,26,27,080,19,28,20,138,29*7F

$GPGSV,3,3,10,31,50,127,38,50,48,340,38*75

... Ctrl-C to exit.
```

## Setup Chasemapper
Setup the required directories with:

```console
mkdir -p ~/chasemapper/log_files
mkdir -p ~/Maps
curl -o ~/chasemapper/horusmapper.cfg https://raw.githubusercontent.com/projecthorus/chasemapper/master/horusmapper.cfg.example
```

### Configuration

Edit the horusmapper.cfg file with `nano ~/chasemapper/horusmapper.cfg`. I changed:
* `default_profile` to 2 (which is the Horus Binary profile)
* In the `[serial]` section changed `gps_port` to `/dev/ttyACM0`
* In the `[predictor]` section, changed `model_download` to `python3 -m cusfpredict.gfs --lat=-33 --lon=139 --latdelta=10 --londelta=10 -f 24 -m 0p50 -o gfs` (which is appropriate for the Adelaide area)
* In the `[offline_maps]` section, set `tile_server_enabled` to `True`
* In the `[offline_maps]` section, comment out the `tile_server_path` that points to `/home/pi/Maps`, and uncomment the one lower down pointing to `/opt/chasemapper/Maps`
* In the `[habitat]` section, set `habitat_call` to `CHASEBOX`

You can grab a modified horusmapper.cfg file with the above changes by running:
```console
curl -o ~/chasemapper/horusmapper.cfg curl -o test.cfg https://gist.githubusercontent.com/darksidelemm/323872f897881845e5e68315fd563833/raw/bc0895ef9cc0c144b98cad6d6744cc58fb27730c/horusmapper.cfg
```
... though please change the `habitat_call` setting!!!

### Offline Maps (Offline)
There's some notes on offline map downloading here: https://github.com/projecthorus/chasemapper?tab=readme-ov-file#offline-mapping

If you have downloaded maps, these need to be placed into the /home/pi/Maps/ directory.

### Startup

Download and startup the chasemapper docker container with the multi-line command:
```console
docker run \
  -d \
  -t \
  --name chasemapper \
  --restart="always" \
  --device=/dev/ttyACM0 \
  --network=host \
  -v ~/chasemapper/horusmapper.cfg:/opt/chasemapper/horusmapper.cfg:ro \
  -v ~/chasemapper/log_files/:/opt/chasemapper/log_files/ \
  -v ~/Maps/:/opt/chasemapper/Maps/ \
  ghcr.io/projecthorus/chasemapper:latest
```

The log output from the docker image can be checked for errors using:
```console
docker logs chasemapper
```

Confirm the chasemapper web interface is accessible by visiting http://<your_pi_ip>:5001 in a web browser.

Things worth testing now:
* Confirm the chase car position is appearing on the map (this will require GPS lock).
* Confirm you can download a GFS model. (The 'Current Model' text should change to 'Started Downloader'). It may take quite a while for the GFS model to download, and depending on how broken the NOMADS grib-filter is on any particular day it may fail altogether. After a while it should change to something like `2024042418z (Offline)`
* If you have added any offline map layers, check you can select them from the map layer list.

If you need to change any configuration settings, you can restart chasemapper with `docker restart chasemapper`





