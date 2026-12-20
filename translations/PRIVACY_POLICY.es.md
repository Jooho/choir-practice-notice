# Política de privacidad

Versión 11 — en vigor desde el 15 de diciembre de 2026

> Este documento lo redactó el desarrollador tomando como referencia políticas con licencia abierta. No ha sido revisado por un abogado.

> Este documento es una traducción del texto original en inglés, que se ofrece para ayudarte. Si esta traducción difiere del texto en inglés, se aplica el texto en inglés.

## 1. Versión breve

ChoirNote no tiene cuentas y no recopila ningún perfil personal. Tus partituras se quedan en tu dispositivo. Una foto, o una página de un PDF, sale de tu dispositivo solo para que el servidor de reconocimiento la lea o la revise, y este la borra en cuanto ha respondido. Para comprobar si hay dos canciones mezcladas en una foto, la foto se envía al servidor justo después de añadirla. Las fotos no se guardan. El servidor de reconocimiento lo gestiona el desarrollador. La app muestra publicidad proporcionada por Google, y para ello Google recopila cierta información de tu dispositivo (sección 7). Si la app tiene un error, se envía al desarrollador, a través de Google, un breve informe de error, sin tus partituras ni tus fotos (sección 5). El desarrollador no utiliza herramientas de análisis propias y no vende tus datos.

## 2. Quién es el responsable

ChoirNote lo crea y lo gestiona una sola persona, un desarrollador particular, no una empresa. El desarrollador es el responsable de los datos que se describen aquí.

Contacto: jay.lee.public@gmail.com

## 3. Qué se guarda en tu dispositivo

- Las canciones creadas a partir de tus fotos y tus correcciones.
- Las fotos originales, para que puedas compararlas mientras corriges.
- Las canciones de la Biblioteca que copiaste a tus propias partituras y los cambios que les hiciste.
- Un número que la app creó al azar y con el que el servidor cuenta tus fotos (véase la sección 5).
- Tus ajustes (idioma, colores, sonido, colecciones, vibración al tocar, bloqueo de la rotación de la pantalla).
- Lo que eliges para cada canción, como el tempo.
- Los archivos de sonido y de video que decidas guardar, en la carpeta Descargas (Download) de tu dispositivo.
- El hecho de que aceptaste las condiciones, la fecha y la versión.

Estos datos se quedan en el almacenamiento privado de la app, salvo los archivos que guardes en la carpeta Descargas. El desarrollador no puede ver nada de esto. La app no los copia ni al desarrollador ni a un servicio en la nube.

Los archivos de copia de seguridad solo se crean cuando tú lo pides y solo van adonde tú los envíes. Un archivo de copia de seguridad contiene tus canciones y tus fotos.

## 4. Qué se envía al servidor de reconocimiento y por qué

Cuando añades una partitura, cada foto, o cada página de un PDF convertida en imagen, se envía por una conexión cifrada al servidor de reconocimiento. El fin es convertirla en notas y letra para ti, y comprobar si una foto contiene una segunda canción (ver abajo). Las imágenes grandes se reducen de tamaño antes. Una imagen que ya es pequeña se envía tal cual, así que los datos que tu teléfono o tu cámara guardaron dentro del archivo, como la fecha, el modelo del dispositivo o, si tu cámara lo registra, el lugar, van con ella; el servidor no los lee ni los guarda.

Para comprobar si hay dos canciones mezcladas en una foto, cada foto se envía al servidor justo después de añadirla (unos segundos después), antes de que pidas que se lea, e incluso si luego no lo pides. El servidor solo busca dónde están en la página los encabezados de las canciones, como el número del himno y el título, responde y borra la foto en ese momento. Las fotos no se guardan.

En el caso de un PDF, también se envía el texto impreso en sus páginas, como el título, la letra y los nombres del compositor y del autor, porque ayuda al servidor a leer la letra correctamente.

Aparte de eso y del código de acceso propio de la app, no se envía nada: ni nombre, ni cuenta, ni datos de contacto. El servidor:

- guarda la foto solo mientras la está leyendo o revisando y después la borra,
- devuelve a la app las notas y la letra reconocidas,
- no guarda ninguna copia de la foto ni del resultado,
- no usa tus fotos para entrenar sistemas de inteligencia artificial.

Las fotos las lee solo un programa; nadie las mira.

Una foto de una partitura normalmente no contiene información personal. Por favor, no envíes fotos en las que aparezcan personas, ni páginas con notas privadas escritas a mano que no quieras que salgan de tu dispositivo.

