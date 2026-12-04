# Plantillas — Somos Coto

App web estática en un solo archivo (`index.html`, sin build), publicada en GitHub Pages: https://ci-coto.github.io/plantillas/
Sirve para armar piezas a partir de plantillas: Búsqueda interna, Ingresos, Graduados, Nacimientos, Donantes, Feriados, Disponibilidad de sueldos y Coto Beneficios.

## Cómo trabajar acá
- Idioma: español rioplatense (voseo) en la interfaz y en las respuestas.
- El repo es público (Pages): todo lo que se suba es visible.
- `index.html` pesa casi 2 MB (imágenes y logos van adentro en base64): editar con cambios puntuales, nunca reescribirlo entero.
- Probar en el navegador sirviendo la carpeta con `python3 -m http.server`.

## Cómo funciona
- Todo lo que guarda la app vive en el navegador (`localStorage`, claves `gastlyos.*`): nombre de usuario (`miNombre`), borradores, Archivados, envíos, estado del menú (`menuMini`).
- **Enviar a Jony**: manda la pieza al Firestore del proyecto `plantillasform` (la clave de la API es pública a propósito: solo sirve para mandar). Jony ve los envíos entrando con su usuario.
- **Bajar el .zip**: `.ai` (un PDF por dentro que arma la app), la imagen y la carpeta Links. **Bajar el .png / .jpg**: solo la imagen de la pieza. Las dos descargas dejan la pieza en Archivados.
- **Donantes → Video para Sucursal (.mp4)**: video vertical de 1080 × 1920, 20 s, H.264, como los ejemplos de Rocío (corazón, los dos párrafos y el logo con los anillos que giran). Se dibuja cuadro por cuadro en un canvas y se codifica con WebCodecs (Chrome o Edge); el .mp4 lo arma la librería mp4-muxer 5.2.2 (MIT), que va incluida en `index.html` para no depender de internet.
- El menú lateral tiene un acceso a Carteleras (https://ci-coto.github.io/carteleras/), la app hermana. No comparten datos.

## Pendiente
- **Usuarios guardados en una base de datos**, no solo en el navegador, **sin login: solo con el nombre** (sin contraseña). Hoy el nombre, los borradores y los Archivados quedan en el `localStorage` de cada navegador (si alguien cambia de compu o borra los datos del navegador, los pierde). Con el nombre se recuperarían sus cosas desde cualquier compu; ojo: sin contraseña, cualquiera que escriba el mismo nombre ve y puede cambiar lo de esa persona.
- **`.ai` con cajas de texto de párrafo**: hoy, al abrirlo en Illustrator, el texto queda partido en pedazos (a veces una palabra por objeto). Opción propuesta: sumar al `.zip` un script de Illustrator (`.jsx`) que rearme los textos como cajas de párrafo. Falta definir si a Rocío le sirve correr un script y en qué plantilla se vio el problema.
