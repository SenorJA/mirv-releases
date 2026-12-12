# MIRV — releases (auto-update)

Repositorio **solo de binarios** del escritorio de **M.I.R.V.** (Multi-platform Incident
Response & Vulnerabilities). No contiene código fuente: el código vive en un repositorio privado.

## Instalar (una vez)

1. Abre [la última release](https://github.com/SenorJA/mirv-releases/releases/latest).
2. Descarga `MIRV_<version>_x64_en-US.msi` y ejecútalo.
3. La primera vez que abras la app, arranca el backend local en `http://localhost:8000`.

Requisitos: Windows 10/11 x64 + WebView2 (viene de serie en Windows 11).
Si vas a usar el terminal SSH, necesitas un host Kali accesible (por ejemplo el contenedor
`mirv-kali-tools` en el puerto 2222).

## Actualizar

A partir de la versión **3.7.2** la app se actualiza sola: al arrancar consulta
`latest.json` y, si hay una versión nueva, ofrece instalarla.

El updater apunta exactamente a:

```
https://github.com/SenorJA/mirv-releases/releases/latest/download/latest.json
```

> Las versiones anteriores a 3.7.2 llevaban compilado un endpoint privado y **no** se
> actualizaban solas; hay que instalar el MSI 3.7.2 una vez.

## Qué contiene cada release

| Asset | Para qué sirve |
|---|---|
| `MIRV_<version>_x64_en-US.msi` | Instalador para una instalación nueva |
| `MIRV_<version>_x64_en-US.msi.zip` | Paquete que descarga el auto-updater |
| `MIRV_<version>_x64_en-US.msi.zip.sig` | Firma del paquete (el updater la verifica) |
| `latest.json` | Manifiesto con versión, fecha, URL y firma |

Los binarios se firman en CI con la clave de Tauri; la clave privada nunca sale de los
secretos del repositorio.

## Versiones

- **v3.7.2** (12 Dic 2026) — auto-update desde este repo público; `GET /api/health` informa la
  versión real; informe HTML/PDF en un clic; tab OPPLAN; `scripts/doctor.ps1` y `scripts/ghcr-login.ps1`.
- **v3.7.1** (11 Dic 2026) — primer instalador de escritorio firmado.
