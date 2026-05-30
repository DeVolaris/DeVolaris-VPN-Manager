# WireGuard auxiliary files

Каталог для допоміжних WireGuard-файлів.

## Поточний файл

```text
boringtun-v0.6.0-x86_64-unknown-linux-musl.tar.gz
```

## Призначення

BoringTun потрібен у контейнерних середовищах, коли WireGuard kernel module недоступний.

## Важливо

Поточний upstream `wireguard-install.sh` за замовчуванням завантажує BoringTun онлайн під час виконання, якщо він потрібен. Архів у цьому каталозі є локальним reference/offline artifact і не підключений автоматично до embedded payload головного `vpnmanager-install.sh`.

Для повністю offline-сценарію потрібно окремо модифікувати WireGuard installer, щоб він брав BoringTun з цього каталогу замість URL.

## Перевірка архіву

```bash
tar -tzf boringtun-v0.6.0-x86_64-unknown-linux-musl.tar.gz
sha256sum boringtun-v0.6.0-x86_64-unknown-linux-musl.tar.gz
```
