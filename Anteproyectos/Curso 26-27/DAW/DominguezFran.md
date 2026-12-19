# ANTEPROYECTO

## Inglés For You

**Realizado por:** Francisco Javier Domínguez Martos
**Ciclo Formativo de Grado Superior:** Desarrollo de Aplicaciones Web
**Tutor:** Manuel Navas

---

# 1. Introducción

Hoy en día es imprescindible aprender inglés, porque estamos en un mundo globalizado. Hay muchas opciones para aprender inglés, como clases particulares por Internet o presenciales, academias de idiomas, cursos online, aplicaciones, etc. Sin embargo, estos métodos a veces dejan mucho que desear, especialmente al tratar con casos concretos. Me refiero a hispanohablantes, pero también a hablantes de otros idiomas, ya que los cursos son creados para dar respuesta a todo el mundo sin diferenciar las circunstancias lingüísticas de las personas.

La solución planteada es una aplicación web que usa una Django Rest API que muestra palabras en inglés con su traducción en formato de lista. Si pinchas en las palabras, accedes a un listado de traducciones, acepciones y frases.

Nuestra aplicación es diferente al resto, porque discrimina mejor los niveles de certificación que otras aplicaciones mediante el sistema de vocabulario.

Habrá cuatro perfiles: trabajador, invitado, usuario registrado y administrador. El invitado y el usuario registrado hacen lo mismo, pero el usuario puede consultar las palabras que ha visto y repasarlas de forma personalizada, algo que el invitado no puede. El trabajador puede crear nuevas palabras y el administrador accede al panel de administración de Django.

# 2. Objetivos

## 2.1. Objetivo general

Crear una aplicación que permita aprender inglés más eficientemente mediante la memorización de palabras divididas por niveles, así como frases cuyas palabras están relacionadas con otras de su mismo nivel.

## 2.2. Objetivos específicos

- Listar las palabras en función de cada nivel.
- Guardar las palabras que el usuario ya ha visto.
- Guardar los aciertos y errores que ha cometido el usuario con las palabras.
- Crear juegos que permitan la gamificación del aprendizaje.
- Crear exámenes con puntuación; esta puntuación se guarda para cada usuario con el fin de comparar su progreso actual con el anterior.
- Comparar usuarios respecto a errores, puntuaciones, etc.
- Crear ejercicios parecidos a los de exámenes oficiales.

## 2.3. Requisitos no funcionales

- **Seguridad:** cifrado de contraseña, CORS.
- **Usabilidad y accesibilidad:** diseño adaptable a móvil, tableta y navegador web.
- **Rendimiento:** tiempos de respuesta inferiores a doscientos milisegundos.
- **Mantenibilidad:** código organizado según la organización de Django Model-View-Template.

# 3. Marco teórico-metodológico

## 3.1. Disciplinas involucradas

- **Desarrollo entorno cliente:** los usuarios tienen que interactuar con la web pulsando botones, que se ejecutan en el navegador.
- **Desarrollo entorno servidor:** los usuarios se conectan a la base de datos para iniciar sesión y guardar datos.
- **Bases de datos:** sirve para guardar datos de los usuarios y de las palabras.
- **Diseño de interfaces:** la interfaz debe ser atrayente.
- **Seguridad:** si no es segura, no puede ser usada.
- **Despliegue:** en algún lado hay que subir la aplicación para poder ser usada.

## 3.2. Arquitectura

- **Arquitectura:** API Rest de Django con frontend independiente de Astro, con React para complementar la interfaz.
- **Entidades principales:** usuario, palabra, oraciones, acepciones y niveles.
- **Integraciones externas:** ninguna.

## 3.3. Metodología

- **Análisis:** determinación de los requisitos, actores y casos de uso.
- **Diseño:** selección del modelo de datos, arquitectura y prototipos de interfaz.
- **Desarrollo iterativo:** incrementos funcionales en orden de prioridad, empezando por la autenticación y los módulos imprescindibles.
- **Pruebas:** unitarias, de integración y de usabilidad para cada rol.
- **Despliegue:** en un servidor de Amazon Web Service.

El control de versiones se realiza usando el software Git mediante la plataforma GitHub.

# 4. Recursos

## 4.1. Planificación

*(Diagrama de Gantt, de octubre de 2026 a mayo de 2027, con estas fases: Análisis [lluvia de ideas, búsqueda de información, redacción y entrega del anteproyecto]; Retroalimentación [informe del profesor sobre la viabilidad, corrección de errores, aprobación del proyecto]; Diseño [descomposición del trabajo en partes, documento de arquitectura del software]; Codificación [backend y base de datos, frontend, entrega intermedia, corrección de errores]; Pruebas [creación y ejecución de las pruebas, documentación técnica]; Documentación; Entrega final.)*

## 4.2. Tecnologías

- **Frontend:** HTML como lenguaje de marcado, CSS para los estilos y TypeScript para dar interactividad a la página. El framework escogido es Astro, un framework de JavaScript, aunque más bien es de TypeScript, pero así es como se define. Además, se usa React para crear elementos interactivos.
- **Backend:** Python y el framework Django Rest API.
- **Base de datos:** PostgreSQL, que es la mejor opción para gran cantidad de datos.
- **Librerías:** virtualenvwrapper, JWT para Django Rest API.

## 4.3. Entorno de desarrollo

El equipo usado será un ordenador portátil con conexión a Internet. El sistema operativo es Windows 11, aunque se usará una máquina virtual de VirtualBox con Linux Mint. El entorno de desarrollo es Visual Studio Code y para ver la base de datos se usa PHPMyAdmin.

## 4.4. Datos de prueba

Los datos de prueba serán reales, salvo los usuarios, que serán inventados.

# 5. Presupuesto

## 5.1. Presupuesto académico

- **Coste durante el curso:** todos los recursos son gratuitos, por lo tanto no hay que pagar licencias a ninguna entidad.
- **Coste en producción real:** podría ser unos 100 euros el primer año si usamos un Virtual Private Server de Amazon. Si se usa Lambda de Amazon, el coste es variable debido fundamentalmente al uso de recursos, aunque posiblemente sea gratis si no hay muchos usuarios a la vez.

## 5.2. Alcance esperado

- **Producto mínimo viable:** aplicación que permite registrar usuarios, guardar información de los errores y aciertos del usuario y de las palabras que aprende, agregar juegos y ejercicios parecidos a los del examen oficial.
- **Mejoras previstas:** introducir más juegos.
- **Escalabilidad futura:** añadir una sección de noticias.

# 6. Bibliografía

- [MDN](https://developer.mozilla.org) → Documentación HTML, CSS y JavaScript.
- [Astro Docs](https://docs.astro.build) → Documentación oficial del framework Astro.
- [Django REST framework](https://www.django-rest-framework.org) → Documentación sobre Django API Rest.
- [Using React with Astro: A Quick Tutorial - DEV Community](https://dev.to) → ¿Por qué usar React con Astro?
