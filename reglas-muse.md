# Reglas de formato y continuidad (Muse)

## Formato

- Cada clip dura **10 segundos máximo**.
- Un capítulo = **7 a 9 clips** (70–90 s). Nunca menos de 60 s, porque TikTok solo paga videos de más de 1 minuto. El Capítulo 1 terminó con 12 clips (120 s) al sumar 3 rellenos.
- **Clip 1 = gancho:** arranca en el momento más fuerte. Nada de "hola chicos".
- **Último clip = cliffhanger:** revelación a medias, mensaje de @SinNombre o Mr. Pixel mirando a cámara.
- **Diálogo (regla de toda la serie):** cada clip lleva **3 o 4 frases cortas** (unas 25–35 palabras en total), con intercambio rápido entre personajes y sin silencios. Nunca un clip con 1 sola frase, salvo que sea un momento de shock que se resuelve en el clip siguiente.
  - Si hay un solo personaje, que reaccione en voz alta a lo que ve (el chat, la pantalla, el gato) o que le hable al chat.
  - Mezclar drama y humor: el drama lo lleva Lulú; Bruno pone el chiste o la excusa absurda.
  - Frases cortas (5–12 palabras cada una), para que quepan en 10 s sin que la voz salga apurada.
  - Muy dramático y exagerado, en tono de telenovela seria.
- **Idioma:** diálogos en español (voz generada en Muse) con **subtítulos grandes en español** en todos los clips. El subtítulo repite exactamente lo que dice el personaje.
- Formato vertical **9:16**.

## Prompt negativo

- Muse **no tiene campo aparte** para el negativo. Siempre va dentro del mismo prompt, al final, empezando con `Avoid:`.
- Al darle un prompt a Pedro, entregarlo ya unido con su `Avoid:` en un solo bloque listo para copiar.

## Continuidad

1. **Muse lee las imágenes directamente del repo** (rama `main`). Cada prompt empieza con la línea `Reference images from the GitHub repository pedroxynox/novela-streamer, branch main: ...` con la ruta de cada imagen del clip (carpeta `referencias/imagenes/`). Las imágenes nuevas tienen que estar fusionadas en `main` antes de usarlas.
2. Copiar el **bloque ADN** del personaje (`personajes/`) y del escenario (`escenarios/`) idéntico en cada prompt.
3. Copiar el **bloque VOZ** (`personajes/`) de cada personaje que habla o se oye en el clip, idéntico, justo después de su ADN. Desde el Capítulo 3. Si Muse permite usar el audio de un clip anterior como referencia de voz, agregarlo también.
4. El final de cada clip describe cómo empieza el siguiente: misma pose, mismo lugar, misma luz. Cada prompt (desde el clip 2) lleva una línea `Continuity:` que dice cómo terminó el clip anterior.
5. Un solo escenario y **máximo 2 personajes por clip, contando los que solo se oyen** (fuera de cámara, teléfono, videollamada). Máximo 4 imágenes de referencia. Con más, Muse distorsiona las caras (pasó en el Capítulo 3).
   - Cada prompt dice `Only X and Y appear in this clip, no other characters.`
   - **Quien habla tiene que estar en pantalla.** Si en la toma sale un personaje y se oye la voz de otro, Muse pone el diálogo en la boca del que se ve (pasó en el clip 14 del Capítulo 3). Las voces fuera de cámara solo funcionan si en la toma no hay nadie más con la boca visible.
   - Para llamadas por teléfono: mostrar a quien contesta **de espaldas** y la pantalla del celular con ondas de sonido. Así nadie mueve la boca y Muse no confunde las voces (clip 19 del Capítulo 3).
6. Luz: neón rosa/morado dentro del live; azul frío y oscuro fuera del live.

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

- En los capítulos 1 y 2, cada vídeo de Muse duraba como máximo unos 10 s y un vídeo más largo eran varios clips unidos (máximo 6 clips por mensaje).
- Desde el Capítulo 3, Muse puede generar el capítulo entero en un solo vídeo de 90 s. El prompt va dividido en escenas de 10 s con su tiempo, y cada escena sigue las reglas de continuidad (máximo 2 personajes y quien habla en pantalla). Ver `capitulos/capitulo-03-90s.md`.
- Generar vídeos gasta un **cupo semanal** distinto de los tokens. Unir o editar clips que ya existen es edición local y no gasta cupo.
- No subir el vídeo unido a GitHub. Lo que mantiene la secuencia para otra sesión o para otra persona es el texto: estado, orden y prompts completos. Un storyboard ligero de fotogramas sí se puede subir.
- Los prompts completos y listos para pegar, con las rutas de imágenes del repo y el bloque ADN, permitieron que otra cuenta generara los rellenos siguiendo la secuencia.

## Filtro de seguridad de Muse

- El CLIP 18 del Capítulo 2 se bloqueó con: mano de Bruno en el hombro de Lulú que ella rechaza, "nos vamos a dormir" y "la oscuridad también es romántica". Se arregló quitando el contacto físico y esas frases, y agregando `Comedic family-friendly scene, no physical contact`.
- Entre Lulú y Bruno: nada de contacto físico ni frases de pareja de noche. El romance va por celos, excusas y comedia.
- Si un clip con Lulú se vuelve a bloquear, el siguiente sospechoso es la edad exacta en su ADN ("20-year-old"). Cambiarla solo con aprobación de Pedro.

## Plantilla de clip

```
CLIP X — [escenario] — [segundos]
Imágenes del repo: [rutas]
Prompt Muse: [línea de imágenes del repo] + [estilo] + [ADN personaje] + [VOZ personaje] + [ADN escenario] + [acción] + [cámara] + [luz]
Diálogo (voz en Muse): Personaje: "..." / Personaje: "..." / Personaje: "..." (3 o 4 frases)
Subtítulo: "..."
Termina con: [pose/encuadre final que enlaza con el siguiente clip]
```
