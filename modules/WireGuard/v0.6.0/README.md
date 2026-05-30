# WireGuard installer v0.6.0

Рекомендований installer для швидкого VPN на новому VPS.

## Файл

```bash
wireguard-install.sh
```

## Запуск

```bash
chmod +x wireguard-install.sh
sudo bash ./wireguard-install.sh
```

## Підтримувані ОС

- Ubuntu 22.04+
- Debian 11+
- AlmaLinux / Rocky Linux / CentOS 9+
- Fedora

## Особливості

- WireGuard kernel module або BoringTun userspace mode для контейнерів.
- Генерація клієнтського `.conf`.
- QR-код через `qrencode`.
- DNS: system, Google, Cloudflare, OpenDNS, Quad9, Gcore, AdGuard, custom resolvers.
- Firewall через `firewalld` або `iptables` service.
- IPv4 forwarding, IPv6 forwarding при наявності IPv6.

## Production notes

- Порт за замовчуванням: UDP `51820`.
- Клієнтський subnet: `10.7.0.0/24`.
- Після встановлення перевірити:

```bash
systemctl status wg-quick@wg0 --no-pager
wg show
ss -tulpen | grep 51820
```

## Клієнтські файли

`.conf` створюється в каталозі запуску скрипта.
