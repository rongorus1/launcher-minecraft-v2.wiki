# Cómo funciona el launcher

RongonLang Launcher está pensado para que **no tengas que hacer nada**: todo el proceso es automático.

## Qué hace al pulsar Play

1. **Verifica/instala** las librerías, Forge **47.4.0** (embebido en el ejecutable) y los assets.
2. **Copia el juego preinstalado** (no necesitas instalar Minecraft ni Java).
3. **Extrae el modpack** (`Rongoland.rar`) con los 119 mods.
4. **Conecta automáticamente** al servidor RongoLand.

## Características clave

- **Juego preinstalado**: el paquete de reparto incluye el juego, así el primer arranque es rápido.
- **Descarga robusta**: timeouts y reintentos por archivo; si falla una descarga, se reanuda y repara.
- **Reparación automática**: antes de cada partida revisa y arregla lo que falte.
- **Auto-actualización**: compara tu versión con la última Release y se actualiza solo.
- **Registro**: `launcher.log` (junto al .exe) guarda cada fase con la marca `[Fase]`.

Todo esto enlaza con la [Solución de problemas](Soluci%C3%B3n-de-problemas) si algo falla.