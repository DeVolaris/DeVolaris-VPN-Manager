# DeVolaris VPN Manager v1.0.1

Єдиний Bash-пакет для встановлення та супроводу VPN-серверів через верхнє меню:

- **OpenVPN v3.2.6** — рекомендована OpenVPN-гілка.
- **WireGuard v0.6.0** — рекомендований сучасний варіант для нових VPS.
- **OpenVPN v3.0.8** — legacy compatibility mode для старіших систем.

## Головний файл

```bash
git clone https://github.com/DeVolaris/DeVolaris-VPN-Manager.git && \
  cd DeVolaris-VPN-Manager && chmod +x vpnmanager-install.sh && \
  bash vpnmanager-install.sh
```

або 

```bash
wget https://raw.githubusercontent.com/DeVolaris/DeVolaris-VPN-Manager/refs/heads/main/vpnmanager-install.sh -O vpnmanager-install.sh && \
  bash vpnmanager-install.sh
```

Скрипт є автономним: він містить embedded payload-и OpenVPN/WireGuard у base64, витягує їх у `/tmp/dev-vpn-manager`, перевіряє `SHA256`, виконує `bash -n` і тільки після цього запускає вибраний installer/manager.

## Структура пакета

```text
DeVolaris-VPN-Manager/
├── README.md
├── VPN_INSTALLERS_AUDIT_REPORT.md
├── MANIFEST.SHA256
├── vpnmanager-install.sh
└── modules/
    ├── README.md
    ├── OpenVPN/
    │   ├── README.md
    │   ├── v3.2.6/
    │   │   ├── README.md
    │   │   └── openvpn-install.sh
    │   └── v3.0.8/
    │       ├── README.md
    │       └── openvpn-install.sh
    └── WireGuard/
        ├── README.md
        ├── v0.6.0/
        │   ├── README.md
        │   └── wireguard-install.sh
        └── file/
            ├── README.md
            └── boringtun-v0.6.0-x86_64-unknown-linux-musl.tar.gz
```

## Верхнє меню

```text
1) OpenVPN install / management
2) WireGuard install / management
3) Diagnostics / status
4) Extract and verify embedded installers only
5) About / versions / SHA256
0) Exit
```

## Підменю OpenVPN

```text
1) Install / manage OpenVPN [recommended, upstream v3.2.6]
   - first run: install server + first client
   - installed server: add client / revoke client / remove OpenVPN
2) Show OpenVPN status
3) List OpenVPN clients
4) Show OpenVPN paths
5) Run legacy OpenVPN installer/manager [v3.0.8, compatibility only]
0) Back
```

## Підменю WireGuard

```text
1) Install / manage WireGuard [upstream v0.6.0]
   - first run: install server + first client
   - installed server: add client / remove client / remove WireGuard
2) Show WireGuard status
3) List WireGuard clients
4) Show WireGuard paths
0) Back
```

## Підтримувані ОС

Актуальні payload-и орієнтовані на:

- Ubuntu 22.04+
- Debian 11+
- AlmaLinux / Rocky Linux / CentOS 9+
- Fedora

Legacy OpenVPN v3.0.8 залишений окремо для compatibility-mode, але для нового production VPS рекомендовано WireGuard v0.6.0 або OpenVPN v3.2.6.

## Запуск

```bash
chmod +x vpnmanager-install.sh
sudo bash ./vpnmanager-install.sh
```

Або без зміни прав:

```bash
sudo bash vpnmanager-install.sh
```

## Рекомендований сценарій

### Новий VPS / найкраща швидкість

```text
Main menu → 2 → 1
```

Встановлює або відкриває management-меню WireGuard.

### Сумісність із legacy-клієнтами або TCP

```text
Main menu → 1 → 1
```

Встановлює або відкриває management-меню OpenVPN v3.2.6.

## Де створюються клієнтські конфіги

Клієнтські файли створюються в каталозі, де лежить `vpnmanager-install.sh`:

- OpenVPN: `client.ovpn`, `name.ovpn`
- WireGuard: `client.conf`, `name.conf`

## Основні системні шляхи

### OpenVPN

```text
/etc/openvpn/server/server.conf
/etc/openvpn/server/easy-rsa/
/etc/openvpn/server/client-common.txt
/etc/systemd/system/openvpn-iptables.service
/etc/sysctl.d/99-openvpn-forward.conf
```

### WireGuard

```text
/etc/wireguard/wg0.conf
wg-quick@wg0.service
/etc/systemd/system/wg-iptables.service
/etc/sysctl.d/99-wireguard-forward.conf
/etc/systemd/system/wg-quick@wg0.service.d/boringtun.conf
```

## Логи

```text
/var/log/dev-vpn-manager/dev-vpn-manager.log
```

## Production checklist

Перед запуском:

```bash
bash -n vpnmanager-install.sh
sudo bash vpnmanager-install.sh
```

Після встановлення:

```bash
systemctl status wg-quick@wg0 --no-pager
systemctl status openvpn-server@server --no-pager
ss -tulpen | grep -E '1194|51820|openvpn|wg'
```

Перевірити хмарний firewall/security group:

- WireGuard: UDP `51820` за замовчуванням.
- OpenVPN: UDP/TCP `1194` за замовчуванням.

## Важливо

- Запускати тільки через `bash`, не через `sh`.
- Для install/remove потрібні `root` або `sudo`.
- `/dev/net/tun` має бути доступний на VPS/container host.
- `modules/` містить окремі source-копії для аудиту, ручного запуску та maintenance. Основний `vpnmanager-install.sh` використовує embedded verified payloads.
