# Reglas de formato y continuidad (Muse)

## Formato

- Cada clip dura **10 segundos máximo**.
- Un capítulo = **7 a 9 clips** (70–90 s). Nunca menos de 60 s, porque TikTok solo paga videos de más de 1 minuto.
- **Clip 1 = gancho:** arranca en el momento más fuerte. Nada de "hola chicos".
- **Último clip = cliffhanger:** revelación a medias, mensaje de @SinNombre o Mr. Pixel mirando a cámara.
- **Diálogo:** 1–2 frases por clip, máximo ~20–25 palabras. Muy dramático y exagerado, en tono de telenovela seria.
- **Idioma:** diálogos en español (voz generada en Muse) con **subtítulos grandes en español** en todos los clips. El subtítulo repite exactamente lo que dice el personaje.
- Formato vertical **9:16**.

## Continuidad

1. **Muse lee las imágenes directamente del repo** (rama `main`). Cada prompt empieza con la línea `Reference images from the GitHub repository pedroxynox/novela-streamer, branch main: ...` con la ruta de cada imagen del clip (carpeta `referencias/imagenes/`). Las imágenes nuevas tienen que estar fusionadas en `main` antes de usarlas.
2. Copiar el **bloque ADN** del personaje (`personajes/`) y del escenario (`escenarios/`) idéntico en cada prompt.
3. El final de cada clip describe cómo empieza el siguiente: misma pose, mismo lugar, misma luz.
4. Un solo escenario y 1–2 personajes por clip.
5. Luz: neón rosa/morado dentro del live; azul frío y oscuro fuera del live.

## Plantilla de clip

```
CLIP X — [escenario] — [segundos]
Imágenes del repo: [rutas]
Prompt Muse: [línea de imágenes del repo] + [estilo] + [ADN personaje] + [ADN escenario] + [acción] + [cámara] + [luz]
Diálogo (voz en Muse): "..."
Subtítulo: "..."
Termina con: [pose/encuadre final que enlaza con el siguiente clip]
```
