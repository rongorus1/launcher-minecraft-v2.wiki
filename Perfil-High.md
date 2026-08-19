# RongoLand al máximo: perfil "High"

Si tienes una PC con **GPU dedicada**, RongoLand puede lucir mucho mejor y seguir yendo fino. Este perfil saca partido al hardware para disfrutar los 119 mods del pack con shaders y buena distancia de render.

## Hardware recomendado

| Componente | Recomendado |
| --- | --- |
| **RAM** | 16 GB (asignar 8 GB a Minecraft) |
| **CPU** | Ryzen 5 / Intel i5 10ma gen en adelante |
| **GPU** | Dedicada (GTX 1660 / RTX 2060 o superior) — shaders activados |
| **Disco** | SSD (NVMe recomendado) |
| **Resolución** | 1080p/1440p con shaders |

## Ajustes para PC alto (perfil "High")

- **Prism Launcher → Memory**: Mínimo 4096, Máximo 8192.
- **En el juego**: render distance 12, simulation 10, partículas "fancy", smooth lighting on, nubes on.
- **Shaders ACTIVADOS** (con GPU dedicada). Desde el menú del juego activa el shader que prefieras (Oculus/Iris).
- **JourneyMap**: mapa en vivo activado (ya hay RAM de sobra).

## Argumentos JVM para 8 GB

Prism Launcher → Settings → Java → JVM Arguments:

```text
-XX:+UnlockExperimentalVMOptions -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+DisableExplicitGC -XX:G1NewSizePercent=20 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=16M -XX:G1ReservePercent=10 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=8 -XX:InitiatingHeapOccupancyPercent=45 -XX:G1MixedGCLiveThresholdPercent=85 -XX:SurvivorRatio=32 -XX:MaxTenuringThreshold=1 -XX:+PerfDisableSharedMem -XX:+UseStringDeduplication
```

## Mods y extras (opcional)

- Si instalas un pack de shaders, usa uno ligero-medio (tipo Complementary) para mantener 60+ FPS con calidad alta.
- Todo el pack (119 mods) se puede mantener completo sin problemas.

## Antes de entrar

- Con 16 GB de RAM y 8 asignados a Minecraft no tendrás que cerrar nada; si tienes 16 GB y notas tirones, cierra el navegador igualmente.