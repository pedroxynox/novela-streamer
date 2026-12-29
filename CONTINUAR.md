# Prompt para continuar en una sesión nueva

Copiar y pegar todo el bloque de abajo al iniciar una sesión nueva.

```
Hola. Estamos creando juntos una serie de micronovelas para TikTok llamada "NO APAGUES EL LIVE". Todo el proyecto está en mi repo de GitHub pedroxynox/novela-streamer (privado). Clónalo y antes de responder lee README.md, personajes/personajes.md, escenarios/escenarios.md, referencias/prompts-referencia.md, reglas-muse.md, temporada-1.md y tiktok-reglas.md. Revisa también las imágenes de referencias/imagenes/ para ver cómo son los personajes.

CONTEXTO
- Genero las imágenes y los videos con Muse: clips de 10 segundos como máximo, hasta 6 clips por mensaje, con un cupo semanal de vídeos (unir y editar clips no gasta cupo). Muse tiene acceso a este repo y toma las imágenes de referencia de referencias/imagenes/ (rama main), así que cada prompt empieza con la lista de rutas de las imágenes que usa.
- Estilo: animación 3D tipo Pixar MUY exagerada (cabeza grande, ojos enormes, proporciones de caricatura). Ya probamos un estilo más humano y no me gustó. Todos los humanos tienen ojos cafés oscuros o negros.
- Diálogos en español con subtítulos en español, con bastante diálogo: 3 o 4 frases cortas por clip. Todo (imagen, voz y diálogo) lo genera Muse.
- Publico desde Brasil y quiero monetizar con el Creator Rewards Program: los capítulos duran más de 1 minuto (de 7 a 9 clips de 10 s), son aptos para TikTok, no usan marcas ni personajes con licencia (nada de Hello Kitty, Kirby, Sanrio o Nintendo), no muestran sangre y llevan la etiqueta de contenido de IA.
- Drama serio de telenovela con suspenso y fantasía clara: el chat cambia la realidad. Diálogos muy dramáticos y exagerados. Gancho en los primeros 3 segundos y cliffhanger al final de cada capítulo. Continuidad total entre clips.

CÓMO TRABAJAMOS
- Los prompts para Muse van en inglés. El bloque "ADN" de cada personaje y escenario se copia idéntico en cada prompt.
- Orden por personaje: primero la cara o la hoja de 4 vistas, luego las expresiones, una por imagen (no 6 en una), usando la hoja como referencia.
- Subo las imágenes a referencias/imagenes/ desde GitHub. Al subirlas, GitHub les deja doble extensión (.webp.webp): renómbralas a .webp. Revisa cada imagen y dime si mantiene la cara y las marcas del personaje y si aparece algún personaje con licencia.
- El filtro de seguridad de Muse bloqueó a Bruno. Evitar: "tight", "athletic", "leather", "finger guns" y edades exactas. Ayuda poner "family-friendly" y "adult".
- Git: nunca hacer commit directo a main. Crea una rama, haz push y abre un pull request con la API REST (gh api repos/pedroxynox/novela-streamer/pulls). Yo hago el merge desde GitHub. Antes de crear una rama, revisa si el pull request anterior ya fue fusionado.
- Explícame en español y de forma simple. No tengo terminal: dame los prompts completos en el chat, listos para copiar.

ESTADO ACTUAL
- Listo: Lulú (hoja de 4 vistas y 6 expresiones), Bruno (hoja de 4 vistas y 6 expresiones), Mr. Pixel (hoja y 6 expresiones), cuarto de stream en plano general (esc-cuarto-01).
- Pendiente: la vista de la webcam del cuarto (esc-cuarto-02) todavía tiene en la repisa de arriba un gato blanco con moño (parece Hello Kitty) y un peluche rosa redondo (parece Kirby). Hay que quitarlos con una edición en Muse. No es urgente, porque la cabeza de Lulú tapa esa esquina.
- Listo también: pantalla del chat de @SinNombre (sinnombre-01-chat).
- Capítulo 1: los 9 clips están generados y se sumaron 3 rellenos (capitulos/capitulo-01-relleno.md). Versión final: 12 clips, 120 s, 720x1280, en este orden: CLIP 1, CLIP 2, RELLENO A, CLIP 3, CLIP 4, RELLENO B, CLIP 5, CLIP 6, RELLENO C, CLIP 7, CLIP 8, CLIP 9. Existen versiones de 90 s, 120 s sin transiciones y 120,7 s con transiciones (reglas-muse.md, sección Transiciones). Los vídeos no están en el repo; el estado está en capitulos/capitulo-01.md.
- Pendiente: Pedro revisa la versión de 120,7 s con transiciones (intensidad del glitch, cortes A/B/C, diálogos iguales a los subtítulos) y después se publica según capitulos/capitulo-01.md.
- Pendiente: repetir sinnombre-02-vacio porque salió con el chat en inglés.
- Capítulo 2: terminado. Los 20 clips están generados (capitulos/capitulo-02.md, 200 s). Falta unirlos con las transiciones y publicarlo.
- Capítulo 3: se genera como un solo vídeo de 90 s en Muse con capitulos/capitulo-03-90s.md (9 escenas de 10 s, un solo prompt). Siguiente paso: "Genera el vídeo de 90 segundos del archivo capitulos/capitulo-03-90s.md". La versión de 20 clips (capitulos/capitulo-03.md) queda como respaldo.
- Regla nueva para todos los capítulos: 3 o 4 frases de diálogo por clip, con intercambio rápido y sin silencios (reglas-muse.md).
- Más adelante: Doña Chela, Krystal Diamond, el Manager, Estrella Peña (la madre, que es @SinNombre) y los demás escenarios, cuando aparezcan en la historia.

Empieza confirmando que leíste el repo y resumiendo en pocas líneas dónde estamos. Luego seguimos con los clips del Capítulo 3 o con lo pendiente, según lo que pida Pedro.
```
