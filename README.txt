PRODUCTION TRACKER — PROTOTIPO LOCAL v2

Incluye:
- Pantalla inicial con REGISTRO y COMPLETAR EL DÍA.
- Captura de fotografía desde la cámara del dispositivo.
- Registro de múltiples notas independientes cada día.
- Introducción de número, pares indicados, modelo y artículo.
- Selección de los números realmente realizados.
- Edición opcional de pares realizados; el PDF muestra únicamente la cantidad realizada.
- Guardado local mediante IndexedDB, incluyendo fotografías.
- Resumen diario, eliminación de notas, historial de jornadas y generación/impresión de PDF.
- Manifest y service worker para instalación como PWA.

PRIVACIDAD Y ALMACENAMIENTO:
Los datos y fotografías se guardan en el almacenamiento local del navegador de este dispositivo. No se envían a ningún servidor ni se sincronizan. No requiere cuenta. Si se borran los datos del sitio/navegador o se pierde el dispositivo, los registros pueden perderse. Exporta/guarda los PDF de cada jornada como copia independiente.

LIMITACIONES:
Esta versión todavía no incluye reconocimiento automático/OCR de notas manuscritas. La fotografía queda adjunta al registro, pero hay que introducir los números y datos manualmente. Para añadir reconocimiento de escritura sin enviar las fotos a un servidor habría que integrar una solución OCR compatible con el dispositivo; no está implementada en esta versión.

INSTALACIÓN:
Para instalar como PWA, los archivos deben servirse desde una dirección HTTPS. Abre esa dirección en Safari en el iPhone, pulsa Compartir > Añadir a pantalla de inicio. El ZIP por sí solo no instala la app ni proporciona alojamiento.
