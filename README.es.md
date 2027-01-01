# Recibo a hoja

Recibo a hoja convierte una foto de recibo o un texto de recibo pegado en una fila verificada de una hoja de gastos con exportación CSV, para pequeñas empresas y profesionales independientes.

![Vista previa de la herramienta: una hoja de gastos con tres filas de recibos y una fila de totales](assets/preview.svg)

**Pruébelo:** https://oviainc.github.io/receipt-to-sheet/

## Qué construimos

Construimos esta herramienta para la pila que toda empresa pequeña conoce bien: recibos de papel en un cajón, en la guantera, en el bolsillo de un abrigo, cada uno un gasto pequeño que los libros necesitan y que nadie quiere teclear. Aquí un recibo se convierte en una fila en menos de un minuto, y la hoja está lista para descargar cada vez que los libros la necesitan.

Con esta herramienta, nosotros:

- Abrimos con una **empresa ficticia de demostración**, Verano Studio, cuyos tres recibos ficticios ya están extraídos como filas en la hoja, bajo un aviso claramente indicado, para que los totales y la descarga CSV ya tengan con qué trabajar; un clic borra la demostración para siempre y empieza vacío
- Añadimos una **foto** de recibo y leemos su texto en el dispositivo cuando el navegador lo permite (el motor de lectura Tesseract.js corre en la página, cargado desde una red pública de distribución), o **pegamos el texto del recibo** directamente; la foto en sí nunca se guarda y nunca sale del dispositivo
- **Extraemos el recibo en una fila de la hoja**: tienda, fecha, un resumen de artículos, subtotal, una primera columna de impuesto, una segunda columna de impuesto, total, método de pago y categoría, leídos desde el texto del recibo en inglés, francés o español, con decimales de coma o de punto
- Mantenemos **vacíos los campos que un recibo no muestra, nunca inventados**: una línea de impuesto ausente deja su columna de impuesto vacía, un recibo sin fecha deja la fecha vacía, y cada cifra de la hoja puede verificarse contra el papel antes de que la fila vaya a ninguna parte
- Mantenemos **cada celda de la hoja editable en el acto**: seleccione una celda y escriba para corregirla, añada una fila a mano, o borre una fila; la fila de totales vuelve a sumar el subtotal, las dos columnas de impuestos y el total a partir de las filas tal como están
- **Guardar la moneda en la fila**: cada fila de recibo lleva su propio código de moneda de tres letras, completado desde el recibo cuando el recibo nombra una y dejado vacío cuando no, y el código viaja en el CSV y en la copia JSON
- **Archivamos cada recibo bajo su mes**, leído de la fecha que su fila ya lleva, sin cambiar cómo se guarda el registro: un selector de mes sobre la hoja muestra un mes cada vez o todos los meses, una franja de resumen da a cada mes su número de recibos, subtotal, impuestos y total, y elegir un mes reduce la hoja, las cifras de un vistazo y la fila de totales a ese mes; editar la fecha de una fila la rearchiva al instante, y un recibo sin fecha queda en un grupo Sin fecha claramente indicado, el último de la lista
- **Marcar el recibo que puede estar dos veces en la hoja**: dos filas con la misma tienda, la misma fecha, el mismo total y la misma moneda se listan en una sección Control de duplicados con el importe contado de más, y una fila que coincide con una que ya está en la hoja se marca en el momento de extraerla; el control solo marca, una persona decide, y nada se elimina ni se fusiona, porque dos compras reales pueden coincidir
- **Releemos la hoja por categoría**: una sección Por categoría agrupa cada fila según la categoría escrita en ella, con el número de recibos, el subtotal, los impuestos y el total en cada categoría y la parte de cada categoría en el total de la hoja, la más grande primero; una fila sin categoría escrita queda en su propio grupo, para que el gasto sin clasificar sea una cifra leída al cierre, no una sorpresa en él
- **Releemos la hoja por tienda**: una sección Por tienda agrupa cada fila según la tienda escrita en ella, con el número de recibos, el subtotal, los impuestos y el total en cada tienda y la parte de cada tienda en el total de la hoja, la más grande primero; una fila sin tienda escrita queda en su propio grupo, para que el gasto sin tienda registrada sea una cifra leída al cierre, no un nombre que falta en él
- **Releemos la hoja por método de pago**: una sección Por método de pago agrupa cada fila según el método de pago escrito en ella, con el número de recibos, el subtotal, los impuestos y el total pagado de cada forma y la parte de cada método en el total de la hoja, la más grande primero; una fila sin método de pago escrito queda en su propio grupo, para que el gasto sin forma de pago registrada sea una cifra leída al cierre, no un vacío encontrado en él
- **Releemos la hoja por moneda**: una sección Por moneda agrupa cada fila según la moneda escrita en ella, con el número de recibos, el subtotal, los impuestos y el total en cada moneda, cada total solo en esa moneda y nunca sumado a otra, con más recibos primero; una fila sin moneda escrita queda en su propio grupo, para que el gasto sin moneda registrada sea una cifra leída al cierre, no una suma silenciosa a un total al que no pertenece
- **Revisamos la completitud de la hoja**: una sección Control de completitud relee cada fila según lo que aún le falta, cuenta las filas a las que les falta cada campo esencial, tienda, fecha, artículos, subtotal, total, categoría, método de pago y moneda, y las filas que los llevan todos, para que una fila incompleta sea una cifra leída al cierre, no un vacío encontrado por el contable
- **Releemos la hoja por mes**: una sección Por mes agrupa cada fila según el mes en el que cae su fecha y según la moneda escrita en ella, con el número de recibos, su parte de los recibos de la hoja, el subtotal, los impuestos y el total en cada mes y cada moneda, cada total solo en esa moneda y nunca sumado a otra, con el mes más reciente primero; una fila sin fecha queda en su propio grupo al cierre, y una fila sin moneda escrita queda aparte en su mes, para que el gasto sin fecha o sin moneda registrada sea una cifra leída al cierre, no una suma silenciosa a un mes o a un total al que no pertenece
- **Releemos la hoja por año**: una sección Por año agrupa cada fila según el año en el que cae su fecha y según la moneda escrita en ella, con el número de recibos, su parte de los recibos de la hoja, el subtotal, los impuestos y el total en cada año y cada moneda, cada total solo en esa moneda y nunca sumado a otra, con el año más reciente primero; una fila sin fecha queda en su propio grupo al cierre, y una fila sin moneda escrita queda aparte en su año, para que el gasto sin fecha o sin moneda registrada sea una cifra leída al cierre, no una suma silenciosa a un año o a un total al que no pertenece
- **Descargamos la hoja como CSV en cualquier momento**: toda la hoja, o el mes en vista cuando se elige un mes, una fila por recibo, columnas listas para contabilidad, y una fila de totales, lista para los libros; el nombre del archivo lleva el mes cuando se descarga un solo mes (por ejemplo receipt-to-sheet-2026-12.csv)
- Exportamos e importamos una **copia de seguridad JSON** de todo, en el mismo formato familiar que usan las demás herramientas de OVIA, para que el registro pueda pasar a otro dispositivo o entre herramientas
- Trabajamos en el conjunto completo de idiomas de OVIA desde un solo **selector de 76 idiomas**, con las exportaciones y los encabezados del CSV escritos en español, inglés o francés

