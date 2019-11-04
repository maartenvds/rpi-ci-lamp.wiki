## Method

Make sure you can scan networks:
```
sudo iwlist wlan0 scan
```
You should be able to see 'eduroam' in the output of the command somewhere.

Add to /etc/wpa_supplicant/wpa_supplicant.conf:
```
network={
    ssid="eduroam"
    scan_ssid=1
    key_mgmt=WPA-EAP
    proto=RSN
    eap=PEAP
    phase2="auth=MSCHAPV2"
    identity="your username"
    password="your password"
}
```
Add to /etc/network/interfaces
```
wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```

Restart network manager:
```
sudo /etc/init.d/networking restart
```

If  hostname resolution does not work, you can set static nameserver addresses by appending the following to /etc/dhcpcd.conf

```
interface wlan0
static domain_name_servers=10.151.0.105 10.151.0.106 8.8.8.8
```

## Personal notes

To be able to access the rpi without wifi, use a cable. The demo setup has a static ip: 10.123.1.6, username and password are the default (pi, raspberry).