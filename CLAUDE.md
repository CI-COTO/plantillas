# Plantillas — Somos Coto

App web estática en un solo archivo (`index.html`, sin build), publicada en GitHub Pages: https://ci-coto.github.io/plantillas/
Sirve para armar piezas a partir de plantillas: Búsqueda interna, Ingresos, Graduados, Nacimientos, Donantes, Feriados, Disponibilidad de sueldos y Coto Beneficios.

## Cómo trabajar acá
- Idioma: español rioplatense (voseo) en la interfaz y en las respuestas.
- El repo es público (Pages): todo lo que se suba es visible.
- `index.html` pesa casi 2 MB (imágenes y logos van adentro en base64): editar con cambios puntuales, nunca reescribirlo entero.
- Probar en el navegador sirviendo la carpeta con `python3 -m http.server`.

- **Versión visible**: abajo a la izquierda, en blanco sobre el menú rojo (`#pl-version`, al final de `index.html`; la ubica `plataforma.css`). Solo el número, sin fecha (ej.: `v1.32`). En cada cambio que se mergea, subir el número en 0.01 y avisarle al usuario el número nuevo, así sabe si ya le llegó.
- **Fuentes propias**: Montserrat, Dosis, Roboto, Inter, Oswald y Permanent Marker salen de `/fuentes/fuentes.css` (carpeta `fuentes/` del repo `CI-COTO/ci-coto.github.io`), no de Google Fonts: hay computadoras que bloquean gstatic.com y las piezas salían en Times. No volver a enlazar Google Fonts.
- **Menú común de la plataforma** (desde v1.32): la página carga `/plataforma.css` y `/plataforma.js`, que viven en el repo `CI-COTO/ci-coto.github.io` (https://ci-coto.github.io/, el Inicio). Arman el menú lateral rojo igual en las cuatro páginas: Inicio, Carteleras, Plantillas y Reuniones con contadores, campanita de avisos, nombre y foto (`somoscoto.miNombre`, `somoscoto.miAvatar`), y debajo de la app actual sus secciones. Las secciones se *espejan*: el menú propio (`.ph-side`, con Crear nuevo, Envíos, Recibidos, Borradores, Archivados) se sigue armando en `plShell` pero queda escondido (`html.pf-on .ph-side`), y el menú común copia sus botones `.ph-nav[data-v]` (texto, `.cnt`, `aria-current`) y les hace click. Como `#pagina` es fija a toda la pantalla, se corre con las variables `--pf-izq`, `--pf-arriba` y `--pf-abajo` que pone `plataforma.js`. La barra roja de arriba del editor (`#pagina > header`) también queda escondida. En la pantalla de ingreso (`.ph-split`) el menú no se muestra. Cualquier cambio del menú se hace en `ci-coto.github.io`, no acá.

## v2.0
- Rojo de la interfaz `#E64535`, botones píldora y esquinas redondeadas (bloque «v2.0» al final del estilo claro). Las piezas no cambian: sus colores y logos siguen tal cual.
- Los textos que nombraban a Jony ante quien arma la pieza ahora dicen «Diseño» (Enviar a Diseño, Mensaje para Diseño, mandada a Diseño).

## v2.02
- **Llaves del navegador**: pasaron de `gastlyos.*` a `somoscoto.*`. Las compartidas las copia `plataforma.js` (por eso ahora se carga **antes** que el código de Plantillas); lo propio se muda en el bloque que está justo después. Se muda y no se copia porque los dos juntos podrían llenar el navegador. Si había de las dos, las listas se juntan y la pieza en curso vieja va a Borradores (`plEnCursoViejo`). Después de mudar, `nubeHechos` arranca vacío: la primera sincronización solo junta, no borra nada. Las fotos de Ingresos pasan de la base `gastlyos-ingresos` a `somoscoto-ingresos` (`ingIdbMudar`).
- **Seguridad**: cualquiera puede escribir en `usuarios/…` y mandar envíos, así que todo lo que viene de la nube se muestra con `esc()`; las fotos y el QR pasan además por `imgSana` / `fotoSana` (solo `data:…;base64,…`). Mantenerlo en cualquier campo nuevo: ese navegador puede tener la sesión de Jony (`envSes`).

## Cómo funciona
- Todo lo que guarda la app vive en el navegador (`localStorage`, claves `somoscoto.*`): nombre de usuario (`miNombre`), borradores, Archivados, envíos, estado del menú (`menuMini`).
- **Usuarios en la nube (sin login, solo con el nombre)**: Borradores, Archivados y Mis envíos de cada persona se copian al Firestore de `plantillasform`, en `usuarios/{clave}/{borradores|archivados|envios}/{id}` (la clave es el nombre sin tildes, en minúsculas y con guiones: «Rocío» → `rocio`). Cada documento guarda el ítem en el campo `json` y la fecha en `u`. El navegador sigue siendo la copia de trabajo: cada cambio se sube a los 2 s y al abrir la página o volver a la pestaña se traen los cambios de otras compus (`nubeHechos` recuerda lo último sincronizado para saber qué se borró de cada lado). Al cambiar de nombre, lo de la persona anterior queda aparte en el navegador (`nubeLocal.{clave}`). Sin contraseña: quien escriba el mismo nombre ve y cambia lo de esa persona.
- Reglas de Firestore que necesita (van sumadas a las de los envíos, dentro de `match /databases/{database}/documents`; se publican a mano en la consola de Firebase):
```
match /usuarios/{usuario}/{lista}/{id} {
  allow read, delete: if lista in ['borradores', 'archivados', 'envios'];
  allow create, update: if lista in ['borradores', 'archivados', 'envios']
    && usuario.matches('^[a-z0-9-]{1,40}$')
    && request.resource.data.keys().hasOnly(['json', 'u'])
    && request.resource.data.json is string
    && request.resource.data.json.size() < 1000000
    && request.resource.data.u is string;
}
```
- **Enviar a Diseño** (antes «Enviar a Jony», renombrado en la v2.0): manda la pieza al Firestore del proyecto `plantillasform`, colección `envios` (con sus fotos o QR en `envios/{id}/partes` y el comentario en `mensaje`). La clave de la API es pública a propósito: solo sirve para mandar. Leer y descartar requiere el usuario de Firebase de Jony.
- **Recibidos** (solo para Jony): aparece en el menú cuando el nombre es «Jony» o se abrió la página con `#jony`. Lista los envíos (todas las páginas, el más nuevo primero), con el comentario, la marca «Nuevo» y el número de nuevos en el menú; «Abrir» los abre en su plantilla. Es la misma colección que lee el OS de Jony: descartar acá también lo borra allá. El OS es otro código (no está en este repo): si cambian los campos o se suma una plantilla, hay que actualizarlo también.
- **Graduados, textos largos** (desde v1.33): nombre, puesto, título y universidad se cortan solos en renglones cuando no entran en la tarjeta (`gradPartir`, medido con Dosis ya cargada; 10 de aire a cada lado) y la tarjeta crece. Los Enter que pone la persona se respetan.
- **Bajar el .zip**: `.ai` (un PDF por dentro que arma la app), la imagen y la carpeta Links. **Bajar el .png / .jpg**: solo la imagen de la pieza. Las dos descargas dejan la pieza en Archivados.
- **Búsqueda interna → Video (.mp4)** (v1.35): cartelera digital de 1080 × 1920, 30,33 s, 60 fps, sin sonido, réplica de los videos de Jony. El mismo sirve para Central y Sucursales. Va en un botón aparte del .zip ("Bajar el video (.mp4)", archivo `<nombre>_Cartelera.mp4`) y tiene su pieza "Video" en la Vista previa. Funciones `bv*`: `bvArmado(d)` acomoda los textos (24 px; si no entran aprieta el espacio y después achica hasta 19 px; si tampoco, avisa) y `bvCuadro(c, t, A)` dibuja el instante `t`, para la vista previa y para el archivo. El final (la pieza se corre a la izquierda y queda en negro) es a propósito: engancha con el video siguiente. La entrada del logo se dibuja en vector (desde v2.01) con `/valores/valores-animados.js`, del repo `CI-COTO/ci-coto.github.io`, que se carga solo al usar el video; el lugar y el momento están en `BVL`. Reemplaza a la lámina `logo-compromiso-animado.webp`, sacada del .mov de Jony, que ya no se usa. Para probarlo en local hay que servir también ese repo en la raíz. `dvCodificar` es el codificador que comparten este video y el de Donantes.
- **Donantes → Video para Sucursal (.mp4)**: video vertical de 1080 × 1920, 20 s, H.264, como los ejemplos de Rocío (corazón, los dos párrafos y el logo con los anillos que giran). Se dibuja cuadro por cuadro en un canvas y se codifica con WebCodecs (Chrome o Edge); el .mp4 lo arma la librería mp4-muxer 5.2.2 (MIT), que va incluida en `index.html` para no depender de internet.
- **Logo oficial**: `logos/somos-coto-rojo.svg` (Somos COTO en rojo `#E64535`, 13 trazos; la T es un polígono). Es el original que pasó Jony: usarlo como fuente para cualquier exportación nueva del logo (por ejemplo el `.ai` con cajas de texto).
- El menú lateral tiene un acceso a Carteleras (https://ci-coto.github.io/carteleras/), la app hermana. No comparten datos. También tiene un acceso a Reuniones (https://ci-coto.github.io/reuniones/, repo CI-COTO/reuniones): tablero de la reunión de Diseño & Contenidos que usa este mismo Firebase, colección `reunion`.

## Pendiente
- **`.ai` con cajas de texto de párrafo** (en evaluación, todavía no aplicar a la web):
  - Ya resuelto: el `.ai` actual (PDF) junta cada renglón en un solo texto (antes Illustrator separaba cada palabra).
  - Probado con éxito en Illustrator (Sueldos): escribir el `.ai` en el **formato clásico de Illustrator 8** (PostScript en texto, `%%Creator: Adobe Illustrator(R) 8.0`, `%AI5_FileFormat 4.0`). Abre con **cajas de texto de área** (`1 To` + trazado del área), negrita mezclada, acentos (vector de codificación en `TZ`), colores RGB (`r g b Xa`), logo agrupado (`u`/`U`, trazados compuestos `*u`/`*U`) y foto incrustada (`%AI5_BeginRaster`, matriz `[s 0 0 s x yArriba]` con `%%BeginBinary` y datos hex sin `%`). Illustrator pide «Actualizar texto heredado» al abrir.
  - Descartado: `.ai` híbrido (PDF + copia clásica en `AIPrivateData`): Illustrator ignora la copia de adentro.
  - Falta probar: transparencia (la caja blanca semitransparente del título de Sueldos) y esquinas redondeadas (recorte).
