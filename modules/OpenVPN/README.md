# modules/OpenVPN/

Каталог OpenVPN містить дві версії `openvpn-install.sh`:

- `v3.2.6/` — рекомендована гілка для нових VPS.
- `v3.0.8/` — legacy compatibility mode.

## Рекомендація

Для нового production-сервера використовуйте:

```bash
sudo bash ../../vpnmanager-install.sh
# Main menu → 1 → 1
```

Або вручну:

```bash
cd v3.2.6
sudo bash ./openvpn-install.sh
```

## Функції OpenVPN installer

При першому запуску:

- визначення ОС;
- вибір IPv4/IPv6;
- NAT/public IP detection;
- вибір UDP/TCP;
- вибір порту;
- вибір DNS;
- створення першого клієнта;
- встановлення OpenVPN, EasyRSA, firewall rules;
- генерація `.ovpn`.

При повторному запуску:

- додати клієнта;
- відкликати клієнта;
- видалити OpenVPN;
- вийти.
