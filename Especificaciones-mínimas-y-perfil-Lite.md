# RongoLand en PC bajo: specs mínimas y perfil "Lite"

RongoLand corre en PCs de bajos recursos. Si tienes una laptop de la familia o una PC con 8 GB de RAM, igual puedes entrar y disfrutar los 124 mods del pack.

## Hardware mínimo recomendado

| Componente | Mínimo recomendado |
| --- | --- |
| **RAM** | 8 GB (asignar 4 GB a Minecraft) |
| **CPU** | Ryzen 3ra generación / Intel 8va gen en adelante |
| **GPU** | Integrada (Vega, Intel UHD) — sin shaders |
| **Disco** | SSD recomendado (si usas HDD, el arranque tarda más) |
| **Resolución** | 1080p; si te va lento, baja a 720p |

## Ajustes para PC bajo (perfil "Lite")

- **Prism Launcher → Memory**: Mínimo 2048, Máximo 4096.
- **En el juego**: render distance 6, simulation 4, partículas "minimal", smooth lighting off, nubes off.
- **Shaders DESACTIVADOS** (si tienes GPU dedicada, ahí sí los puedes usar).
- **JourneyMap**: desactivar el mapa en vivo (ahorra mucha RAM).

## Argumentos JVM para 4 GB

Prism Launcher → Settings → Java → JVM Arguments:

```text
-XX:+UnlockExperimentalVMOptions -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+DisableExplicitGC -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=16M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:SurvivorRatio=32 -XX:+UseStringDeduplication
```

## Mods que se pueden quitar en PC bajo (opcional)

Al 100 % jugable sin ellos:

- `sound-physics-remastered` (el más pesado de CPU, solo mejora el audio).
- `PresenceFootsteps` y `justzoom` (cosméticos).

## Antes de entrar

Cierra **Chrome/Discord en el navegador** y otros juegos. Con eso, 4 GB alcanzan.