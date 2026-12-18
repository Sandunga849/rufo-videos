# Rufo: vídeos cortos (1080x1920, 30 fps)

## Ahorro de uso (leer siempre)
- Una sesión nueva por cada vídeo. No seguir en sesiones largas: cada mensaje relee todo el historial.
- Todo lo necesario para hacer un vídeo vive en este repo: scripts, personajes, fondos y configuración. Al terminar cada vídeo, haz commit y push del código y los recursos nuevos, no de los cuadros ni de los renders intermedios.
- Respuestas cortas. No pegues logs enteros: usa `tail -n 20`.
- Lanza los renders en segundo plano y espera el aviso de fin. No revises el progreso cada poco tiempo.
- No abras los .mp4 ni imágenes a tamaño completo. Para revisar, saca 2 o 3 miniaturas pequeñas (`scale=360:-1`).

## Render rápido (obligatorio en el script de render)
- Envía los cuadros a ffmpeg por tubería (`-f rawvideo -pix_fmt rgb24 -i -`). Nunca guardes un PNG por cuadro.
- Reparte los cuadros entre todos los núcleos (`multiprocessing.Pool(os.cpu_count())` con `imap`, en orden).
- Carga imágenes y fuentes una sola vez. Guarda en caché las capas fijas y cada subtítulo ya dibujado.
- Zoom y paneo: `img.resize((W, H), Image.BILINEAR, box=(x0, y0, x1, y1))`. No uses LANCZOS en cada cuadro.
- Si un cuadro es igual al anterior (pausas, planos quietos), no lo vuelvas a dibujar: reenvía los mismos bytes.
- Codifica con x264 `-preset veryfast -crf 20 -pix_fmt yuv420p`.
- Saca primero un borrador a 540x960 para revisar. El render final a 1080x1920 solo cuando esté aprobado.

## Cómo se hace un vídeo
(Pendiente: lo completa la sesión de Rufo. Pasos, comandos y dónde están los personajes, en menos de 40 líneas.)
