# Prompt para continuar en una sesión nueva

Copiar y pegar todo el bloque de abajo al iniciar una sesión nueva.

```
Hola. Estamos creando juntos una serie de micronovelas para TikTok llamada "NO APAGUES EL LIVE". Todo el proyecto está en mi repo de GitHub pedroxynox/novela-streamer (privado). Clónalo y antes de responder lee README.md, personajes/personajes.md, escenarios/escenarios.md, referencias/prompts-referencia.md, reglas-muse.md, temporada-1.md y tiktok-reglas.md. Revisa también las imágenes de referencias/imagenes/ para ver cómo son los personajes.

CONTEXTO
- Genero las imágenes y los videos con Muse: clips de 10 segundos como máximo, y acepta imágenes de referencia.
- Estilo: animación 3D tipo Pixar MUY exagerada (cabeza grande, ojos enormes, proporciones de caricatura). Ya probamos un estilo más humano y no me gustó. Todos los humanos tienen ojos cafés oscuros o negros.
- Diálogos en español con subtítulos en español. Todo (imagen, voz y diálogo) lo genera Muse.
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
- Listo: Lulú (hoja de 4 vistas y 6 expresiones), Bruno (hoja de 4 vistas y 6 expresiones), cuarto de stream en plano general (esc-cuarto-01).
- Pendiente: la vista de la webcam del cuarto (esc-cuarto-02) todavía tiene en la repisa de arriba un gato blanco con moño (parece Hello Kitty) y un peluche rosa redondo (parece Kirby). Hay que quitarlos con una edición en Muse. No es urgente, porque la cabeza de Lulú tapa esa esquina.
- Siguiente paso: Mr. Pixel, el gato. Ya le di el prompt de la hoja de referencia (está en referencias/prompts-referencia.md). Sus marcas: ojo IZQUIERDO azul hielo, ojo DERECHO amarillo y una mancha blanca cuadrada en la frente.
- Después: la pantalla del chat con el mensaje de @SinNombre (en rojo con efecto glitch, sin sangre). Con eso escribimos el Capítulo 1 clip por clip: imágenes de referencia que subir, prompt de Muse, diálogo, subtítulo y cómo termina cada clip para enlazar con el siguiente. Guárdalo en capitulos/.
- Más adelante: Doña Chela, Krystal Diamond, el Manager, Estrella Peña (la madre, que es @SinNombre) y los demás escenarios, cuando aparezcan en la historia.

Empieza confirmando que leíste el repo y resumiendo en pocas líneas dónde estamos. Luego seguimos con Mr. Pixel.
```
