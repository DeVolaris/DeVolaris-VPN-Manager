# VPN Installer Code Audit Report

## Scope

Audited package: `vpnmanager-install-v1.0.0.zip`  
Rebuilt package: `vpnmanager-install-v1.0.1-with-readmes.zip`

## Files audited

| File | Syntax | Role |
|---|---|---|
| `vpnmanager-install.sh` | OK | Main menu wrapper with embedded payloads |
| `modules/OpenVPN/v3.2.6/openvpn-install.sh` | OK | Recommended OpenVPN installer |
| `modules/OpenVPN/v3.0.8/openvpn-install.sh` | OK | Legacy OpenVPN installer |
| `modules/WireGuard/v0.6.0/wireguard-install.sh` | OK | WireGuard installer |

## Audit findings

### Critical

No Bash syntax errors were found.

### Major

1. **Package structure mismatch in v1.0.0**  
   The main manager says OpenVPN v3.2.6 is the recommended branch, and the embedded payload is present and verified. However, the extracted `modules/OpenVPN/` tree in v1.0.0 contained only `.v3.0.8` as a hidden legacy directory. This was confusing for maintenance.

   **Fixed in v1.0.1:** added `modules/OpenVPN/v3.2.6/` and normalized `modules/OpenVPN/v3.0.8/`.

2. **Missing local README files**  
   v1.0.0 had a root README only. Component-level operation was not documented directly inside each module.

   **Fixed in v1.0.1:** added README files under every major component folder.

3. **Offline BoringTun artifact not wired into installer**  
   The package contains a BoringTun archive, but the upstream WireGuard installer still downloads BoringTun online if needed. This is acceptable as a reference artifact but should not be presented as full offline support.

   **Fixed in v1.0.1:** documented the behavior in `modules/WireGuard/file/README.md`.

### Minor

1. Script metadata said `File: dev-vpn-manager-v1.0.0.sh`, while the package file is `vpnmanager-install.sh`.

   **Fixed in v1.0.1:** metadata updated to `File: vpnmanager-install.sh`, `Version: 1.0.1`.

## Security notes

- Installation/removal actions are destructive and must be executed only intentionally.
- Root privileges are required for installation and uninstall operations.
- `/dev/net/tun` is required for OpenVPN and for WireGuard userspace/BoringTun mode.
- Public cloud firewall/security group must allow the selected VPN port.
- The manager extracts embedded installers into `/tmp/dev-vpn-manager` and verifies SHA256 before execution.

## Validation performed

- ZIP extraction: OK
- ZIP listing: OK
- `bash -n` for all `.sh` files: OK
- Embedded payload extraction via menu option `4`: OK
- Embedded payload SHA256 verification: OK
- BoringTun archive listing via `tar -tzf`: OK
- Added per-component README files: OK
- Generated `MANIFEST.SHA256`: OK

## Production recommendation

Use `vpnmanager-install.sh` as the main entry point.

Recommended choices:

1. New VPS: WireGuard v0.6.0.
2. Maximum client compatibility/TCP support: OpenVPN v3.2.6.
3. Legacy systems only: OpenVPN v3.0.8.
