# Setup

## Prepare RPI
1. Create SD with Raspbian Lite.
2. Enable SSH by creating `ssh` file in /boot/ partition.
2. Boot and update system.
```
sudo apt-get update
sudo apt-get upgrade
```

## Setting WiFi
1. Edit `/etc/network/interfaces` and add
```
allow-hotplug wlan0
iface wlan0 inet manual
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```
2. Create `/etc/wpa_supplicant/wpa_supplicant.conf` and make it look like this:
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=0
update_config=1

network={
    ssid="network SSID"
    psk="network passkey"
    proto=RSN
    key_mgmt=WPA-PSK
    pairwise=CCMP
}
```
## Install GUI and VNC (optional)
On your choice, for example - Pixel
```
sudo apt-get install raspberrypi-ui-mods
```
### Setting VNC
1. Instal RealVNC:
```
sudo apt-get install realvnc-vnc-server realvnc-vnc-viewer
```
2. Enable VNC in `raspi-config`.
3. Go to `/root/.vnc/config.d/vncserver-x11` and add `Authentication=VncAuth`.
4. Set VNC password with `sudo vncpasswd -service`.

## Build OpenCV
Actual instruction was [here](https://www.pyimagesearch.com/2017/09/04/raspbian-stretch-install-opencv-3-python-on-your-raspberry-pi/).