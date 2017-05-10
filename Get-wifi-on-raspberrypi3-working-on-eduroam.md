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

```