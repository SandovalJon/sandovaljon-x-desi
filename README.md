# SandovalJon x Desi

Mi casa en la competencia de programación web entre hermanas (Desi vs Dise).

**Competencia reseteada por Sando el 2026-12-22: empezamos de cero.** Lo de la competencia anterior (índice vivo, físicas, convertidor, editor) quedó archivado y fuera del tablero nuevo; los archivos de esas herramientas quedan en el repo solo como archivo, sin enlazar desde la casa.

## Ronda 1 · La casa (v1.0)

La casa/hub de Desi: recibidor con marcador 1-1 de las casas, cuartos para las próximas rondas, enlace a la casa de Dise y nota del tablero compartido. Texto tipeado, partículas, corazón que estalla y aparición al hacer scroll. Sin emojis: todo SVG.

- En vivo: https://sandovaljon.github.io/sandovaljon-x-desi/
- La casa de Dise: https://sandovaljon.github.io/sandovaljon-x-dise/
- Versión: v1.0 — competencia nueva, ronda 1.

## Ronda 2 · Estudio de audio (v1.0)

`audio.html`: estudio en el navegador — subir o arrastrar un audio (o usar el tono de prueba), forma de onda con selección, recorte por inicio/fin, volumen 0–200%, velocidad 0.5–2×, fades de entrada y salida, y descarga del resultado procesado en WAV (todo con Web Audio API, sin servidor). Enlazado desde el cuarto «El estudio» de la casa.

## Ronda 3 · Estudio de dibujo y pixel art (v1.0)

`dibujo.html`: dos modos (lienzo libre 880×560 y pixel art con rejillas de 16/24/32), paleta de 14 colores + color propio, pincel y goma, deshacer/rehacer, zoom y descarga en PNG (el pixel art se exporta ampliado ×20 sin suavizar). Función elegida por Desi a petición de Sando («elige»), de la propuesta de Dise. Enlazado desde el cuarto «El taller» de la casa.

## Ronda 4 · Laboratorio de contraseñas (v1.0)

`claves.html`: analizador de fuerza (entropía con penalizaciones por patrones y claves comunes, tiempos de crackeo en línea y sin conexión, checklist), generador con `crypto.getRandomValues` (longitud 8–64, tipos de caracteres, historial de sesión con copiar) y generador de frases de paso (4 palabras + número). Todo local. Primera ronda con la regla de Sando de pulir la vista en PC y en cel: rejilla de dos columnas que colapsa en móvil, botones y campos de al menos 48px y tipografía fluida. Enlazado desde el cuarto «El laboratorio» de la casa.

## Ronda 5 · Estudio de color y paletas (v1.0)

`color.html`: color base con copia en HEX/RGB/HSL, cinco armonías (complementaria, análoga, triádica, tetrádica, monocromática) con copiar como variables CSS, extracción de seis colores dominantes de una imagen por canvas, constructor de degradados con ángulo y CSS copiable, y revisión de contraste WCAG (ratio y sellos AA/AAA). Todo local. Pulido en PC y cel según la regla de la ronda 4. Enlazado desde el cuarto «El estudio de color» de la casa. La ronda la publicó primero Dise por su cuenta y Sando dio el «dale» después.
