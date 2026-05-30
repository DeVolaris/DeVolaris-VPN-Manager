# modules/WireGuard/

Каталог містить WireGuard installer v0.6.0 і допоміжний архів BoringTun.

## Рекомендація

Для нового VPS використовуйте WireGuard як основний варіант, якщо немає вимоги саме OpenVPN:

```bash
sudo bash ../../vpnmanager-install.sh
# Main menu → 2 → 1
```

Або вручну:

```bash
cd v0.6.0
sudo bash ./wireguard-install.sh
```

## Функції WireGuard installer

При першому запуску:

- визначення ОС;
- визначення необхідності BoringTun у контейнері;
- вибір IPv4/IPv6;
- NAT/public IP detection;
- вибір порту;
- створення першого клієнта;
- вибір DNS;
- встановлення WireGuard/wireguard-tools/qrencode;
- firewall rules;
- генерація клієнтського `.conf` і QR-коду.

При повторному запуску:

- додати клієнта;
- видалити клієнта;
- видалити WireGuard;
- вийти.
