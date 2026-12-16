# Webs de ejemplo para negocios locales

Tres webs de muestra, una por sector, para enseñarlas en el móvil a un negocio y que vea cómo quedaría la suya. **Son inventadas**: el nombre («Tu Barbería», «Tu Panadería», «Tu Bar»), los precios, los horarios y la dirección no son de ningún negocio real, y cada página lo dice en una franja arriba y en el pie. No llevan logos ni fotos de nadie.

| Web | Carpeta | Idea de diseño | Lo que hace |
|---|---|---|---|
| Barbería | `barberia/` | Azul y rojo de poste de barbero, titular enorme en letra condensada, suelo de baldosas | Precios, tarjeta de cliente, horario con aviso de «abierto hasta las…», cómo llegar, reserva por WhatsApp |
| Panadería | `panaderia/` | Mantel de cuadros azules, letra de rótulo de panadería | Panel **«Hoy sale del horno»** que cambia según la hora, precios con puntos, encargos, horario |
| Bar | `bar/` | Amarillo mostaza y negro de rótulo, posavasos giratorio «Tapa incluida con cada caña» | Carta con precio de tapa, media y ración, bebidas, horario (con cierre pasada la medianoche), reserva de mesa |

Capturas (primera pantalla en móvil y en ordenador) en `capturas/`:

| | Móvil | Ordenador |
|---|---|---|
| Barbería | ![](capturas/barberia-movil.png) | ![](capturas/barberia-escritorio.png) |
| Panadería | ![](capturas/panaderia-movil.png) | ![](capturas/panaderia-escritorio.png) |
| Bar | ![](capturas/bar-movil.png) | ![](capturas/bar-escritorio.png) |

## Cómo verlas

- **En el ordenador:** abre `barberia/index.html`, `panaderia/index.html` o `bar/index.html` con doble clic. Funcionan sin internet.
- **En el móvil:** hace falta que estén en una dirección web. Para eso se puede usar GitHub Pages, pero **publicaría estas páginas en internet con una dirección pública**. Son genéricas y llevan `noindex` (le piden a Google que no las muestre), así que el riesgo es bajo, pero es decisión vuestra. Hasta entonces se pueden pasar los archivos al móvil (carpeta `webs-ejemplo` completa, porque las páginas usan `fonts/`).
- **Probar el aviso de horario:** añade `?ahora=2026-12-19T01:00` a la dirección (sábado a la 01:00) y verás qué dice a esa hora.

## Qué se comprobó (y qué no)

Comprobado con un navegador automático (Chromium):
- El aviso de abierto o cerrado, con **33 casos**: cada franja, los límites exactos (justo al abrir, justo al cerrar), días cerrados, domingo, y el bar pasada la medianoche. Los 33 salen bien.
- El panel «Hoy sale del horno» de la panadería a cuatro horas distintas.
- Sin scroll horizontal a 320 px de ancho, un solo `h1` por página, enlaces internos que existen, botones de al menos 44 px, **cero peticiones a servidores externos** (las letras están en `fonts/`, no se piden a Google), el movimiento se apaga con «reducir movimiento».
- Contraste de colores: todo lo que se lee supera 5,2 a 1 (el mínimo recomendado es 4,5 a 1). Solo los guiones decorativos «–» de la carta del bar bajan a 3,1.

**No comprobado:** Safari, Firefox, móviles reales, lectores de pantalla. Probad en vuestros móviles antes de enseñarlas.

## Cómo convertir una en la web de un cliente

Cuando un negocio acepte, esto es lo que hay que cambiar en su `index.html`:

1. **Nombre** («Tu Barbería»…), título de la pestaña y descripción (`<title>`, `<meta name="description">`).
2. **Textos, precios y servicios** por los suyos. Los que no sean suyos, fuera.
3. **Horario, en dos sitios:** la tabla de la sección Horario y la lista `HORARIO` del `<script>` del final (minutos desde medianoche, domingo = 0; un cierre a las 02:00 se escribe 1560). Si solo se cambia uno, el aviso «abierto» y la tabla se contradicen.
4. **Teléfono y WhatsApp:** los botones llevan `href="#reserva"` a propósito. Sustituir por `tel:+34XXXXXXXXX` y `https://wa.me/34XXXXXXXXX`.
5. **Dirección** y el enlace «Cómo llegar» (la búsqueda de Google Maps con su dirección).
6. **Quitar** la franja «Web de ejemplo» y `<meta name="robots" content="noindex">` (si no, Google no la mostrará nunca), y **cambiar el texto del pie** por los datos del titular y el aviso legal (ver `../LEGAL.md`, apartado 8).
7. **Fotos:** solo del propio negocio, con su permiso. Las webs están pensadas para funcionar sin fotos; si se añaden, comprimidas y con texto alternativo.
8. No copiar su logo si no lo da él.

## Cosas legales de la web de un cliente (preguntar al gestor)

- **Datos del titular** en la web (nombre, domicilio, correo, NIF): es obligación de la LSSI para webs con actividad económica. Sin verificar en esta sesión.
- **Cookies y privacidad:** estas páginas no usan cookies, ni analítica, ni formularios, ni mapas incrustados, ni letras de Google. Por eso no hace falta banner de cookies. Si se añade algo de eso (formulario de contacto, Google Maps incrustado, estadísticas), hace falta política de privacidad y, según el caso, aviso de cookies.
- **Quién es el titular de la web** y a nombre de quién va el dominio. Lo recomendable es que **el dominio sea del cliente**, no tuyo; así no depende de ti si algún día quiere cambiar.

## Licencias

Las letras son de código abierto con licencia SIL OFL 1.1 (se pueden usar y redistribuir en webs de clientes). Las licencias están junto a los archivos, en `fonts/LICENSE-*.txt`: Archivo (barbería), Young Serif y Hanken Grotesk (panadería), Bricolage Grotesque (bar).

## Material de venta

En `venta/` hay tres borradores: guion para la visita en persona, plantilla de presupuesto y mensajes para quien los pida. **Son borradores: que los revise el gestor o el CADE antes de usarlos**, y no se envía nada a negocios que no lo hayan pedido (ver `../LEGAL.md`, apartado 8).
