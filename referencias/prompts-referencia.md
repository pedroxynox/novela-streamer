# Prompts para las fotos de referencia

Estas imágenes son la "base" de la serie. Se generan en **Muse** y luego se suben de nuevo a Muse como referencia para que cada clip mantenga la misma cara y los mismos rasgos.

## Cómo usarlos

1. **Genera primero la cara de Lulú (Hoja 0).** Repite hasta que te encante. Esa imagen manda sobre todas las demás.
2. Luego genera la **Hoja 1A (cuerpo completo de frente)** subiendo la cara como referencia. Para las demás hojas sube la cara y el cuerpo como referencia.
3. Haz lo mismo con cada personaje: primero la hoja de cuerpo completo y luego las expresiones usando la primera como referencia.
4. Los escenarios se generan **vacíos, sin personajes**, para combinarlos después.
5. Guarda las imágenes elegidas en la carpeta `referencias/imagenes/` con el nombre indicado.
6. Los prompts van en inglés porque los generadores de imagen lo entienden mejor. El diálogo de los clips sí irá en español.

**Bloque de estilo** (ya va incluido al inicio de cada prompt):
`3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, soft cinematic lighting, high detail, 8k render`

**Regla del estilo:** todo bien exagerado estilo Pixar: cabezas grandes, ojos enormes, proporciones de caricatura. Todos los humanos tienen ojos cafés oscuros o negros.

**Prompt negativo:** Muse no tiene un campo aparte para el negativo. Siempre se pega al final del mismo prompt, empezando con `Avoid:`. Ejemplo:
```
photorealistic, realistic human proportions, live action, anime, 2D, flat illustration, blue eyes, green eyes, violet eyes
```

---

## LULÚ GLITCH

### Hoja 0: retrato de cara (`lulu-00-cara.png`)
Genera esta primero. Es más fácil juzgar si la cara se ve humana en un primer plano que en una hoja de cuerpo completo.
```
3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, soft cinematic lighting, high detail, 8k render. Close-up portrait of LULU GLITCH, 20-year-old young woman, huge sparkling dark brown eyes, extremely long thick eyelashes, small button nose, wide expressive mouth, small pink heart-shaped beauty mark under her LEFT eye, very long voluminous wavy hot-pink neon hair with electric-blue streaks, giant white over-ear gaming headphones with white cat ears with glowing pink inner lining on top and a glowing pink pixel heart on the ear cups, silver hoop earrings with a small pink heart charm, black cord necklace with a silver pixel heart pendant, oversized white hoodie with a red pixelated heart on the chest. Facing the camera with a confident playful smile, pink and purple LED light on one side of her face, shallow depth of field. Vertical 9:16 framing, no text.
```
Cuando te guste la cara, súbela como referencia para la Hoja 1.

### Hoja 1A: cuerpo completo de frente (`lulu-01a-cuerpo-frente.png`)
Sube la Hoja 0 (la cara) como referencia. Es una sola pose, más fácil de lograr que la hoja con 4 vistas.
```
3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, soft cinematic lighting, high detail, 8k render. Full body shot from head to toe of LULU GLITCH, same character and same face as the reference image, 20-year-old young woman, petite slim body, oversized head, huge sparkling dark brown eyes, extremely long thick eyelashes, small button nose, wide expressive mouth, small pink heart-shaped beauty mark under her LEFT eye, very long voluminous wavy hot-pink neon hair with electric-blue streaks reaching her waist, giant white over-ear gaming headphones with white cat ears with glowing pink inner lining on top and a glowing pink pixel heart on the ear cups, silver hoop earrings with a small pink heart charm, black cord necklace with a silver pixel heart pendant, oversized white hoodie with a red pixelated heart on the chest, sleeves covering half her hands, black leggings, chunky pink and white sneakers. Strict front view, standing straight and facing the camera directly, symmetrical pose, both shoulders and both feet pointing straight at the camera, looking straight into the lens, arms relaxed at her sides, whole body visible including feet and sneakers, camera far away at waist height, wide shot, plain light gray background, no text.
```
Si sigue saliendo solo la cara, agrega al final: `Not a selfie, not a close-up, not a portrait, the full body and shoes must be visible.`