## Para quién lo construimos

Empresas pequeñas, oficios, equipos de campo, estudios y profesionales independientes que gastan dinero real contra recibos de papel cada semana y entregan la pila a un contable, a una gestoría o a una hoja de cálculo al final del mes, en un idioma o en tres.

## Los idiomas, como debe ser

La interfaz lleva el conjunto completo de idiomas de OVIA: un **selector de 76 idiomas**, el inglés como fuente, los textos en francés y español escritos a mano, y los otros 73 idiomas pasando por el mismo flujo de traducción que el sitio de OVIA. La extracción lee el texto de los recibos en **inglés, francés y español** desde el principio, incluidos los rótulos de impuestos que esos idiomas imprimen, el IVA incluido en los recibos en español, y los encabezados del CSV y los textos de la hoja están escritos en **español, inglés o francés**, en el idioma escrito a mano elegido. Nada aquí pasa por una traducción automática palabra por palabra en esos tres idiomas.

Nota sobre el alcance: el extractor lee rótulos de recibo en inglés, francés y español, incluida la línea de IVA y la base imponible en los recibos en español; la revisión a mano en la hoja sigue disponible para cualquier campo que un recibo imprima de forma distinta.

## Cómo funciona la ventaja

- **Sus datos se acumulan aquí.** Cada recibo verificado en la hoja se suma a un archivo de gastos estructurado: tiendas, fechas, categorías, impuestos y totales que pueden buscarse, sumarse y entregarse. Ese registro creciente es un costo de cambio que ninguna caja de papel puede igualar.
- **La profundidad de idiomas es el nicho.** Las herramientas mundiales de gastos leen recibos en inglés y tratan los recibos en francés como una idea tardía. Nosotros leemos los tres desde el principio, decimales de coma incluidos, con las dos columnas de impuestos separadas tal como los recibos las imprimen, y la interfaz lleva 76 idiomas.
- **La rutina semanal de gastos crea el hábito.** Los recibos llegan cada semana, y la hoja es el lugar donde aterrizan: escanear, revisar, descargar. Una herramienta que se instala en el ritmo semanal permanece.
- **Las categorías son donde se lee la historia del dinero.** Una hoja que solo lo suma todo dice lo que se gastó, nunca en qué. La vista Por categoría relee las filas acumuladas según la categoría de cada una, para que las categorías más grandes, y las filas que aún no llevan ninguna categoría, sean visibles en cada cierre, y que las categorías contra las que la importación de Ledger Estimate contabiliza se revisen antes de que las filas salgan.
- **Las tiendas son donde se concentra el dinero.** Una hoja que solo lo suma todo dice lo que se gastó, nunca dónde. La vista Por tienda relee las filas acumuladas según la tienda de cada una, para que las tiendas que llevan más gasto, y las filas que aún no llevan ninguna tienda, sean visibles en cada cierre, listas para la lectura mensual por proveedor y para cotejarlas con el extracto.
- **Los métodos de pago son donde ocurre el cotejo con el extracto.** Una hoja que solo lo suma todo dice lo que se gastó, nunca cómo se pagó. La vista Por método de pago relee las filas acumuladas según el método de pago de cada una, para que el total pagado con cada tarjeta o cuenta, y las filas que aún no llevan ningún método, sean visibles en cada cierre, listas para filtrar y comparar con los extractos bancarios y de tarjeta.
- **Las monedas nunca se suman entre sí.** Un total que mezcla monedas es una cifra que no está en ninguna moneda. La vista Por moneda relee las filas acumuladas según la moneda de cada una, para que lo gastado en cada moneda se mantenga en esa moneda, listo para cotejar con el extracto cargado en ella, y las filas que aún no llevan ninguna moneda sean visibles en cada cierre en lugar de esconderse dentro de un total mezclado.
- **El tiempo se relee, no se totaliza.** Un total único para toda la hoja aplana el tiempo, y un mes lento se esconde dentro de un año ocupado. La vista Por mes relee las filas acumuladas según el mes en el que cae cada fecha, dividida por moneda, para que cada mes se mantenga frente al mes anterior en la misma disposición en cada cierre, y las filas que aún no llevan ninguna fecha queden aparte en lugar de archivarse en un mes al que no pertenecen.
- **Los años se cierran desde el registro, no de memoria.** Un total único para toda la hoja aplana los años unos dentro de otros, y un recibo archivado en el año equivocado cambia dos años a la vez. La vista Por año relee las filas acumuladas según el año en el que cae cada fecha, dividida por moneda, para que cada año se mantenga frente al año anterior en la misma disposición en cada cierre, listo para pasar a los libros como el año al que pertenece, y las filas que aún no llevan ninguna fecha queden aparte en lugar de archivarse en un año al que no pertenecen.
- **Lo que falta se nombra, no se descubre.** Un registro que no puede decir a quién se pagó, cuándo, por qué, cuánto ni cómo se pagó es una pregunta esperando al cierre. El control de completitud relee las filas acumuladas campo por campo, para que las filas a las que aún les falta una tienda, una fecha, sus artículos, un subtotal, un total, una categoría, un método de pago o una moneda sean visibles en cada cierre, mientras la compra aún está lo bastante fresca para completarla.
- **Un duplicado detectado es dinero contado una vez.** El mismo recibo llega por foto, por papel y por correo, y cada vía puede ponerlo de nuevo en la hoja. El control de duplicados lee las filas que ya están en la hoja, así que cuanto más crece el archivo, más tiene el control con qué comparar.
- **Lo no inventado crea la confianza.** Un escáner que adivina una cifra envenena los libros en silencio. Aquí un campo no leído queda vacío y visible, para que la hoja pueda confiarse fila por fila, y la revisión toma segundos porque solo las celdas dudosas necesitan ojos.
- **La hoja viaja.** El CSV entra en el trabajo de contabilidad de Ledger Estimate, y las mismas filas pasan por el formato de copia JSON compartido, para que un recibo capturado en un teléfono termine el mes en los libros sin teclearse dos veces.

