Інструкція з налаштування wifibroadcast + WireGuard
Схема складається з трьох пристроїв:
1. ПК з доступом до інтернету + Wi-Fi модуль (наземна станція) — роль: base
2. Міні-ПК з Wi-Fi + Ethernet (повітряна станція) — роль: relay
3. Пристрій підключений через Ethernet до relay — роль: client
Команди запуску на кожному пристрої:
--------------------------------------
На base (ПК з інтернетом):
$ ./setup.sh base
На relay (мікрокомп'ютер на дроні):
$ ./setup.sh relay
На client (пристрій з Ethernet):
$ ./setup.sh client
Інтерфейси:
- Wi-Fi інтерфейс: wlan0
- Ethernet: eth0
IP-схема:
- WireGuard тунель: 10.16.0.1 (base), 10.16.0.2 (relay)
- Ethernet: 192.168.88.1 (relay), 192.168.88.2 (client)
Протокол: Тільки UDP (TCP заблоковано)
Особливості:
- Встановлюються необхідні пакети: wireguard, iptables, wfb-ng
- Автоматично генеруються ключі WireGuard (при відсутності)
- Налаштовується NAT та форвардинг на base
- Використовується wifibroadcast у режимі send/receive для транспорту UDP
Після виконання скриптів:
- На client має з'явитись інтернет через тунель WireGuard, який транспортується через- DNS резолвінг доступний (через NAT+dnsmasq або systemd-resolved)

```
#!/bin/bash

# === Конфігурація ===
ROLE="$1"  # base | relay | client

# === Загальні функції ===
install_deps() {
  sudo apt update
  sudo apt install -y wireguard wfb-ng iproute2 iptables dnsutils net-tools
}

generate_keys() {
  if [[ ! -f privatekey ]]; then
    wg genkey | tee privatekey | wg pubkey > publickey
  fi
  echo "Private: $(cat privatekey)"
  echo "Public:  $(cat publickey)"
}

# === Наземна станція (ПК) ===
setup_base() {
  install_deps
  generate_keys

  echo "[+] Створення /etc/wfb-config.json"
  sudo tee /etc/wfb-config.json > /dev/null <<EOF
{
  "interfaces": {
    "tx": ["wlan0"],
    "rx": []
  },
  "tx": {
    "packets_per_sec": 60
  },
  "rx": {
    "enabled": false
  }
}
EOF

  echo "[+] WireGuard конфігурація (10.16.0.1)"
  read -p "Public key relay: " RELAY_PUB

  sudo tee /etc/wireguard/wg0.conf > /dev/null <<EOF
[Interface]
PrivateKey = $(cat privatekey)
Address = 10.16.0.1/24
ListenPort = 51820

[Peer]
PublicKey = $RELAY_PUB
AllowedIPs = 10.16.0.2/32
EOF

  sudo systemctl enable wg-quick@wg0
  sudo systemctl start wg-quick@wg0

  sudo iptables -t nat -A POSTROUTING -o $(ip route get 8.8.8.8 | awk '{print $5}') -j MASQUERADE
  echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward

  echo "[+] Запуск wfb-ng"
  sudo wfb-ng
}

# === Повітряна станція (міст) ===
setup_relay() {
  install_deps
  generate_keys

  echo "[+] Створення /etc/wfb-config.json"
  sudo tee /etc/wfb-config.json > /dev/null <<EOF
{
  "interfaces": {
    "tx": [],
    "rx": ["wlan0"]
  },
  "rx": {
    "enabled": true
  },
  "tx": {
    "enabled": false
  }
}
EOF

  echo "[+] WireGuard конфігурація (10.16.0.2)"
  read -p "Public key base: " BASE_PUB

  sudo tee /etc/wireguard/wg0.conf > /dev/null <<EOF
[Interface]
PrivateKey = $(cat privatekey)
Address = 10.16.0.2/24

[Peer]
PublicKey = $BASE_PUB
Endpoint = 10.5.0.1:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
EOF

  sudo systemctl enable wg-quick@wg0
  sudo systemctl start wg-quick@wg0

  echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
  sudo iptables -t nat -A POSTROUTING -o wg0 -j MASQUERADE

  echo "[+] Налаштування Ethernet (до клієнта)"
  sudo ip addr add 192.168.88.1/24 dev eth0
  sudo ip link set eth0 up

  echo "[+] Запуск wfb-ng"
  sudo wfb-ng
}

# === Клієнт (одержувач інтернету) ===
setup_client() {
  install_deps

  echo "[+] Налаштування Ethernet"
  sudo ip addr flush dev eth0
  sudo ip addr add 192.168.88.2/24 dev eth0
  sudo ip link set eth0 up

  sudo ip route add default via 192.168.88.1
  echo "nameserver 1.1.1.1" | sudo tee /etc/resolv.conf

  echo "[+] Перевірка: ping 8.8.8.8"
  ping -c 3 8.8.8.8
}

case "$ROLE" in
  base)
    setup_base
    ;;
  relay)
    setup_relay
    ;;
  client)
    setup_client
    ;;
  *)
    echo "[!] Використання: $0 {base|relay|client}"
    ;;
esac

```