### Hojas 1B y 1C: otros ángulos, uno por imagen
Si Muse solo genera un ángulo por imagen, haz cada vista por separado. Sube la cara (Hoja 0) y el cuerpo de frente (Hoja 1A) como referencia. Usa el mismo prompt de la Hoja 1A, pero cambia la frase `Strict front view, standing straight and facing the camera directly, symmetrical pose, both shoulders and both feet pointing straight at the camera, looking straight into the lens, arms relaxed at her sides` por:

- **1B, tres cuartos** (`lulu-01b-tres-cuartos.png`): `Standing with her body turned 45 degrees to the left, three-quarter view, face looking slightly toward the camera, arms relaxed at her sides`
- **1C, perfil** (`lulu-01c-perfil.png`): `Standing in strict side profile view facing left, we see the LEFT side of her face with the heart-shaped beauty mark visible under her left eye, arms relaxed at her sides`

La vista de espalda no hace falta por ahora.

### Hoja 1: cuerpo completo en 4 vistas (`lulu-01-cuerpo.png`)
Opcional, si Muse logra varias vistas en una sola imagen. Sube la Hoja 0 y la Hoja 1A como referencia.
```
3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, soft cinematic lighting, high detail, 8k render. Character reference sheet of LULU GLITCH, 20-year-old young woman, petite slim body, oversized head, huge sparkling dark brown eyes, extremely long thick eyelashes, small button nose, wide expressive mouth, small pink heart-shaped beauty mark under her LEFT eye, very long voluminous wavy hot-pink neon hair with electric-blue streaks reaching her waist, giant white over-ear gaming headphones with white cat ears with glowing pink inner lining on top and a glowing pink pixel heart on the ear cups, silver hoop earrings with a small pink heart charm, black cord necklace with a silver pixel heart pendant, oversized white hoodie with a red pixelated heart on the chest, sleeves covering half her hands, black leggings, chunky pink and white sneakers. Full body turnaround: front view, three-quarter view, side profile, back view, neutral standing pose, plain light gray background, consistent design in all views, no text.
```

### Hoja 2: expresiones (`lulu-02-expresiones.png`)
```
3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, soft cinematic lighting, high detail, 8k render. Expression sheet of LULU GLITCH, same character as the reference image, small pink heart-shaped beauty mark under her LEFT eye, long wavy hot-pink neon hair with electric-blue streaks, giant white headphones with white cat ears with glowing pink inner lining, white hoodie with a red pixelated heart. Six close-up head shots in a grid: screaming in shock with mouth wide open, crying with huge exaggerated cartoon tears, sweet smile talking to camera, terrified with trembling eyes, furious with clenched teeth, suspicious side-eye. Plain light gray background, no text.
```

### Hoja 3: en su silla de stream (`lulu-03-pose-stream.png`)
```
3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, soft cinematic lighting, high detail, 8k render. LULU GLITCH, same character as the reference image, sitting in a giant pink gaming chair with cat ears, leaning dramatically toward the camera, hands on her cheeks, shocked expression, pink and purple LED lights reflecting on her face. Medium shot, vertical 9:16 framing, no text.
```

---

## ESTRELLA PEÑA (la madre)

### Hoja 1: cuerpo completo (`estrella-01-cuerpo.png`)
```
3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, soft cinematic lighting, high detail, 8k render. Character reference sheet of ESTRELLA PENA, 22-year-old young woman, petite slim body, oversized head, huge sparkling dark brown eyes, extremely long eyelashes, small pink heart-shaped beauty mark under her LEFT eye, long straight black hair with one hot-pink streak and side bangs, early-2000s style, black hoodie with a silver star on the chest, old silver webcam headset with microphone, baggy jeans. Full body turnaround: front view, three-quarter view, side profile, back view, neutral standing pose, plain light gray background, consistent design in all views, no text.
```
> Tip: sube también la foto de Lulú como referencia para que se parezcan (son madre e hija).

### Hoja 2: versión atrapada en el chat (`estrella-02-digital.png`)
```
3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, high detail, 8k render. ESTRELLA PENA, same character as the reference image, translucent digital body made of glowing pink pixels, scanlines, glitch effect, floating inside a dark screen full of scrolling chat messages, hands pressed against the glass of the screen from the inside, sad pleading expression. Vertical 9:16 framing, no text.
```

---

## BRUNO

Hoja aprobada: `bruno-01-cuerpo.webp` (4 vistas + primeros planos de cara, collar y tenis).

