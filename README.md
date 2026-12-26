# OPTIREVO
Windows System Optimization and Maintenance Toolkit

## Versión actual: OPTIREVO Free v0.3.2 (Alpha)

## Cómo abrir OPTIREVO desde PowerShell

1. Abre Windows PowerShell como administrador.
2. Copia el siguiente comando completo y presiona Enter. No requiere extraer archivos manualmente.

```powershell
& { $p = Join-Path $env:TEMP ("OPTIREVO-" + [guid]::NewGuid() + ".ps1"); try { Invoke-WebRequest -UseBasicParsing -Uri "https://github.com/RzJesus/OPTIREVO/releases/download/v0.3.2/OPTIREVO_0.3.2_ES.ps1" -OutFile $p -ErrorAction Stop; if ((Get-FileHash $p -Algorithm SHA256).Hash -ne "5A545E23F5D72306F3674015C6CA7507CEEF02D6BE025C620A15C85D38B3F3E3") { throw "Error de integridad" }; Unblock-File -LiteralPath $p; powershell.exe -NoProfile -STA -ExecutionPolicy RemoteSigned -File $p } finally { Remove-Item -LiteralPath $p -ErrorAction SilentlyContinue } }
```

El comando descarga esta versión específica, compara su SHA-256, ejecuta el archivo local y elimina el archivo temporal al finalizar. Revisa el código antes de ejecutarlo y prueba esta versión Alpha primero en una máquina virtual.

[Ver publicación y descargar los archivos](https://github.com/RzJesus/OPTIREVO/releases/tag/v0.3.2).

Los avisos de licencia MIT se incluyen en el paquete y en el script.
