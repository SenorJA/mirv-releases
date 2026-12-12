# MIRV releases (auto-update)

Repositorio **solo de binarios** para el auto-update de MIRV — Multi-platform
Incident Response & Vulnerabilities.

- No contiene código fuente (el código vive en el repo privado).
- Cada tag `vX.Y.Z` publica: instalador `.msi`, paquete de update `.msi.zip`,
  su firma `.sig` y el manifiesto `latest.json` que consume el updater de la app.

El updater de escritorio apunta a:

```
https://github.com/SenorJA/mirv-releases/releases/latest/download/latest.json
```