### Expresiones, una por imagen
Sube `bruno-01-cuerpo.webp` como referencia y cambia `EXPRESIÓN` al final:
```
3D animated cartoon character, Pixar-style, family-friendly, vibrant colors, soft cinematic lighting, high detail. Close-up portrait of BRUNO, same character and same face as the reference image, big square chin, huge bright white smile, black hair combed back in a tall pompadour with one curl on the forehead, black rectangular sunglasses always on, black bomber jacket, plain white t-shirt, silver chain necklace with a dog tag pendant. Plain light gray background, vertical 9:16 framing, no text. Expression: EXPRESIÓN
```

| Expresión | Texto para el prompt | Archivo |
|---|---|---|
| Galán | `confident charming smile giving a thumbs up` | `bruno-exp-galan.webp` |
| Nervioso | `nervous with exaggerated cartoon sweat drops` | `bruno-exp-nervioso.webp` |
| Culpable | `guilty look away, awkward smile` | `bruno-exp-culpable.webp` |
| Falso inocente | `fake innocent smile, hands raised` | `bruno-exp-inocente.webp` |
| Furioso | `angry shouting` | `bruno-exp-furia.webp` |
| Siniestro | `sinister half smile` | `bruno-exp-siniestro.webp` |

---

## DOÑA CHELA

### Hoja 1: cuerpo completo (`chela-01-cuerpo.png`)
```
3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, soft cinematic lighting, high detail, 8k render. Character reference sheet of DONA CHELA, 75-year-old tiny grandmother, very short and round body, huge round glasses that magnify her dark brown eyes, curly white hair with pink hair rollers, rosy cheeks, gold tooth, colorful floral apron over a purple dress, fuzzy pink slippers, holding a pink flip-flop sandal in one hand. Full body turnaround: front view, three-quarter view, side profile, back view, neutral standing pose, plain light gray background, consistent design in all views, no text.
```

### Hoja 2: expresiones (`chela-02-expresiones.png`)
```
3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, soft cinematic lighting, high detail, 8k render. Expression sheet of DONA CHELA, same character as the reference image, huge round glasses, pink hair rollers. Six close-up head shots in a grid: furious raising the flip-flop, gasping in shock with hand on chest, crying dramatically, mysterious serious whisper, knowing smile showing gold tooth, praying with eyes closed. Plain light gray background, no text.
```

---

## KRYSTAL DIAMOND

**Importante:** su labial es **rojo brillante**, el mismo rojo de la marca de beso en el cuello de Bruno. Es la pista del Capítulo 3. Las uñas, la chaqueta y el pelo son dorados, pero los labios no.

**Prompt negativo:**
```
photorealistic, realistic human proportions, live action, anime, 2D, flat illustration, blue eyes, green eyes, gold lips, pink lips, nude lips, brand logos
```

### Hoja 1: cuerpo completo (`krystal-01-cuerpo.webp`)
```
3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, soft cinematic lighting, high detail, 8k render. Character reference sheet of KRYSTAL DIAMOND, adult young woman, family-friendly, tall slim body, oversized head, sharp narrow jet-black eyes, arched eyebrows, huge glossy lips with bright red lipstick and an evil smirk, enormous voluminous platinum-gold hair styled high, extremely long golden nails, gold sequin jacket over a white crop top, white pants, gold hoop earrings, diamond choker, white high-heeled boots. Her lips are always bright red, never gold. Full body turnaround: front view, three-quarter view, side profile, back view, neutral standing pose with an arrogant smirk, plain light gray background, consistent design in all views, no text.
```

### Expresiones, una por imagen
Muse toma la hoja del repo, así que primero hay que fusionar `krystal-01-cuerpo.webp` en `main`. Cambia `EXPRESIÓN` al final:
```
Reference images from the GitHub repository pedroxynox/novela-streamer, branch main: referencias/imagenes/krystal-01-cuerpo.webp (Krystal Diamond character sheet). Use this image as the visual reference and keep exactly the same character design, face and marks. 3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, soft cinematic lighting, high detail. Close-up portrait of KRYSTAL DIAMOND, adult young woman, family-friendly, tall slim body, oversized head, sharp narrow jet-black eyes, arched eyebrows, huge glossy lips with bright red lipstick and an evil smirk, enormous voluminous platinum-gold hair styled high, extremely long golden nails, gold sequin jacket over a white crop top, white pants, gold hoop earrings, diamond choker, white high-heeled boots. Her lips are always bright red, never gold. Plain light gray background, vertical 9:16 framing, no text. Expression: EXPRESIÓN
```

