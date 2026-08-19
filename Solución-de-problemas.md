# Solución de problemas

## El launcher no abre Minecraft

- Revisa la **barra de progreso**: si se quedó en una fase concreta, el log (`launcher.log`, junto al .exe) registra cada fase con la marca `[Fase]` y cada descarga con su nombre.
- Pulsa **Play** de nuevo: la instalación se **repara automáticamente** antes de jugar (reintenta las descargas fallidas).
- Comprueba que tengas espacio en disco (el juego necesita ~10 GB).

## La instalación se queda congelada

El launcher usa **descarga robusta**: timeouts globales (15s/120s) y reintentos por archivo. Si antes se quedaba toda la noche en 66%, ahora se reanuda y repara sola. Cierra y vuelve a abrir si llevas más de unos minutos sin avance.

## El menú de FancyMenu se ve negro o sin imágenes

El menú personalizado carga sus imágenes de la carpeta `fancymenu_data` (fondo, logo, botones). Causas:

- El modpack se extrajo con una versión vieja del launcher (escribía carpetas como archivos de 0 bytes). **Actualiza el launcher a 1.0.1+** y vuelve a aplicar el modpack con **Actualizar mods**.
- Si la carpeta `fancymenu_data` está vacía, pide el modpack (`Rongoland.rar`) actualizado y aplícalo de nuevo.

## El juego arranca con la versión vieja de Forge

Asegúrate de tener el launcher **1.0.1**: trae **Forge 47.4.0** embebido en el ejecutable (el paquete anterior incluía un exe con 47.3.0). Si el launcher se auto-actualizó, reinícialo para que use el exe nuevo.

## Error de Java o "no se encontró Java"

El launcher **descarga Java 17 automáticamente** si falta. Si el error persiste, borra el Java que instaló el launcher (carpeta `_internal` del runtime) y vuelve a pulsar Play.

## La actualización no aparece

El aviso de auto-actualización solo funciona en el **.exe compilado** y compara la versión local con la última Release. Si ejecutas desde el código fuente, actualízalo con `git pull`.