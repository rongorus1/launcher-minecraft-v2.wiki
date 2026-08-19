# Uso del launcher

## Iniciar sesión

Al abrir el launcher puedes iniciar sesión con tu cuenta de Microsoft de Minecraft y guardar varios **perfiles**. Cada perfil recuerda tu sesión y su propia configuración.

## Configuración de RAM

En la ventana de **Configuración RAM** elige cuánta memoria dedicar a Minecraft:

- 4-6 GB: PC con poca RAM o modpack ligero.
- 8-12 GB: lo habitual para el modpack con Forge.
- 16 GB: si tienes mucha RAM disponible.

Deja al menos 4 GB libres para Windows. El launcher guarda tu elección por perfil.

## Play

El botón **Play** hace todo en orden:

1. Comprueba/instala **Java 17** si falta (en paralelo con las librerías).
2. Descarga **Minecraft vanilla** (versión, librerías y assets) con descarga robusta: reintentos por archivo, timeouts y reparación automática.
3. Instala **Forge 47.4.0**.
4. Extrae el **modpack** (`Rongoland.rar`) dentro de `.minecraft` si hace falta.
5. Lanza Minecraft conectado automáticamente al servidor.

Durante el proceso verás una **barra de progreso** con la fase actual (traducida al español), el archivo que se está descargando y la velocidad en MB/s.

## Actualizar mods

Si recibes una versión nueva del modpack en un archivo `.rar` o `.zip`, puedes aplicarlo sin pasos manuales:

1. Pulsa **Actualizar mods**.
2. Selecciona el archivo del modpack.
3. El launcher lo extrae dentro de `.minecraft` (coloca `mods/`, `config/`, etc. en su lugar) y solo reemplaza la carpeta `mods/` si el modpack la trae.

## Auto-actualización

Al iniciar, el launcher consulta la última Release de GitHub:

- Si tu versión es anterior, verás el aviso *"Hay una nueva versión disponible"* y podrás **actualizar ahora**.
- La descarga se verifica con sha256, se aplica en caliente (`actualizar.bat`) y el launcher se reinicia solo.

> El aviso de actualización solo aparece en la versión compilada (.exe), no al ejecutar el código fuente.