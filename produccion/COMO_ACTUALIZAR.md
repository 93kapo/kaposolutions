# Cómo actualizar el portafolio

Todo el portafolio de la página de producción sale del archivo `portafolio.json`, en esta misma carpeta. No hace falta tocar `index.html`.

## Agregar un video

1. Abre `portafolio.json` en GitHub y toca el lápiz (Editar).
2. Copia un bloque de `"trabajos"` (desde `{` hasta `},`) y pégalo donde quieras que aparezca. El orden del archivo es el orden en la página.
3. Cambia los campos:
   - `titulo`: el nombre que se ve en la tarjeta.
   - `etiquetas`: texto corto debajo del título (por ejemplo "Evento corporativo · Drone").
   - `categoria`: una de `corporativo`, `vivo`, `fpv` o `moda`.
   - `youtube`: pega el enlace completo del video o del Short.
   - `preview`: déjalo en `""` si no tienes un clip corto. Si subes un clip a `media/` (por ejemplo `media/mi-clip.mp4` y `media/mi-clip.jpg`), escribe `"mi-clip"`.
   - `vertical`: `true` si el video es vertical (Shorts), `false` si es horizontal.
4. Guarda con "Commit changes". En un par de minutos se ve en la página.

## Quitar o mover un video

Borra su bloque o muévelo de lugar. Revisa que entre bloques quede una coma y que el último no la lleve.
