# Seguridad y antivirus

Es normal que Windows muestre un aviso al abrir el launcher. Esto NO significa que tenga un virus.

## Por qué Windows SmartScreen avisa

- El ejecutable **no está firmado** con un certificado de pago (los launchers independientes no suelen pagarlo).
- Windows muestra *"Windows protegió tu PC"* cuando ejecuta un programa sin firmar.
- Para continuar: **Más información → Ejecutar de todos modos**.

Solo deberías hacerlo si descargaste el archivo desde el **enlace oficial** (Release del repositorio o Discord).

## Qué comprobar antes de ejecutar

- Descarga **solo** desde el enlace oficial (Release/Discord).
- El paquete de reparto pesa **~884 MB** (`RongonLang.Launcher.zip`, con el juego preinstalado) y el modpack **~483 MB** (`Rongoland.rar`).
- La carpeta completa (`RongonLang Launcher\` + `_internal\`) es el launcher; no lo separes.

## No hay virus

- El launcher es **Python compilado** (PyInstaller): un ejecutable que interpreta nuestro código.
- Los archivos del juego y mods se descargan de fuentes conocidas.
- Si aún dudas, pásalo por [VirusTotal](https://www.virustotal.com) antes de ejecutarlo.