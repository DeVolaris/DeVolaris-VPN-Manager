# OpenVPN installer v3.2.6

Рекомендована OpenVPN-гілка для нового production VPS.

## Файл

```bash
openvpn-install.sh
```

## Запуск

```bash
chmod +x openvpn-install.sh
sudo bash ./openvpn-install.sh
```

## Підтримувані ОС

- Ubuntu 22.04+
- Debian 11+
- AlmaLinux / Rocky Linux / CentOS 9+
- Fedora

## Особливості

- EasyRSA `3.2.6`.
- OpenVPN road-warrior сценарій.
- UDP або TCP.
- DNS: system, Google, Cloudflare, OpenDNS, Quad9, Gcore, AdGuard, custom resolvers.
- Inline `.ovpn` генерація.
- Firewall через `firewalld` або `iptables` service.
- IPv4 forwarding, IPv6 forwarding при наявності IPv6.

## Production notes

- Рекомендований порт за замовчуванням: `1194`.
- Рекомендований протокол: `UDP`.
- Для мереж із блокуваннями можна використовувати `TCP`.
- Після встановлення перевірити:

```bash
systemctl status openvpn-server@server --no-pager
ss -tulpen | grep 1194
```

## Клієнтські файли

`.ovpn` створюється в каталозі запуску скрипта.
