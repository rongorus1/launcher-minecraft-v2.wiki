# Empaquetado y publicación

## Compilar el launcher

Desde la raíz del repo:

```bat
build.bat
```

Compila con PyInstaller directamente en `dist/distribucion/` (el ÚNICO lugar con el ejecutable) y genera:

| Artefacto | Descripción |
| --- | --- |
| `RongonLang Launcher\` | Ejecutable + `_internal\` + `juego_preinstalado.zip` (~849 MB) |
| `Rongoland.rar` + `INSTRUCCIONES.txt` | Modpack y guía para repartir |
| `launcher_update_<version>.zip` + `version.json` | Paquete de actualización para la Release |

Para el **archivo único de reparto**:

```bat
python comprimir_paquete.py
```

Genera `RongonLang Launcher.zip` (~884 MB) con el zip del juego sin comprimir dentro (extracción rápida) y **sin** el modpack (se entrega aparte). Al subirlo a la Release, GitHub muestra el nombre como `RongonLang.Launcher.zip` (convierte los espacios en puntos).

## Publicar una actualización

1. Sube la versión en `src/version.py`.
2. Ejecuta `build.bat` (genera el nuevo `launcher_update_*.zip`).
3. Crea una **Release** en GitHub con tag `v<version>`.
4. Sube `launcher_update_<version>.zip` como **asset** de la Release.

El launcher instalado detectará la versión nueva en el próximo arranque y se actualizará solo.

> La CI de GitHub compila todos los módulos (`python -m compileall -q src/`) en cada PR y push a `main`. `main` está protegido: requiere revisión y el check "compile" en verde.