| Expresión | Texto para el prompt | Archivo |
|---|---|---|
| Risa malvada | `evil laugh with her head thrown back, eyes closed, red lips wide open` | `krystal-exp-risa.webp` |
| Llanto falso | `fake crying, dabbing one dry eye with a golden fingernail, peeking at the camera with the other eye` | `krystal-exp-llanto-falso.webp` |
| Celos | `jealous glare, narrowed eyes, red lips pressed tight` | `krystal-exp-celos.webp` |
| Arrogante | `flipping her huge platinum-gold hair arrogantly, chin up, smug smile` | `krystal-exp-arrogante.webp` |
| Sin voz | `shocked, both hands on her throat, red lips wide open but no sound, eyes huge and panicked` | `krystal-exp-sin-voz.webp` |
| Susurro siniestro | `leaning toward the camera, sinister whisper, one golden fingernail on her red lips` | `krystal-exp-susurro.webp` |

---

## MR. PIXEL

**Ojo con los lados:** el ojo IZQUIERDO del gato (azul hielo) se ve a la DERECHA de la imagen cuando mira de frente, igual que el lunar de Lulú. Los prompts ya lo dicen para que Muse no los invierta.

**Prompt negativo para el gato:**
```
photorealistic, realistic cat, live action, anime, 2D, flat illustration, both eyes the same color, swapped eye colors, thin cat, no collar
```

### Hoja 1: cuerpo completo (`pixel-01-cuerpo.webp`)
```
3D animated character, Pixar-style, highly exaggerated cartoon proportions, stylized cartoon cat, family-friendly, vibrant saturated colors, soft cinematic lighting, high detail, 8k render. Character reference sheet of MR. PIXEL, very fat round gray cat, short fluffy fur, heterochromia: LEFT eye ice-blue and RIGHT eye bright yellow, small white pixelated cross-shaped patch on the forehead, tiny pink collar with a gold pixel-shaped tag, unimpressed half-closed eyelids, suspicious stare. Oversized round head, huge eyes, chubby belly, short stubby legs. The eye colors never swap sides: in the front view the ice-blue eye is on the right side of the image and the yellow eye is on the left side of the image. Turnaround: front view, side profile facing left showing his ice-blue left eye, sitting pose, lying down pose, plain light gray background, consistent design in all views, no text.
```
Si salen los ojos al revés, agrega al final: `Front view check: viewer sees yellow eye on the left, ice-blue eye on the right.`

### Expresiones, una por imagen
Sube `pixel-01-cuerpo.webp` como referencia y cambia `EXPRESIÓN` al final:
```
3D animated character, Pixar-style, highly exaggerated cartoon proportions, stylized cartoon cat, family-friendly, vibrant saturated colors, soft cinematic lighting, high detail. Close-up portrait of MR. PIXEL, same character and same face as the reference image, very fat round gray cat, short fluffy fur, heterochromia: LEFT eye ice-blue and RIGHT eye bright yellow, small white pixelated cross-shaped patch on the forehead, tiny pink collar with a gold pixel-shaped tag, unimpressed half-closed eyelids, suspicious stare. The ice-blue eye is on the right side of the image and the yellow eye is on the left side of the image. Plain light gray background, vertical 9:16 framing, no text. Expression: EXPRESIÓN
```

| Expresión | Texto para el prompt | Archivo |
|---|---|---|
| La mirada (cierre de capítulo) | `staring directly into the camera without blinking, both eyes glowing slightly, mysterious and serious` | `pixel-exp-mirada.webp` |
| Aburrido | `extremely unimpressed, flat half-closed eyelids, mouth in a flat line, totally bored` | `pixel-exp-aburrido.webp` |
| Sospecha | `suspicious side-eye looking to the left, one eyebrow raised` | `pixel-exp-sospecha.webp` |
| Susto | `startled, eyes wide open, fur puffed up, ears flat back` | `pixel-exp-susto.webp` |
| Bufido | `hissing angrily, ears flat, small cartoon fangs, fur puffed up` | `pixel-exp-bufido.webp` |
| Habla (cap. 5) | `mouth slightly open as if saying one word, eyes wide and very serious` | `pixel-exp-habla.webp` |

> En Susto, Bufido y Habla los ojos se abren más que en el ADN. Es normal: lo que no debe cambiar son los colores de los ojos, la mancha cuadrada y el collar.

