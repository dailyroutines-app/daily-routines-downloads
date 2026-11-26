# Daily Routines — downloads

Binários oficiais do **Daily Routines**.

- Site e versão web: https://daily-routines-1407.web.app
- Página de instalação: https://daily-routines-1407.web.app/instalar

O código-fonte fica em um repositório privado. Cada release publica:

- `daily-routines.apk` — Android (APK assinado)
- `daily-routines-windows-setup.exe` e `daily-routines-windows.msi` — Windows
- `daily-routines-macos.dmg` — macOS
- `daily-routines-linux.AppImage` e `daily-routines-linux.deb` — Linux
- `checksums.txt` — SHA-256 de cada arquivo

Os links `releases/latest/download/<arquivo>` sempre apontam para a versão mais
recente.

## Verificando um download

```bash
sha256sum -c checksums.txt
```

No Windows:

```powershell
Get-FileHash .\daily-routines-windows-setup.exe -Algorithm SHA256
```