La Biblioteca viene incluida dentro de la app. Abrir, reproducir, copiar o editar canciones de la Biblioteca no envía nada al servidor.

Al abrirse, la app también lee un breve aviso público en GitHub, un servicio de alojamiento de archivos. El aviso indica las canciones de la Biblioteca que se han retirado y la versión más antigua de la app que todavía se puede usar. Para leerlo no se envía nada sobre ti ni sobre tus canciones; como en cualquier descarga, GitHub ve la dirección IP de la solicitud.

## 5. Datos técnicos de las solicitudes

Como en cualquier servicio de internet, el servidor y la red que está delante de él ven los datos técnicos de cada solicitud, como la hora y la dirección IP. El servidor no los anota. Solo recuerda, durante una hora aproximadamente y en su memoria de trabajo, cuántas fotos llegaron desde una dirección, para que nadie pueda sobrecargarlo. Las notas que escribe para encontrar fallos no contienen ninguna dirección ni ninguna parte de tu foto. Con cada foto, la app también envía un número que creó al azar en tu dispositivo. El número no dice nada sobre ti ni sobre tu dispositivo. El servidor lo usa solo para contar por separado las fotos de cada dispositivo, de modo que las personas que comparten una misma conexión a internet no agoten la parte de las demás, y también olvida ese número al cabo de una hora aproximadamente.

La conexión llega al servidor a través de Cloudflare, una empresa de redes que protege el servidor de ataques y sobrecargas. La conexión cifrada desde tu dispositivo termina en Cloudflare, que pasa cada solicitud, foto incluida, al servidor. Por lo tanto, los sistemas de Cloudflare manejan la foto mientras va de camino y ven los datos técnicos de la solicitud. Cloudflare lo hace según su propia política de privacidad: https://www.cloudflare.com/privacypolicy/

Esto se usa solo para mantener el servicio en funcionamiento y para impedir abusos. No se usa para identificarte, no se combina con otros datos y no se vende. Las empresas de internet que transportan la conexión pueden guardar sus propios registros según sus propias normas.

### Informes de errores

Si algo falla en la app, esta envía un breve informe de error al desarrollador a través de Firebase Crashlytics, un servicio de Google, para que se pueda encontrar y corregir el fallo. Un informe indica qué falló y en qué parte del propio código de la app, la versión de la app y la pantalla que estaba abierta. También indica algunos datos del dispositivo: su modelo, la versión del sistema, el idioma, la memoria y el almacenamiento libres, y hacia qué lado estaba girado. Crashlytics da a cada instalación de la app un número al azar, para que los informes del mismo teléfono se puedan contar juntos; no es tu nombre ni tu ID de publicidad.

Un informe nunca contiene tus partituras, fotos, títulos de canciones, letras, nombres de archivo ni las respuestas del servidor. El texto citado en un mensaje de error se quita antes de enviarlo.

Los informes se envían solo después de que hayas aceptado estas condiciones. Puedes desactivarlos en cualquier momento en los ajustes de la app, en Informes de errores; los informes que aún no se hayan enviado se borran entonces. Google conserva los informes durante 90 días y los trata según su propia política de privacidad: https://policies.google.com/privacy  Cómo trata Firebase los datos: https://firebase.google.com/support/privacy

## 6. Correos electrónicos que envías

Si escribes al desarrollador, por ejemplo con una pregunta o un aviso sobre derechos de autor, el desarrollador recibe tu dirección de correo electrónico y todo lo que escribas. Esto se usa solo para responderte y para atender tu solicitud. Los avisos sobre derechos de autor se guardan mientras puedan ser necesarios para demostrar qué se avisó y qué se hizo. Los demás mensajes se borran cuando ya no son necesarios. Puedes pedir que se borren tus mensajes.

El contenido de un aviso sobre derechos de autor puede transmitirse a la fuente del material, como explica la Política de derechos de autor. Tus datos de contacto solo se transmiten si estás de acuerdo.

## 7. Publicidad

La app muestra anuncios proporcionados por Google AdMob, un servicio de Google. Puede aparecer un anuncio a pantalla completa al abrir la app y de vez en cuando al volver a tu lista de partituras, no mientras la app lee una partitura ni en la pantalla donde lees y reproduces una partitura. Cuando quieras más páginas gratis, puedes elegir ver un anuncio hasta el final; a cambio, la app lee más páginas para ti gratis y algunos anuncios no aparecen durante unas horas. La app cuenta, solo en tu dispositivo, cuántas páginas ha leído hoy para ti, cuántas leerá gratis y cuándo se mostró un anuncio por última vez; estos recuentos no se envían a ningún sitio. Tus partituras, tus fotos y los títulos de tus canciones nunca se entregan a Google.

