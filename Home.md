Welcome to the noVNC wiki!
•	IP 1: 10.241.62.153
•	IP 2: 10.241.62.144
•	IP 3: 10.241.62.151
•	IP 4: 10.241.62.152
wuotu1Iocheegi6u

./utils/novnc_proxy --vnc 10.241.62.153:5900 --listen 6090 &
./utils/novnc_proxy --vnc 10.241.62.152:5900 --listen 6091 &
./utils/novnc_proxy --vnc 10.241.62.151:5900 --listen 6092 &
./utils/novnc_proxy --vnc 10.241.62.144:5900 --listen 6093