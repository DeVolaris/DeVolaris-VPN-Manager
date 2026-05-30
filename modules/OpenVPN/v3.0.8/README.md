# OpenVPN installer v3.0.8 legacy

Legacy-гілка OpenVPN installer. Залишена для compatibility-mode і старіших середовищ.

## Файл

```bash
openvpn-install.sh
```

## Запуск

```bash
chmod +x openvpn-install.sh
sudo bash ./openvpn-install.sh
```

## Коли використовувати

- потрібна сумісність зі старішими ОС;
- потрібно повторити старий deployment-сценарій;
- актуальна v3.2.6 не підходить для конкретного середовища.

## Коли не використовувати

Для нового production VPS краще використовувати OpenVPN v3.2.6 або WireGuard v0.6.0.

## Особливості

- EasyRSA `3.0.8`.
- Класична генерація `.ovpn`.
- Старіші мінімальні ОС.
- Місцями використовується `yum`, що менш бажано для нових RHEL-family систем.

## Перевірка після запуску

```bash
systemctl status openvpn-server@server --no-pager
ss -tulpen | grep 1194
```
