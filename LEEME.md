# Reina de Corazones · XV años · Two Design

Esta carpeta está completa: invitación, admin y panel de la familia. No depende de ninguna otra.
Es el mismo motor que La Debutante, Dolce Vita y Nácar de Orquídeas (admin, panel, Firebase); cambia el diseño (`index.html`, `img/`, `modelo.js`) y los textos son de XV años, no de boda.

Demo: Camila Renata · sábado 4 de diciembre de 2027 · misa en la Iglesia de Santo Domingo (zona 1) y recepción en Casa Escarlata (nombre inventado), Ciudad de Guatemala.
Evento de la demo en Firebase: `camilarenataxv2027` (nuevo, separado de los demás modelos).

## Lo propio de este diseño

- Tema: póker y cuento de las maravillas en rojo: terciopelo carmesí, marfil y oro, cartas, rosas rojas, llave dorada, reloj de bolsillo y piso de ajedrez. Sin personajes ni marcas.
- Apertura: video real (`img/sobre.mp4`, 5 s, sin sonido; primer cuadro `img/sobre-poster.webp`) de un sobre marfil con filo dorado sobre terciopelo rojo.
  Al tocar el sello de lacre rojo "Mis XV", la solapa se abre y sale un abanico de cartas de póker con la reina de corazones.
  Al final brillan destellos dorados y marfil (dibujados en un canvas) mientras el video se desenfoca y se funde con la portada. El sello y el destinatario escrito en la solapa son HTML encima del video.
- Portada fotorrealista (`img/portada.webp`): escenario con cortinas de terciopelo y borlas doradas, una gran carta marfil con filigrana de oro (el nombre, la fecha y el lugar se escriben dentro con un fundido lento) y abajo cartas, rosas, llave, reloj y taza sobre mármol de ajedrez. Un destello recorre la portada al abrirse.
- Interior: un solo fondo continuo de terciopelo carmesí (`img/terciopelo.webp`, en mosaico sin costuras). Cada sección lleva un objeto fotografiado sobre el mismo terciopelo, con el tono igualado al fondo y los bordes fundidos por máscara (sin recuadros).
  - Mi familia: corona de oro con rubíes (`img/corona.webp`), frase en caligrafía, papás y padrinos.
  - Reserva la fecha: mano con guante blanco de satín que sostiene una tarjeta (`img/mano.webp`) con el día y la hora escritos encima en HTML, calendario del mes con el día marcado por un corazón de oro, y cuenta regresiva dentro de un marco barroco dorado (`img/cartela.webp`).
  - Galería: solo fotos, en impresiones marfil ligeramente inclinadas con un corazón al pie; flechas, puntitos de perla y vista grande (`img/galeria-1.webp` … `galeria-6.webp`, 720×900).
  - Misa (`img/misa.webp`: fachada de una iglesia colonial iluminada al anochecer que se funde con el terciopelo) y Recepción (`img/recepcion.webp`: copas, llave, rosas y cartas): título, hora, lugar en caligrafía, dirección y botones de Google Maps y Waze.
  - Itinerario: objetos reales a los lados de un hilo de perlas (`img/ic-iglesia` campana, `ic-brindis` copas, `ic-tiara` tiara de rubíes, `ic-vals` caja musical, `ic-cena` plato, `ic-zapatilla` zapatilla roja, `ic-pastel` pastel, `ic-candelabro` candelabro). Se llena solo con el itinerario del admin.
  - Código de vestimenta: accesorios de gala sobre terciopelo (`img/vestimenta.webp`: corbatín, guantes, bolso dorado, mancuernillas, perlas y rosa), etiqueta, colores sugeridos con aro de perlas (enlace a Pinterest) e ideas para ellas y ellos (dos columnas iguales con los botones al mismo nivel). El rojo y el blanco quedan para la quinceañera.
  - Playlist (gramófono), Álbum digital (cámara antigua, QR en tarjeta marfil, hashtag), Lluvia de sobres (sobres con lacre y llave) y Buenos deseos (pluma y tintero; las notas son cartas de póker marfil con corazones en las esquinas).
  - Confirmación: el pase se reparte boca abajo (reverso carmesí con rombos y corazón de oro) y se voltea solo al llegar, o al tocarlo. Por el frente es una carta marfil con filigrana (`img/pase.webp`) que lleva todo: el nombre del invitado, los lugares, la fecha límite, "¿Me acompañas?" y los botones. Al voltearse suelta destellos; luego se inclina con el dedo o el mouse y un brillo recorre el papel.
