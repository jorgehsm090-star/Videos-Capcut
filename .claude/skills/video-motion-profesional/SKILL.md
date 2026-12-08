---
name: video-motion-profesional
description: Edita o crea videos profesionales en motion graphics a partir de una voz en off y material (presentación, fotos, logo), sincronizados palabra por palabra.
---

# Video profesional en motion graphics
Objetivo: un video que parezca hecho por un editor de agencia, no
diapositivas animadas. Diseña cada escena desde cero según su contenido.

## Entradas
- Audio de la voz (archivo o resultado de Higgsfield).
- Contenido: presentación (.pptx/.pdf), fotos, logo, datos.
- Marca: nombre, color de acento, tipografía (si no hay: Inter + color del logo).
- Formato: 16:9 1080p por defecto (9:16 para redes). Duración = audio + 2–3 s.

## Proceso
1. Tiempos por palabra: transcribe con faster-whisper (word_timestamps=True),
   en el sandbox de Higgsfield si aquí no se pueden descargar modelos.
   Cada escena empieza 0.35 s antes de su primera palabra; cifras, nombres
   y palabras clave entran justo cuando se dicen.
2. Material original: extrae las imágenes de ppt/media del .pptx (no
   capturas de diapositivas) y lee textos y cifras para no inventar datos.
3. Escenas según contenido:
   - Títulos que entran palabra por palabra con máscara (easing expo-out).
   - Etiqueta superior con línea de acento que se dibuja.
   - Cifras con contador animado + comparación visual (cuadritos, "3×", iconos).
   - Listas como etiquetas que aparecen al ritmo de la voz.
   - Datos por región: barras que crecen + mapa con puntos que laten.
   - Procesos: imagen que cambia por fundido + barra de avance de pasos.
   - Proyectos: foto a pantalla completa con degradado, nombre grande,
     ubicación con pin, descripción y contador "01 / N".
   - Movimiento de cámara lento en todas las fotos.
4. Sistema visual: fondo oscuro, un solo color de acento, una tipografía,
   márgenes fijos, barra superior con logo y sección activa, línea de
   avance abajo, degradados detrás de todo texto sobre foto.
5. Transiciones: barrido de panel con borde de acento entre secciones,
   fundido con acercamiento entre cifras, barrido con borde de color entre
   proyectos. El texto nunca se encima.
6. Intro con imagen + frase + logo; cierre con logo, lema y contacto,
   2–3 s después de la voz y fundido a negro.

## Implementación
- Usa las herramientas de video de Higgsfield si pueden recibir el
  material. Si no, renderiza localmente: Python con PIL + numpy (escenas
  como funciones del tiempo, transformaciones afines para la cámara) hacia
  ffmpeg a 30 fps en partes paralelas, y une el audio.
- Sin grano. H.264, CRF ~19, -tune animation, +faststart, menos de 100 MB.

## Control de calidad
- Antes del render final, revisa hojas de fotogramas de cada sección:
  legibilidad, nada cortado, contadores que terminan antes del corte,
  transiciones limpias. Corrige y vuelve a revisar.
- Respeta textos y datos. Si algo se contradice o falta, avisa en vez de inventar.

## Entrega
- Envía el MP4 con un resumen breve por sección y los puntos a revisar.
