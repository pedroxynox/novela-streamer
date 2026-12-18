# Reglas de formato y continuidad (Muse)

## Formato

- Cada clip dura **10 segundos máximo**.
- Un capítulo = **7 a 9 clips** (70–90 s). Nunca menos de 60 s, porque TikTok solo paga videos de más de 1 minuto. El Capítulo 1 terminó con 12 clips (120 s) al sumar 3 rellenos.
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

## Transiciones (edición local)

Se aplican al unir los clips, en edición local, sin gastar cupo de vídeo. Sirven para disimular los cambios bruscos de toma entre clips generados por separado.

- **Corte glitch de @SinNombre:** al entrar a clips de misterio o de chat. Estática y desplazamiento RGB en los últimos 0,25 s del clip anterior y los primeros 0,3 s del siguiente. El ojo lo lee como interferencia del chat y no como cambio de toma.
- **Puente de audio (J-cut):** la primera frase del clip siguiente empieza a oírse 0,5 s antes de que cambie la imagen.
- **Zoom de golpe (punch-in):** zoom rápido al final de un clip y entrada con zoom inverso en el siguiente. Simula un movimiento de cámara continuo antes de un grito o una revelación.
- **Congelado breve:** 0,4 s del último fotograma antes del cliffhanger, con el audio apagándose.
- **Fundidos de audio cortos:** 0,15 s en todos los cortes, para evitar "clacs".
- **Fundido a negro corto:** 0,2 a 0,3 s, solo para cambios de momento. Si se usa en todos los cortes, la novela se vuelve lenta.

**Cómo se aplicó en el Capítulo 1:** glitch al entrar a los rellenos A y B, zoom de golpe del RELLENO B al CLIP 5, puente de audio del CLIP 6 al RELLENO C y congelado después del CLIP 8, antes del CLIP 9.

## Aprendizajes de producción

- Cada vídeo que genera Muse dura como máximo unos 10 s. No se puede pedir un clip de 20 o 30 s: un vídeo más largo son varios clips unidos. Máximo 6 clips por mensaje.
- Generar vídeos gasta un **cupo semanal** distinto de los tokens. Unir o editar clips que ya existen es edición local y no gasta cupo.
- No subir el vídeo unido a GitHub. Lo que mantiene la secuencia para otra sesión o para otra persona es el texto: estado, orden y prompts completos. Un storyboard ligero de fotogramas sí se puede subir.
- Los prompts completos y listos para pegar, con las rutas de imágenes del repo y el bloque ADN, permitieron que otra cuenta generara los rellenos siguiendo la secuencia.

## Plantilla de clip

```
CLIP X — [escenario] — [segundos]
Imágenes del repo: [rutas]
Prompt Muse: [línea de imágenes del repo] + [estilo] + [ADN personaje] + [ADN escenario] + [acción] + [cámara] + [luz]
Diálogo (voz en Muse): "..."
Subtítulo: "..."
Termina con: [pose/encuadre final que enlaza con el siguiente clip]
```
