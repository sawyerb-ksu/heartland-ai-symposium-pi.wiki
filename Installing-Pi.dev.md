## Installation
[Pi Documentation](pi.dev/docs/latest)

### PowerShell Installation
1. Open Windows PowerShell and run the installer:
```
powershell -c "irm https://pi.dev/install.ps1 | iex"
```
2. Pi needs Node.js 22.19.0 or newer and npm. If they're missing, the installer asks to install them.
3. Restart the terminal and run pi. Still not found? Update PATH:
```
$env:PATH = "C:\Users\username\AppData\Local\pi-node\current;$env:PATH"
```
4. Pi's config lives in `C:\Users\username\.pi\agent`
> * auth.json
> * models.json
> * settings.json