# Rufo: vídeos cortos (1080x1920, 30 fps)

## Ahorro de uso (leer siempre)
- Una sesión nueva por cada vídeo. No seguir en sesiones largas: cada mensaje relee todo el historial.
- Todo lo necesario para hacer un vídeo vive en este repo: scripts, personajes, fondos, música y configuración. Al terminar cada vídeo, haz commit y push del código y los recursos nuevos, no de los cuadros ni de los renders intermedios.
- Respuestas cortas. No pegues logs enteros: usa `tail -n 20`.
- Lanza los renders en segundo plano y espera el aviso de fin. No revises el progreso cada poco tiempo.
- No abras los .mp4 ni imágenes a tamaño completo. Para revisar, saca 2 o 3 miniaturas pequeñas (`scale=360:-1`).

## Render rápido (obligatorio en el script de render)
Medido: un vídeo de 2 min pasa de ~27 min a ~1,2 min con estas reglas.
- Envía los cuadros a ffmpeg por tubería (`-f rawvideo -pix_fmt rgb24 -i -`). Nunca guardes un PNG por cuadro.
- Reparte los cuadros entre todos los núcleos (`multiprocessing.Pool(os.cpu_count())` con `imap`, en orden).
- Carga imágenes y fuentes una sola vez. Guarda en caché las capas fijas y cada subtítulo ya dibujado.
- Zoom y paneo: `img.resize((W, H), Image.BILINEAR, box=(x0, y0, x1, y1))`. No uses LANCZOS en cada cuadro.
- Si un cuadro es igual al anterior (pausas, planos quietos), no lo vuelvas a dibujar: reenvía los mismos bytes.
- Codifica con x264 `-preset veryfast -crf 20 -pix_fmt yuv420p`.
- Saca primero un borrador a 540x960 para revisar. El render final a 1080x1920 solo cuando esté aprobado.

## Criterios del proyecto
Lo rellenó la sesión original de Rufo con todo lo que pidió el usuario. Al usuario le costó mucho llegar a este acabado: respétalo al pie de la letra salvo que diga otra cosa. Valores exactos, nunca aproximados.

### Estilo de vídeo
(Pendiente.) Visto en los vídeos ya hechos: vertical 1080x1920, 30 fps, H.264 + AAC, entre 50 s y 1 min 45 s; subtítulos palabra por palabra en blanco con borde negro y palabras clave en rojo; bocadillos de diálogo blancos.

### Animaciones
(Pendiente: tipo de movimiento de cámara y de personajes, transiciones, ritmo de cortes.)

### Personajes
(Pendiente: una ficha por personaje con nombre, aspecto, ropa exacta y colores, personalidad, cómo habla y sus archivos en `assets/personajes/`. Como mínimo: Rufo con su vestimenta exacta, Luna, Kiki (la gallina o pollo del salón), la abuela, la maestra, el panadero y todos los demás que hayan salido en los vídeos.)

### Voz
(Pendiente: el acabado final que aprobó el usuario. Herramienta y modelo, voz exacta (nombre e ID), idioma y acento, velocidad, tono, todos los ajustes (estabilidad, similitud, estilo…), el postproceso (ecualización, cambio de tono, efectos) y la función o el comando exacto que la genera. Si cada personaje tiene su voz, una línea por personaje. Guarda una muestra de referencia de unos 10 s en `assets/voz/`. Sin claves: solo el nombre de la variable de entorno.)

### Música y sonido de fondo
(Pendiente: los audios que envió el usuario, en `assets/musica/`, y los efectos de sonido, en `assets/sonidos/`. Cuándo se usa cada uno, volumen exacto respecto a la voz (en dB), si baja cuando hay voz, fundidos de entrada y salida, si se repite en bucle y el comando exacto de mezcla.)

### Subtítulos y textos
(Pendiente: fuente y su archivo, tamaño, colores, cuándo se resalta una palabra, bocadillos.)

### Guion y formato
(Pendiente: duración, estructura, gancho inicial, cierre, vídeos en varias partes.)

## Cómo se hace un vídeo
(Pendiente: pasos y comandos, en menos de 40 líneas.)

## Ejecutar en local
(Pendiente: programas a instalar (ffmpeg, versión de Python, fuentes), `pip install -r requirements.txt` y variables de entorno necesarias.)
