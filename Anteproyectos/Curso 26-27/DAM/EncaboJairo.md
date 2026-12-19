![Logotipo de Hive][logo-hive]

# Hive — Red de inteligencia colectiva para web y Android

- **Producto** Hive
- **Alumno** Jairo Encabo Yllesca
- **Ciclo** Desarrollo de Aplicaciones Multiplataforma
- **Tutor/a** Ana Isabel Cívico Mendoza

## 1. Introducción

Cuando una clase propone dar sombra al patio, en un mismo chat pueden mezclarse bocetos, posibles ubicaciones y advertencias sobre el viento. Semanas después cuesta recordar quién sugirió cambiar un anclaje y qué objeción resolvía. Ese problema también aparece cuando un equipo profesional pide opiniones sobre una idea.

Hive será una red social para debatir ideas en la web y en Android. [HeroX](https://www.herox.com/how-it-works) sirve de referencia para organizar retos con premios y [GitHub Discussions](https://docs.github.com/en/discussions/collaborating-with-your-community-using-discussions/about-discussions) para estructurar debates. En Hive, las respuestas quedarán enlazadas en un hilo público. El chat permitirá coordinarse en privado, por ejemplo, para intercambiar una foto del patio.

Cualquier visitante podrá leer el debate. Los usuarios registrados podrán responder y unirse libremente a las comunidades. Cada publicación tendrá un equipo de edición cerrado. Su creador decidirá a quién invitar.

## 2. Objetivos

### Objetivo general

Desarrollar una aplicación web y móvil para debatir ideas y problemas, coordinar el trabajo en equipo y reconstruir cómo ha evolucionado cada propuesta y quién ha contribuido a ella.

### Objetivos específicos

1. Gestionar cuentas y perfiles con registro, inicio de sesión y recuperación de acceso.
2. Publicar ideas, problemas y retos en la web, buscarlos y editarlos en Android según el rol.
3. Mostrar en una lista y en un grafo quién escribió cada aporte y a qué comentario responde.
4. Separar los votos de la aceptación del creador y calcular la reputación por aportes aceptados.
5. Crear comunidades abiertas y gestionar el acceso por invitación al equipo de edición.
6. Intercambiar texto, fotos y vídeos en chats privados y de comunidad desde ambos clientes.
7. Notificar mensajes, respuestas y aceptaciones con un enlace al contenido de origen.
8. Gestionar denuncias de abusos, justificar las decisiones y admitir reclamaciones.
9. Convocar retos con plazo, criterios de evaluación y una insignia para la propuesta ganadora.
10. Integrar el acceso con Google y validarlo con credenciales de prueba (MEJORA).

### Requisitos no funcionales

- La API comprobará los permisos para editar, moderar y abrir cada adjunto. Se usarán consultas parametrizadas y verificadores de contraseña con una sal individual.
- Se probará el recorrido de publicación con texto ampliado y lector de pantalla en ambos clientes, y con teclado en la web. La lista ofrecerá las mismas ramas que el grafo.
- En una red local con 100 publicaciones de texto, la primera página deberá cargarse en un máximo de dos segundos en al menos nueve de cada diez intentos.
- Con el chat abierto en dos dispositivos de la misma red, al menos nueve de cada diez mensajes de texto deberán llegar en seis segundos o menos.

## 3. Marco teórico-metodológico

### Disciplinas involucradas

- El diseño de interfaces adaptará la navegación por ramas al móvil y al navegador.
- El modelado de datos y grafos vinculará cada respuesta con su autor y su antecedente.
- La programación de servicios permitirá comprobar los permisos en cada petición.

### Hilos de debate y chats

En el **debate asíncrono**, el usuario podrá responder días después a una publicación o a un comentario. La lista y el grafo conservarán la rama elegida y la autoría de cada intervención.

El **chat síncrono** servirá para coordinarse mientras los participantes estén conectados. Mientras el chat esté abierto, ambos clientes consultarán los mensajes nuevos cada cinco segundos. Al volver recuperarán el historial. Para compartir un acuerdo con el resto habrá que publicarlo en el hilo.

El chat privado se abrirá desde el perfil de la otra persona y el de grupo desde la comunidad. En ambos se podrá enviar texto y adjuntar una foto o un vídeo por mensaje. El destinatario podrá ver la imagen o reproducir el vídeo dentro del chat.

### Participación, edición y moderación

| Rol | Permisos y límites |
| --- | --- |
| **Usuario registrado** | Publica, comenta, vota y denuncia. Solo los dos interlocutores de un chat privado pueden consultar su historial. |
| **Miembro de la comunidad** | Se une libremente, sin adquirir permisos de edición. Al salir pierde el acceso al chat del grupo y a sus archivos. |
| **Creador** | Invita a colaboradores, revoca permisos y acepta aportes. |
| **Colaborador** | Al aceptar la invitación puede editar el texto de la publicación. Los comentarios ajenos quedan fuera de ese permiso. |
| **Moderador** | Revisa denuncias de acoso, insultos o publicidad no solicitada. Puede ocultar el contenido o desestimar la denuncia. |
| **Administrador** | Nombra y releva a los moderadores. Resuelve reclamaciones, restaura contenido y puede suspender cuentas por reincidencia. |

Una crítica razonada seguirá visible. Si se denuncia un mensaje, el panel de moderación solo mostrará ese mensaje y su adjunto. Hive registrará la fecha, el responsable, la norma y el motivo de la decisión. El autor recibirá la justificación y podrá reclamar ante el administrador.

### Arquitectura y modelo de datos

Ambos clientes enviarán peticiones HTTP con datos JSON a la API de Python. La API validará la sesión y los permisos. En prácticas, la API usará el puerto 8787 y MySQL el 3306. Las credenciales de la base quedarán en el servidor.

Cada aporte se vinculará en MySQL a su publicación y, si procede, al comentario al que responde. Se guardarán aparte los votos, las aceptaciones y los permisos. Cada mensaje identificará su chat, remitente, fecha y adjunto. Se registrarán las denuncias, los retos y sus resoluciones.

SQLite permitirá demostrar los permisos en un dispositivo sin conexión.

### Metodología de trabajo

- Se diseñarán las pantallas y los casos de prueba para cada rol.
- Cada función se probará en la web y Android antes de integrar su rama de Git.
- En las pruebas de usabilidad se anotará si el visitante encuentra un hilo, el miembro responde y el creador acepta un aporte sin ayuda. Se registrará dónde surgen dificultades.

## 4. Recursos

### Planificación temporal

Se dedicarán ocho horas semanales durante 20 semanas, con un total de 160 horas.

| Semanas | Fase | Resultado verificable |
| --- | --- | --- |
| 1–2 | Análisis | Casos de uso, normas de moderación y bases del reto. |
| 3–4 | Diseño | Pantallas, modelo de datos y permisos por rol. |
| 5–8 | Cuentas y debates | Publicación web, respuesta en Android y grafo por ramas. |
| 9–11 | Equipos y chats | Invitaciones, chat privado y de grupo con fotos y vídeos. |
| 12–14 | Moderación y avisos | Denuncia, decisión motivada, aviso y revisión. |
| 15–16 | Retos | Cierre de propuestas, valoración y entrega de la insignia. |
| 17–18 | Pruebas y corrección | Permisos, usabilidad y tiempos de carga comprobados. |
| 19–20 | Despliegue y guía | Web, APK, API y guía para conectar ambos clientes. |

### Tecnologías por capas

- HTML, CSS y JavaScript permitirán explorar el grafo en la web, elegir archivos, mostrar imágenes y reproducir vídeos con controles.
- Android usará Kotlin y Jetpack Compose para la interfaz, Retrofit para llamar a la API, el selector del sistema para adjuntar archivos y VideoView para reproducir vídeos.
- La API de Python comprobará el formato real del archivo y el límite de 6 MiB por adjunto. Admitirá imágenes JPEG, PNG y WebP y vídeos MP4 y WebM. Si se rechaza el archivo, se podrá elegir otro sin perder el texto.
- MySQL Connector/Python conectará la API con MySQL Community Server. La base guardará el tipo, el tamaño y el identificador de cada adjunto junto al mensaje. La API comprobará el acceso antes de entregar el archivo desde una carpeta privada.
- Se compararán FastAPI y Flask con una prueba de subida y descarga. Para el acceso opcional con Google se utilizarán Google Identity y OpenID Connect.

### Entorno de desarrollo

El PC con Windows alojará la web, la API y MySQL. Se probará el APK en el emulador de Android Studio y se consultará la base desde MySQL Workbench. Las pruebas unitarias se ejecutarán con JUnit en Android y con unittest en la API.

### Datos de prueba y criterios de aceptación

Alba publicará el problema del patio desde la web. Bruno propondrá una cubierta desde Android y Celia le responderá sobre el viento. La lista y el grafo mostrarán la misma rama. El voto de Celia y la aceptación de Alba se guardarán por separado.

Bruno solo podrá editar tras aceptar la invitación de Alba. Si Alba revoca el permiso, Bruno aún podrá comentar. Al salir de la comunidad, perderá el acceso a los archivos del grupo.

En privado, Alba enviará una foto a Bruno y él responderá con un vídeo. Ambos podrán abrirlos al reconectarse. Celia no podrá descargarlos aunque conozca sus identificadores. Se rechazarán un vídeo de 7 MiB y una imagen con la extensión falseada.

El moderador mantendrá visible la crítica sobre el viento y ocultará un insulto denunciado. Se verificará la notificación, la revisión por el administrador y el registro de ambas decisiones.

El reto rechazará una entrega fuera de plazo. Si dos propuestas empatan a 12 puntos, la única insignia será para la que obtenga más puntos en viabilidad (5 frente a 4).

## 5. Presupuesto

### Presupuesto académico

Durante el curso se prevé un desembolso adicional de **0 €**. Se utilizarán el PC y la conexión disponibles, el emulador y las herramientas gratuitas durante las 160 horas previstas.

Para un piloto público de poco tráfico se estiman entre **106 y 248 €** al año. El alojamiento de la web, la API y la base costaría de 6 a 14 € al mes, las copias externas de 2 a 5 € al mes y el dominio de 10 a 20 € al año. Por ejemplo, 100 adjuntos de 6 MiB ocuparían 600 MiB y una copia completa añadiría otros 600 MiB. Se consultarán las [tarifas de VPS de OVHcloud](https://www.ovhcloud.com/es-es/vps/).

### Organización y premios de los retos

Cualquier usuario registrado podrá convocar un reto y será responsable de evaluar las soluciones y publicar el fallo. Al abrir la convocatoria quedarán fijados el problema, los requisitos de entrega, la fecha y hora de cierre, los criterios de evaluación y el premio.

En «Sombra para el patio», Alba pedirá describir la cubierta, los materiales y el coste estimado. Cada usuario registrado podrá presentar una solución en el hilo antes del cierre. Se excluirá del concurso a la organizadora y a su equipo de edición.

Tras el cierre, Alba valorará la utilidad, la viabilidad y la claridad de cada propuesta válida. Asignará de 0 a 5 puntos por criterio. Ganará la mayor suma sobre 15. En caso de empate prevalecerá la viabilidad y, si persiste, la entrega más temprana. Los votos de la comunidad serán orientativos.

Alba publicará las puntuaciones y justificará su elección. Hive concederá una **insignia digital** sin valor económico que aparecerá en el perfil del ganador con el nombre del reto y un enlace a la solución. Si ninguna propuesta cumple las bases, el reto quedará desierto.

### Alcance esperado

- Como **producto mínimo viable** se entregarán la web, el APK, la API y la base de prácticas. Se podrán gestionar cuentas, debatir por ramas, votar, aceptar aportes, editar en equipo, usar chats con fotos y vídeos, recibir avisos, moderar denuncias y resolver retos con insignias.
- Como **mejora** se probará el acceso con Google si hay tiempo y credenciales disponibles.
- En una **fase futura** se estudiarán un cliente iOS y el reparto de ingresos publicitarios entre Hive, creadores y colaboradores. Los premios económicos dependerán de un patrocinador que publique de antemano el importe y las condiciones de entrega.

## 6. Bibliografía

- [Kotlin](https://kotlinlang.org/docs/home.html) → Lenguaje del cliente Android.
- [Android Studio](https://developer.android.com/studio/intro) y [Jetpack Compose](https://developer.android.com/compose) → Emulador, pantallas y navegación.
- [Python](https://docs.python.org/3/), [FastAPI](https://fastapi.tiangolo.com/), [Flask](https://flask.palletsprojects.com/en/stable/) y [unittest](https://docs.python.org/3/library/unittest.html) → Lenguaje, frameworks candidatos y pruebas de la API.
- [MySQL](https://dev.mysql.com/doc/refman/8.4/en/), [Workbench](https://dev.mysql.com/doc/workbench/en/) y [Connector/Python](https://dev.mysql.com/doc/connector-python/en/) → Persistencia, administración y conexión.
- [SQLite](https://www.sqlite.org/docs.html) → Almacenamiento de la muestra local.
- [Git](https://git-scm.com/book/es/v2) → Control de versiones y trabajo por ramas.
- [JUnit 4](https://junit.org/junit4/) → Pruebas unitarias reproducibles.
- [Google Identity](https://developers.google.com/identity/openid-connect/openid-connect) → Autenticación mediante OpenID Connect.
- [HeroX](https://www.herox.com/how-it-works) → Referente de participación en retos con premios.
- [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web) → HTML, CSS, JavaScript y reproducción de vídeo en el navegador.

[logo-hive]: data:image/png;base64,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