- Magia de cuento: al abrir la invitación caen pétalos de rosa meciéndose, y vuelven a caer cuando el invitado confirma que sí. Un polvo dorado muy fino y unos pocos palos de póker en filete dorado suben despacio sobre el terciopelo, como en un escenario iluminado. Al deslizar el dedo queda un rastro de polvo mágico. Las frases en caligrafía brillan en oro.
- Movimiento: al tocar cualquier parte salen destellos y corazoncitos dorados; los objetos flotan despacio; la mano mece la tarjeta de la fecha; el corazón del calendario late; los números de la cuenta regresiva giran como cartas; en el itinerario el hilo de perlas se dibuja y cada momento entra por su lado; las fotos de la galería se reparten al aparecer y los títulos se cierran al aparecer. Todo se apaga si el celular tiene activado "reducir movimiento".
- Detalles: filigrana dorada tipo hot stamping con brillo lento y un corazón bajo cada título, separadores de perlas, apariciones suaves, textos pequeños con tamaño mínimo para celular.
- Tipografía: Bodoni Moda para títulos y nombres, Pinyon Script para frases y lugares, Cormorant Garamond para textos y versalitas; Cinzel solo en el sello. Tinta marfil y oro sobre terciopelo; las ventanas emergentes son marfil con tinta carmesí.
- Música: vals en re menor de caja musical y cuerdas generado en el navegador (sin archivo de audio).
- Modo grabación para TikTok: `?video=1` abre solo y baja despacio.
- Ícono de pestaña: el sello de lacre rojo real del modelo. `img/og.jpg` es la portada con el nombre sobre terciopelo.
- Las imágenes se generaron en Higgsfield; las fotos de la galería son de demostración (se reemplazan con las de cada quinceañera).

Se publica tal cual (Cloudflare Pages, Netlify u otro hosting de archivos).

## Qué hay aquí

| Archivo | Para qué es |
| --- | --- |
| `index.html` + `img/` | La invitación (el diseño de este modelo) |
| `modelo.js` | Lo propio de este diseño: secciones, datos de ejemplo, íconos, tipografías y palabras de XV años |
| `campos.js` | Lista de textos y enlaces editables (respaldo para el admin) |
| `admin.html` | Admin de Two Design: invitados, textos, enlaces, funciones del panel, mensajes |
| `panel.html` | Panel de la familia: confirmaciones, mensajes, mesas en 3D, banquete, llegadas |
| `contenido.js`, `mensajes.js`, `firebase-db.js` | Motor (no hace falta tocarlos) |
| `firebase-config.js` | Conexión a Firebase y datos del evento |
| `panel.webmanifest` | Para instalar el panel en el celular |

Nota: en el motor, los campos internos se siguen llamando `novios` y `pareja` (así los lee Firebase y el dashboard). En este modelo guardan el nombre de la quinceañera.

## Para cada XV años nuevo

1. Copia esta carpeta completa y ponle el nombre del evento.
2. En `firebase-config.js` cambia:
   - `defaultEventId`: un nombre único, sin espacios ni acentos (ej. `valeriaxv2028`).
   - `pareja`: nombre de la quinceañera y fecha.
3. Publica la carpeta.
4. Entra al admin: `https://TU-SITIO/admin?k=CLAVE-DE-TWO-DESIGN`
   - **Invitación → Enlace de la invitación:** pega la dirección del sitio.
   - **Invitación → Datos de los XV años:** nombre, iniciales (sello del pase y clave), fecha, fecha límite, lugar, álbum, banco, itinerario y textos.
   - **Invitados:** agrégalos uno por uno o con **Subir lista** (Excel, Word, PDF, texto).
   - **Panel de la familia → Clave de la familia:** toca **Generar** (iniciales del sello + día y mes, ej. `cr-0412` para el 4 de diciembre), **Guardar clave** y copia el link para enviárselo.
5. Cambia en `index.html` la línea `og:image` por la dirección completa de `img/og.jpg`
   (es la imagen que se ve al compartir el link por WhatsApp).
6. Las fotos de la galería (`img/galeria-1.webp` a `galeria-6.webp`, verticales 4:5) se cambian reemplazando los archivos con el mismo nombre. La portada lleva el nombre en texto, así que se edita desde el admin.

Esta carpeta trae su propia clave de respaldo del panel (huella en `firebase-config.js` y `panel.html`); solo se usa mientras no se cree una clave desde el admin.

## Direcciones

- Invitación de un invitado: `https://TU-SITIO/?id=1`
- Panel de la familia: `https://TU-SITIO/panel?k=CLAVE-DE-LA-FAMILIA`
- Admin: `https://TU-SITIO/admin?k=CLAVE-DE-TWO-DESIGN`
- Vista previa del admin: `?preview=1` · Grabación: `?video=1` · Fases: `#hoy` y `#despues` en la vista previa

## Firebase

Cada evento vive en `eventos/{defaultEventId}` con estas secciones, que se crean solas:
`invitados`, `rsvp`, `deseos`, `contenido` (lo editado en el admin) y `panel` (grupos, mesas, plano, envíos, llegadas, ajustes).
Las reglas deben permitir leer y escribir en `contenido` y `panel` además de las de siempre.

## Si cambias el diseño de este modelo

Puedes cambiar estilos y textos libremente. Si cambias la estructura de `index.html`, conserva estas piezas que usan el admin y el panel:
`#gateName`, `#gName`, `#gPass`, `#gWord`, los botones `.yn` (Sí / No), `#stTxt`, `#wall`, `#dots`, `#openWish`,
`#tl` (itinerario), `#qrLink`, `#albumBtn`, `#qr`, `#openBank`, `a.cal`, `#monoT` y las secciones listadas en `modelo.js`.
Después vuelve a generar `campos.js`.