---

## EL MANAGER

**Prompt negativo:**
```
photorealistic, realistic human proportions, live action, anime, 2D, flat illustration, blue eyes, green eyes, brand logos, real currency symbols
```

### Hoja 1: cuerpo completo (`manager-01-cuerpo.webp`)
```
3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, soft cinematic lighting, high detail, 8k render. Character reference sheet of THE MANAGER, adult cartoon man, family-friendly, short round body, big bald head, thin curled mustache, tiny round tinted glasses over small beady black eyes, shiny purple suit with gold buttons, gold rings on every finger, phone always in one hand and a stack of cash in the other. The cash is cartoon play money with no real currency symbols. Full body turnaround: front view, three-quarter view, side profile, back view, neutral standing pose with a greedy smile, plain light gray background, consistent design in all views, no text.
```

### Expresiones, una por imagen
Primero hay que fusionar `manager-01-cuerpo.webp` en `main`. Cambia `EXPRESIÓN` al final:
```
Reference images from the GitHub repository pedroxynox/novela-streamer, branch main: referencias/imagenes/manager-01-cuerpo.webp (The Manager character sheet). Use this image as the visual reference and keep exactly the same character design, face and marks. 3D animated character, Pixar-style, highly exaggerated cartoon proportions, vibrant saturated colors, soft cinematic lighting, high detail. Close-up portrait of THE MANAGER, adult cartoon man, family-friendly, short round body, big bald head, thin curled mustache, tiny round tinted glasses over small beady black eyes, shiny purple suit with gold buttons, gold rings on every finger, phone always in one hand and a stack of cash in the other. The cash is cartoon play money with no real currency symbols. Plain light gray background, vertical 9:16 framing, no text. Expression: EXPRESIÓN
```

| Expresión | Texto para el prompt | Archivo |
|---|---|---|
| Codicia | `greedy excited face, golden coin sparkles reflected in his tinted glasses, huge grin` | `manager-exp-codicia.webp` |
| Billetes | `happily counting the stack of play money, licking his thumb, satisfied smile` | `manager-exp-billetes.webp` |
| Llamada secreta | `whispering into his phone while covering his mouth with his hand, eyes looking sideways, suspicious` | `manager-exp-llamada.webp` |
| Falso amable | `fake sweet smile, both arms open as if to give a hug, eyebrows raised` | `manager-exp-falso-amable.webp` |

---

## @SINNOMBRE (el chat)

La pantalla del chat no lleva logos ni nombres de plataformas reales. El texto de @SinNombre usa siempre su ADN. Los mensajes del chat van en español.

**Imagen aprobada:** `sinnombre-01-chat.webp` (contador: 12,437 espectadores). La pantalla es un primer plano: en los planos generales del cuarto el chat sigue a un lado del monitor curvo.

**Prompt negativo para el chat:**
```
blood, dripping letters, gore, real platform logos, brand names, photorealistic, 2D flat screenshot
```

### Mensaje del Capítulo 1 (`sinnombre-01-chat.webp`)
```
3D animated environment, Pixar-style, vibrant saturated colors, cinematic lighting, high detail, 8k render, family-friendly, no characters. Close-up of a computer monitor showing a generic unbranded live streaming chat, no logos, dark purple background, pink and purple neon glow around the screen edges, a small red LIVE badge and a viewer counter at the top, normal chat messages in soft pastel colors with short invented usernames and cute pixel heart emotes, all chat messages written in Spanish. In the center, one message is much bigger than all the others: chat message from user "@SinNombre" in glowing red glitch text, pixel distortion, flickering scanlines, digital static around the letters. The message says exactly: "Tu novio te miente". The other messages around it turn gray and freeze, ominous mood. Vertical 9:16 framing.
```

### Versión sin frase (`sinnombre-02-vacio.webp`)
Respaldo por si Muse escribe mal la frase. Sirve para cualquier capítulo: el mensaje se agrega en el prompt del clip o en la edición.
```
3D animated environment, Pixar-style, vibrant saturated colors, cinematic lighting, high detail, 8k render, family-friendly, no characters. Close-up of a computer monitor showing a generic unbranded live streaming chat, no logos, dark purple background, pink and purple neon glow around the screen edges, a small red LIVE badge and a viewer counter at the top, normal chat messages in soft pastel colors with short invented usernames and cute pixel heart emotes, all chat messages written in Spanish. In the center, one large empty message box with the username "@SinNombre" in glowing red glitch text, pixel distortion, flickering scanlines, digital static around the letters, the message area below the username is blank, only red static. The other messages around it turn gray and freeze, ominous mood. Vertical 9:16 framing.
```