## Integración con las demás herramientas

El CSV de esta hoja entra directamente en el trabajo de contabilidad de **Ledger Estimate**, donde se guardan facturas, pagos y extractos. Los totales de gastos de esta hoja alimentan el mismo registro que **Quote Invoice Chase** persigue para cobrar, para que el dinero que sale y el dinero debido queden en una sola historia. Las filas pasan entre herramientas por CSV y por el formato de copia JSON compartido.

## Local ante todo y privado

No hay cuenta ni servidor para el registro. Todo se guarda solo en el almacenamiento local del navegador, en el dispositivo donde se usa la herramienta. Las fotos de recibos se leen en el dispositivo y esta herramienta nunca las guarda ni las envía a ninguna parte. Una excepción honesta: cuando se elige un idioma fuera de los tres escritos a mano, el texto de la interfaz pasa por el mismo flujo de traducción que el sitio de OVIA, que puede llamar a un servicio de traducción web solo para los textos de la interfaz, nunca para los datos de los recibos. Exporte una copia de seguridad con regularidad, e impórtela en otro dispositivo cuando lo necesite.

## Límites honestos

La precisión de la lectura depende de la foto: un recibo nítido, plano y bien iluminado se lee bien, y uno borroso o arrugado puede leerse mal. La lectura de fotos también depende del navegador; cuando el motor de lectura no está disponible o una lectura falla, la aplicación lo dice con claridad y el camino del texto pegado sigue funcionando. La extracción es un borrador para revisar, no un libro final: la hoja está construida para que cada fila extraída sea revisada por el usuario, celda por celda, antes de exportar.

## Uso

Abra la herramienta, añada una foto de recibo o pegue el texto del recibo, extraiga, revise la fila en la hoja, y descargue el CSV cada vez que los libros lo necesiten. Ningún paso de registro se interpone.

## La versión gestionada: Get Paid and Stop Leaking

Creamos Recibo a hoja como la puerta de entrada gratuita de **Get Paid and Stop Leaking**, el sistema de OVIA para el dinero que entra y el dinero que sale. La hoja sigue siendo gratuita en cualquier caso, y el registro sigue siendo suyo. Cuando la pila semanal de recibos supera una hoja revisada a mano, el sistema gestionado toma el mismo ritmo: recibos leídos al llegar, filas revisadas y archivadas, totales de gastos listos para los libros, y el seguimiento del dinero debido funcionando a su lado. El sistema está simplemente ahí cuando el trabajo merece delegarse.

## Licencia

MIT, ver `LICENSE`.
