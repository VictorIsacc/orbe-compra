# Orbe Compra · versión 6

PWA independiente, para móvil y ordenador. Mantiene el identificador de instalación y la clave de almacenamiento de la versión anterior; las listas existentes se conservan al actualizar en el mismo origen y navegador.

## Publicación
Subir todos los archivos de esta carpeta al directorio raíz de un repositorio propio (por ejemplo, `orbe-compra`) y habilitar GitHub Pages por HTTPS. La instalación y el funcionamiento sin conexión requieren una primera carga correcta en HTTPS (o localhost) con un navegador compatible. No se requieren servidores de datos ni cuentas.

## Compra familiar
1. Cada persona crea su lista y selecciona sus productos y cantidades.
2. Pulsar **Guardar o compartir JSON**. Se exportan los pendientes por defecto; se puede incluir también lo comprado. Elegir **Compartir JSON** si el sistema admite compartir JSON, o **Guardar JSON** y adjuntarlo como documento en WhatsApp.
3. La persona que compra descarga los adjuntos recibidos, abre Orbe Compra y pulsa **Importar y unir listas**. Puede seleccionar varios archivos simultáneamente o uno a uno. Opcionalmente incluye la lista abierta.
4. Por defecto, se conserva la cantidad mayor entre las listas. También se puede elegir sumar cantidades. Se agrupan las coincidencias de nombre sin distinguir mayúsculas, tildes o espacios repetidos, y se evita añadir dos veces el mismo archivo. Las distintas variedades no se fusionan automáticamente. Revisar cantidades manualmente después de seleccionar todas las fuentes y el criterio.
5. Poner nombre a la lista y pulsar **Crear lista conjunta**. Las originales no se modifican. Los productos se agrupan por sección y se ordenan alfabéticamente. Los productos propios nuevos se incorporan al catálogo local.
6. En el modo supermercado, tocar cada producto al meterlo en el carrito; se puede deshacer desde el apartado de comprados.

## Iconos
Cada producto tiene un icono representativo; para aquellos sin emoji específico se usa un icono de familia o sección. Los productos propios admiten un emoji opcional. Se usan iconos Unicode locales, que pueden variar según el sistema operativo.

## Privacidad y límites
Las listas permanecen en el navegador; el intercambio se hace por archivos JSON, no por sincronización en tiempo real. No se necesita acceder a WhatsApp desde la app. La disponibilidad del menú de compartir archivos depende del dispositivo. No se cambia el identificador de la PWA ni se borra el almacenamiento de la versión anterior.

En la versión 3, ambas acciones son independientes y mantienen abierto el diálogo. Compartir JSON abre el selector nativo de aplicaciones cuando se admite el archivo. Si no está disponible o se cancela, no se inicia una descarga automática; se puede elegir Guardar JSON manualmente. El envío efectivo depende de la aplicación seleccionada.

## Navegación por secciones (v4)
En el móvil, un desplegable permite elegir cualquiera de las secciones y dos flechas permiten avanzar o retroceder. Se indica la posición (por ejemplo, 3 de 24). En ordenador se mantienen también las pestañas horizontales. La búsqueda sigue siendo global; elegir una sección limpia la búsqueda. Desde la versión 6, al cambiar de sección desde una posición desplazada se muestra el inicio de los nuevos productos.

## Versión 5: familias y variedades
- 156 familias desplegables y 1.625 nombres únicos de productos y variedades, distribuidos en 24 secciones.
- El catálogo conserva los productos previos y muestra las variedades en una ventana; la búsqueda permite añadir cualquier variante directamente.
- Los nombres completos se guardan y exportan mediante el mismo formato JSON v1. Solo se fusionan coincidencias de nombre normalizado; la versión genérica no se fusiona con una variedad.
- Papel higiénico húmedo agrupado con papel higiénico (las listas antiguas se reorganizan sin cambiar el nombre).
- Mismo identificador y almacenamiento local; caché v5 con variants.js.
- Ampliación de conservas, aceites, aceitunas, cervezas, platos cocinados, papel higiénico, perfumería, cosmética y cuidado capilar.
- Catálogo orientativo de supermercado español; no depende del inventario de una cadena.


## Vista previa al compartir (WhatsApp y otras aplicaciones)
Se incluyen etiquetas Open Graph y Twitter Card en index.html, con el icono original de 512 × 512. La dirección configurada es https://victorisacc.github.io/orbe-compra/. Si se publica con otro nombre o usuario, sustituir esta dirección en todas las etiquetas de vista previa y canonical por la definitiva. La imagen debe ser públicamente accesible por HTTPS. La aplicación que recibe el enlace decide si muestra la vista previa y puede conservarla temporalmente en caché.

## Barra de secciones persistente (v6)
El selector y las flechas permanecen visibles bajo la cabecera mientras se recorre el catálogo. En ordenador también se mantienen las pestañas. Al salir del catálogo, la barra deja de ocupar espacio. Se conservan las listas, el identificador de instalación y la vista previa Open Graph de GitHub Pages.

## Accesos rápidos en la barra persistente (v6.1)
Mientras se añaden productos, «Guardar / compartir» abre directamente el diálogo JSON sin volver al inicio; «Mis listas» vuelve arriba para acceder a las listas, importar y unir archivos. La exportación se habilita al añadir productos. Se conserva la ubicación en el catálogo al cerrar el diálogo.

## v6.2: compartir sin buscar archivos
- Compartir enlace, enviar directamente por WhatsApp y copiar enlace. El enlace contiene los datos de la lista en su fragmento, sin servidor ni cuenta. No está cifrado: compartir solo con quien se desee.
- Al abrir un enlace, la lista se añade a la selección de importación; esta se conserva localmente hasta crear la lista conjunta o vaciar la selección. También se pueden pegar varios enlaces en el diálogo de unión.
- Compartir TXT con contenido JSON idéntico; se admiten TXT y JSON al importar. Se conserva Guardar JSON y Compartir JSON si el navegador lo permite.
- Si WhatsApp directo excede el límite preventivo de longitud, usar compartir enlace o copiar y pegar. La recepción requiere la versión actualizada.
