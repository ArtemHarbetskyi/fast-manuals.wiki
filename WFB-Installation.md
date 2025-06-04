1. https://github.com/svpcom/wfb-ng.git
2. sudo apt install python3-all libpcap-dev libsodium-dev libevent-dev python3-pip python3-pyroute2 python3-serial python3-all-dev iw socat virtualenv debhelper dh-python build-essential python3-yaml python3-twisted -y
3. sudo apt install libudev-dev libgstrtspserver-1.0-dev
4. sudo apt install -y python3-msgpack python3-jinja2
5. sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-bad1.0-dev gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-tools gstreamer1.0-x gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-gtk3 gstreamer1.0-qt5 gstreamer1.0-pulseaudio -y

6. make deb 
7. cd db_dist && sudo dpkg -i *.deb && sudo dpkg -i *.debb
8. https://github.com/svpcom/wfb-ng/wiki/Setup-HOWTO
9. sudo update-initramfs -k all -u

***


**✅ Остаточне стабільне рішення якщо є "Operation not possible due to RF-kill": ручне rfkill unblock all через udev правило**

**🔧 Крок 1: Створити udev правило**

`sudo nano /etc/udev/rules.d/75-rfkill-unblock.rules`

`SUBSYSTEM=="rfkill", ACTION=="change", RUN+="/usr/sbin/rfkill unblock all"`

**🔄 Крок 2: Перезапусти udev**

`sudo udevadm control --reload`
`sudo udevadm trigger`

**🔁 Крок 3: Перезавантаж систему**

`sudo reboot`