Para mostrar y contar los anuncios, y para prevenir el fraude, el programa de Google dentro de la app puede recopilar:

- el ID de publicidad de tu dispositivo,
- tu dirección IP, a partir de la cual se puede deducir una ubicación aproximada (país o ciudad),
- información sobre tu dispositivo, como el modelo, la versión del sistema, el idioma y el tamaño de la pantalla,
- qué anuncios se mostraron y si los tocaste,
- información técnica sobre el funcionamiento del programa de publicidad, incluidos los cierres inesperados.

Google recibe esta información directamente; el desarrollador no la ve y solo recibe totales, como cuántos anuncios se mostraron y cuánto generaron. Google la usa según su propia política de privacidad: https://policies.google.com/privacy  Cómo usa Google la información de las apps que muestran sus anuncios: https://policies.google.com/technologies/partner-sites

Tus opciones:

- Cuando la ley lo exige, la app te pide tu elección antes de mostrar anuncios, y puedes cambiarla más tarde en los ajustes de la app.
- En los ajustes de tu dispositivo (Google y luego Anuncios) puedes restablecer o eliminar tu ID de publicidad. Sin él, los anuncios no se basan en tus intereses.
- Según tu elección y tu región, los anuncios pueden basarse en tus intereses o solo en aspectos generales, como la app que estás usando y tu ubicación aproximada.

Algunas leyes llaman «vender» o «compartir» a pasar datos a un servicio de publicidad. El desarrollador no recibe dinero por tus datos como tales, solo por los anuncios mostrados. Si la ley que te corresponde te da derecho a negarte a que se compartan así, usa las opciones de arriba o escribe al desarrollador.

## 8. Quién más interviene

- **Alojamiento y red.** El servidor de reconocimiento funciona en el propio ordenador del desarrollador, no en una empresa de alojamiento. Las empresas de internet que lo conectan, entre ellas Cloudflare, transportan las solicitudes y ven los datos técnicos descritos en la sección 5.
- **Correo electrónico.** La dirección de contacto es una dirección de Gmail, así que los mensajes que envías los gestiona Google como proveedor de correo electrónico.
- **Tienda de aplicaciones.** La tienda desde la que instalaste la app guarda sus propios registros sobre instalaciones y actualizaciones según su propia política de privacidad. El desarrollador puede ver totales de la tienda, como el número de instalaciones y los informes de errores, pero no quién eres.
- **Autoridades.** Solo se entrega información a las autoridades cuando la ley lo exige. El desarrollador tiene muy poca información que se pueda entregar.

- **Publicidad.** Google, como se describe en la sección 7.
- **Informes de errores.** Google, a través de Firebase Crashlytics, como se describe en la sección 5.
- **El aviso.** GitHub, que aloja el breve aviso público descrito en la sección 4.

Aparte de esto, el desarrollador no vende, ni alquila, ni comparte datos con nadie.

## 9. Dónde está el servidor

El servidor de reconocimiento puede estar en un país distinto del tuyo. Puedes preguntar al desarrollador dónde está actualmente.

ChoirNote se usa en todo el mundo. Cuando añades una partitura, tu foto viaja al servidor para ser revisada y leída, y allí se borra justo después cada vez. El país donde está el servidor puede tener normas de protección de datos distintas de las tuyas. Como la foto no se guarda y no se crea ningún perfil personal, el desarrollador considera que el riesgo es pequeño. Si no quieres que una foto salga de tu país, no añadas partituras mediante fotos; la Biblioteca y las canciones que ya están en tu dispositivo funcionan sin el servidor.

## 10. Qué no se recopila

La app no te pide tu nombre, tu dirección de correo electrónico, tus contactos ni tu ubicación. El desarrollador no utiliza herramientas de análisis propias. El único programa externo que recopila información es el programa de publicidad descrito en la sección 7 y los informes de errores descritos en la sección 5.

## 11. Permisos y funciones del dispositivo

- **Cámara y fotos:** la app usa la cámara o el selector de imágenes propios de tu dispositivo. Solo recibe las imágenes de una partitura que tú eliges.
- **Red:** para conectarse con el servidor de reconocimiento, leer el aviso y cargar anuncios.
- **ID de publicidad:** lo usa el programa de publicidad, como explica la sección 7.
- **Vibración:** para la breve vibración al tocar. Puedes desactivarla en los ajustes. No se recopila ningún dato.
- **Seguir funcionando en segundo plano:** para que la lectura de tus fotos no se interrumpa cuando sales de la pantalla. No se recopila ningún dato.
- **Bloqueo de la rotación de la pantalla:** evita que la pantalla gire mientras ensayas. No se recopila ningún dato.