---

## ESCENARIOS (vacíos, sin personajes)

Para cada escenario genera dos imágenes: plano general y plano desde el ángulo de cámara principal.

### Cuarto de stream (`esc-cuarto-01.png`, `esc-cuarto-02.png`)
```
3D animated environment, Pixar-style, vibrant saturated colors, cinematic lighting, high detail, 8k render, no characters. Small bedroom gaming streaming setup at night, pink and purple LED strip lights on the walls, giant pink gaming chair with cat ears, big curved monitor showing a colorful fantasy pixel game and a live chat on the side, professional microphone on an arm, ring light, shelf with plushies and a cat bed, poster of a pixel heart on the wall, window with city lights behind. Wide shot, vertical 9:16 framing.
```
Segunda imagen: cambia `Wide shot` por `View from behind the monitor facing the empty gaming chair, webcam point of view`.

### Cocina de la abuela (`esc-cocina-01.png`, `esc-cocina-02.png`)
```
3D animated environment, Pixar-style, vibrant saturated colors, cinematic lighting, high detail, 8k render, no characters. Cozy traditional Mexican kitchen, warm orange lighting, colorful talavera tiles, clay pots hanging on the wall, wooden table with a flowered tablecloth, a lit religious-style candle on the table, old box TV on the counter, framed old photo on the wall slightly blurry. Wide shot, vertical 9:16 framing.
```
Segunda imagen: cambia `Wide shot` por `Medium shot of the wooden table with the candle, framed photo in the background`.

### Pasillo oscuro (`esc-pasillo-01.png`)
```
3D animated environment, Pixar-style, cinematic lighting, high detail, 8k render, no characters. Narrow dark apartment hallway at night, cold blue lighting, one flickering ceiling light bulb, long shadows, worn carpet, door at the end slightly open with pink neon light leaking out, suspenseful mood. Vertical 9:16 framing, camera at eye level looking down the hallway.
```

### Mansión de Krystal (`esc-mansion-01.png`, `esc-mansion-02.png`)
```
3D animated environment, Pixar-style, vibrant saturated colors, cinematic lighting, high detail, 8k render, no characters. Huge exaggerated luxury living room, everything gold, giant crystal chandelier, golden streaming setup with three monitors, ring lights, glass cabinets full of golden trophies, white marble floor, large portrait of a blonde woman on the wall. Wide shot, vertical 9:16 framing.
```
Segunda imagen: cambia `Wide shot` por `Medium shot of the golden streaming setup with three monitors`.

### Oficina del Manager (`esc-oficina-01.webp`)
```
3D animated environment, Pixar-style, vibrant saturated colors, cinematic lighting, high detail, 8k render, no characters. Small flashy manager office at night, purple velvet walls, shiny gold desk, big purple velvet chair, a wall of many screens showing a colorful live stream and a huge viewer counter, stacks of cartoon play money on the desk, golden piggy bank, neon sign shaped like a golden coin, window with city lights behind. Wide shot, vertical 9:16 framing. Avoid: people, characters, photorealistic, live action, anime, 2D, brand logos, real platform logos, real currency symbols, licensed characters.
```

### Ciudad de noche (`esc-ciudad-01.webp`)
```
3D animated environment, Pixar-style, vibrant saturated colors, cinematic lighting, high detail, 8k render, no characters. Big colorful cartoon city at night seen from above, tall buildings with warm lit windows, glowing streets, one apartment window in the center glowing pink and purple neon, starry sky with a crescent moon. Wide aerial shot, vertical 9:16 framing. Avoid: people, characters, photorealistic, live action, anime, 2D, brand logos, real landmarks, text.
```

### Llamada de la abuela (`prop-llamada-abuela.webp`)
```
3D animated render, Pixar-style, vibrant saturated colors, soft cinematic lighting, high detail, no characters. Close-up of a smartphone screen with a generic unbranded incoming call interface, no logos, caller name "Abuela" with a grandmother emoji, green answer button and red decline button, soft pink glow. Vertical 9:16 framing. Avoid: people, characters, photorealistic, brand logos, real phone brand, misspelled text.
```