## 12. Archivos que compartes

Los archivos de canciones, los archivos de sonido, los videos y los archivos de copia de seguridad solo salen de la app cuando los exportas o los compartes, mediante la función de compartir de tu dispositivo, al destino que elijas. Lo que les ocurra allí depende de ese servicio y de la persona que los reciba. Un archivo de canción que compartes contiene solo las notas y la letra; tus fotos no se incluyen en él. Un archivo de copia de seguridad contiene tus canciones y tus fotos.

## 13. Cuánto tiempo se guardan los datos

- **En tu dispositivo:** hasta que borres la canción, borres los datos de la app o desinstales la app. Los archivos de la carpeta Descargas y los archivos de copia de seguridad se quedan hasta que tú mismo los borres.
- **Fotos en el servidor:** solo durante el momento en que se están leyendo o revisando.
- **Datos técnicos de una solicitud:** una hora aproximadamente, solo en la memoria de trabajo; consulta la sección 5.
- **Correo electrónico:** consulta la sección 6.
- **Informes de errores:** los conserva Google durante 90 días; consulta la sección 5.
- **Información de publicidad:** la conserva Google según sus propias normas; consulta la sección 7.

## 14. Seguridad

- Las fotos viajan por una conexión cifrada hasta Cloudflare, que las pasa al servidor (sección 5).
- El servidor no guarda fotos ni resultados, así que no hay ningún almacén de partituras de los usuarios que pueda filtrarse.
- Los datos de tu dispositivo están en el almacenamiento privado de la app, protegidos por tu dispositivo. Usa un bloqueo de pantalla para protegerlos.
- La app no cifra los archivos de copia de seguridad ni los archivos exportados. Guárdalos en un lugar seguro.

Ningún sistema es perfectamente seguro. Si el desarrollador se entera de un problema que afecte a los datos de los usuarios, lo solucionará e informará a los usuarios de forma adecuada, por ejemplo en la app o en la página del código fuente.

## 15. Tus opciones y tus derechos

La mayoría de tus datos están en tus manos:

- **Ver y cambiar:** tus canciones, tus fotos y tus ajustes están en la app, donde puedes verlos y editarlos.
- **Llevártelos:** haz un archivo de copia de seguridad o comparte un archivo de canción.
- **Borrar:** borra una canción en la app, o desinstala la app para eliminar todo lo que está guardado en ella.

Sobre lo poco que pueda tener el desarrollador (los correos electrónicos que enviaste y los informes de errores), puedes pedir al desarrollador lo siguiente. Para la información que conserva Google con fines publicitarios, usa las opciones de la sección 7 o las herramientas propias de Google.

- saber qué información tiene sobre ti,
- una copia de ella,
- que la corrija,
- que la borre,
- que deje de usarla o limite su uso.

Escribe a jay.lee.public@gmail.com. El desarrollador responde lo antes posible, normalmente en unos pocos días y, en todo caso, en el plazo de un mes. El servidor no guarda ningún registro de las solicitudes, así que normalmente no hay nada sobre tu uso de la app que el desarrollador pueda consultar.

Ejercer estos derechos no cuesta nada, y no recibirás un trato diferente por ejercerlos. Según dónde vivas, también puedes tener derecho a presentar una reclamación ante la autoridad local de protección de datos.

## 16. Niños

La app está hecha para adultos y no está dirigida a niños. La publicidad se limita a contenidos adecuados para todos los públicos. El desarrollador no pide datos personales a nadie. Los niños deben usar la app con el consentimiento de uno de sus padres o de su tutor, como indican los Términos de uso. Si crees que un niño ha enviado información personal al desarrollador por correo electrónico, escribe al desarrollador y se borrará.

## 17. Cambios

Esta política puede actualizarse. El número de versión y la fecha que aparecen al principio indican qué versión se aplica. Si se añaden herramientas de análisis, cuentas, copias de seguridad en línea, un servidor que guarde datos u otro servicio de publicidad, esta política se actualizará antes de que se publiquen esas versiones, y la app volverá a pedir tu aceptación cuando el cambio sea importante.

## 18. Contacto

Preguntas, solicitudes y reclamaciones sobre privacidad: jay.lee.public@gmail.com

Adaptado en parte de las políticas de código abierto de Basecamp (https://github.com/basecamp/policies) / CC BY 4.0
