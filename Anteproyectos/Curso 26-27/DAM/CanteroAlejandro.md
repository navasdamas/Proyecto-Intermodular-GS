# Anteproyecto: SoundCircle ♪

**Plataforma multiplataforma de descubrimiento musical colaborativo y retos temáticos**

- **Alumno:** Alejandro Cantero Ortiz
- **Ciclo formativo:** Desarrollo de Aplicaciones Multiplataforma (2.º DAM)

## 1. Introducción

Los algoritmos de recomendación de las plataformas de streaming tienden a encerrar al oyente en los mismos géneros y artistas, lo que limita el descubrimiento de música nueva. A ello se suma que compartir recomendaciones o crear listas conjuntas para actividades concretas, como estudiar, entrenar o viajar, resulta caótico cuando cada persona utiliza un servicio distinto. SoundCircle será una aplicación multiplataforma, para móvil y escritorio, de descubrimiento musical social. Permitirá crear listas de reproducción colaborativas filtradas por estado de ánimo o actividad, reseñar canciones y álbumes y participar en retos musicales semanales con votaciones. La aplicación no alojará ni transmitirá música propia completa: gestionará información de las obras, carátulas y enlaces para abrir los temas en plataformas externas.

Existen servicios de catalogación y valoración social, como Rate Your Music o Last.fm, y las propias plataformas de streaming ofrecen listas compartidas, pero cada propuesta cubre solo una parte del problema y suele depender de un único servicio. SoundCircle combinará la catalogación y la valoración social con listas colaborativas por estado de ánimo y con una gamificación articulada en retos musicales semanales, en los que se proponen canciones bajo una temática, se vota y se genera un podio automático, y en un sistema de puntos de reputación por actividad, al que podrán sumarse insignias desbloqueables en el perfil. Todo ello sin depender de una única plataforma de streaming.

La aplicación contará con tres perfiles de usuario, que serán después los roles del sistema. El usuario oyente buscará música, valorará y reseñará canciones y álbumes, creará listas y colaborará en las de otras personas, votará en los retos y, si el tiempo lo permite, seguirá a otros usuarios. Los oyentes acumularán puntos (y, si el tiempo lo permite, insignias) al reseñar, colaborar en listas y participar en retos, y alcanzar un umbral mínimo de actividad será requisito para solicitar el ascenso a curador verificado. El curador verificado dispondrá de las funciones del oyente y, además, publicará colecciones destacadas y creará los retos semanales. El administrador gestionará los usuarios, aprobará a los curadores y moderará el contenido.

## 2. Objetivos

### Objetivo general

Desarrollar una aplicación multiplataforma de descubrimiento musical social que permita a los usuarios crear listas colaborativas por estado de ánimo o actividad, valorar música y participar en retos semanales con votaciones.

### Objetivos específicos

1. Implementar un sistema de registro, autenticación y gestión de roles (oyente, curador verificado y administrador) con permisos diferenciados.
2. Desarrollar un buscador y un catálogo de obras musicales con metadatos, carátulas y etiquetas obtenidos de servicios externos, enlaces para abrirlas en plataformas de streaming, y valoraciones y reseñas de canciones y álbumes por parte de los usuarios.
3. Permitir crear listas de reproducción colaborativas, con varios colaboradores, clasificadas y filtrables por estado de ánimo o actividad, y colecciones destacadas publicadas por curadores verificados.
4. Gestionar la administración del sistema: alta y baja de usuarios, aprobación de las solicitudes de ascenso a curador (condicionadas a un umbral mínimo de actividad) y moderación de reseñas, listas y retos.
5. Implementar el sistema de gamificación y retos semanales: los curadores verificados crearán retos temáticos con fecha de inicio y cierre, los usuarios enviarán una propuesta musical, votarán para generar un podio automático (Top 3) y el sistema asignará puntos de reputación por actividad.
6. Permitir seguir a otros usuarios y consultar su actividad dentro de la aplicación **(MEJORA)**.
7. Integrar un reproductor de fragmentos de 30 segundos para la preescucha de temas dentro de la aplicación **(MEJORA)**.
8. Desarrollar el perfil de logros del usuario: insignias desbloqueables por hitos y estadísticas visuales personales sobre su actividad (valoraciones, géneros reseñados y listas) **(MEJORA)**.

### Requisitos no funcionales

- **Seguridad:** autenticación mediante tokens JWT, contraseñas almacenadas con hash, control de acceso por rol y protección frente a inyección SQL y XSS.
- **Usabilidad y accesibilidad:** diseño adaptable a móvil y escritorio y cumplimiento de las pautas WCAG básicas.
- **Rendimiento:** respuestas de la API en menos de 2 segundos en las operaciones habituales, con paginación de listados y búsquedas.
- **Mantenibilidad:** código organizado por capas y patrón MVVM, bajo control de versiones con Git.
- **Protección de datos:** cumplimiento del RGPD en el tratamiento de los datos personales de los usuarios.

## 3. Marco teórico-metodológico

### Disciplinas involucradas

- **Programación:** desarrollo orientado a objetos en C# del cliente y del servidor.
- **Desarrollo de interfaces:** interfaces adaptables con XAML y patrón MVVM, y prototipos en Figma.
- **Programación multimedia y dispositivos móviles:** cliente para móvil y escritorio y, en la mejora de preescucha, reproducción de muestras con MediaElement.
- **Acceso a datos y bases de datos:** modelo relacional en PostgreSQL y persistencia con Entity Framework Core.
- **Programación de servicios y procesos:** API REST, consumo de APIs externas y comunicaciones seguras.
- **Seguridad:** autenticación con JWT, hash de contraseñas, control por roles y RGPD.
- **Entornos de desarrollo y despliegue:** Git, GitHub, pruebas, contenedores con Docker y despliegue con docker-compose.

### Arquitectura y modelo de datos

- **Arquitectura:** cliente-servidor desacoplada. El cliente multiplataforma seguirá el patrón MVVM y consumirá una API RESTful organizada por capas (controladores, servicios y acceso a datos). Esquema: cliente .NET MAUI → API ASP.NET Core → PostgreSQL; API → Deezer / Last.fm.

  ```text
  Cliente .NET MAUI → API ASP.NET Core → PostgreSQL
                      API ASP.NET Core → Deezer / Last.fm
  ```

- **Entidades principales:** Usuario (con su atributo de puntos), Rol, ObraMusical, ListaColaborativa, DetalleLista, Resena, RetoSemanal, PropuestaReto y Voto, además de Insignia y UsuarioInsignia para la mejora de logros y de las relaciones de seguimiento y colaboración que se concretarán en el análisis.
- **Gamificación:** la capa de servicios de la API REST gestionará automáticamente las reglas de negocio: cálculo de puntos por acción y cierre de retos con cálculo de ganadores al cumplirse la fecha límite, mediante una tarea programada en segundo plano. En la mejora de logros, también el desbloqueo de insignias por hitos.
- **Integraciones externas:** Deezer API y Last.fm API (metadatos, carátulas y etiquetas; fragmentos de muestra solo para la mejora de preescucha) y enlaces a plataformas de streaming externas, además de Aiven for PostgreSQL como base de datos gestionada.

### Metodología

- **Análisis:** requisitos, actores y casos de uso; justificación de la elección del backend y validación del acceso a las APIs externas.
- **Diseño:** modelo de datos, arquitectura y prototipos de interfaz en Figma.
- **Desarrollo iterativo incremental:** funcionalidades por orden de prioridad, empezando por la autenticación y los roles, con tablero Kanban en GitHub Projects y sprints de 2 semanas.
- **Pruebas:** unitarias con xUnit, de integración de la API con Postman y de usabilidad para cada rol.
- **Despliegue:** API y PostgreSQL en contenedores Docker mediante docker-compose en un equipo propio, con Aiven (plan gratuito) como base de datos remota opcional, y paquetes de instalación del cliente.
- **Control de versiones:** repositorio Git en GitHub con las ramas `main` (estable), `develop` (integración) y `feature/*` (una por funcionalidad).

## 4. Recursos

### Planificación temporal (20 semanas, 5 meses)

| Fase | Semanas | Peso | Contenido |
| --- | --- | ---: | --- |
| Análisis y diseño | 1–3 | 15 % | Requisitos, actores y casos de uso; modelo de datos, arquitectura y prototipos en Figma; decisión final del backend. |
| Desarrollo | 4–15 | 60 % | Seis sprints de 2 semanas: (1) autenticación y roles; (2) catálogo y APIs externas; (3) listas colaborativas; (4) valoraciones y reseñas; (5) curación, retos semanales y sistema de puntos; (6) administración y, si hay tiempo, mejoras. |
| Pruebas y corrección | 16–18 | 15 % | Pruebas unitarias, de integración y de usabilidad por rol; corrección de errores. |
| Despliegue y documentación | 19–20 | 10 % | Despliegue con docker-compose, paquetes de instalación del cliente y documentación final. |

### Tecnologías

- **Frontend:** C# y XAML con .NET MAUI y CommunityToolkit.Mvvm.
- **Backend:** C# con ASP.NET Core Web API y Entity Framework Core con el proveedor Npgsql. Como alternativa secundaria se contempla Python con FastAPI; la elección final se justificará en el análisis.
- **Base de datos:** PostgreSQL, en un contenedor Docker y, si se necesita acceso remoto, como servicio gestionado en Aiven (plan gratuito).
- **Librerías y servicios:** CommunityToolkit.Maui (componente MediaElement, solo para la preescucha (MEJORA)), Deezer API, Last.fm API y xUnit (pruebas unitarias).

### Entorno de desarrollo

Ordenador personal con Windows y conexión a internet, Visual Studio 2026, pgAdmin, Postman, Figma, Git con GitHub y Docker.

### Datos de prueba

Se emplearán datos ficticios de usuarios, roles, listas, reseñas, retos y votos mediante seeders, y datos públicos de las APIs de Deezer y Last.fm para las obras musicales. No se utilizarán datos reales de personas. Si el acceso a alguna API externa no estuviera disponible, se empleará un catálogo local de demostración.

## 5. Presupuesto

### Presupuesto académico

- **Coste durante el curso:** 0 €, al emplearse software libre y planes gratuitos, incluida la base de datos gestionada en el plan gratuito de Aiven.
- **Coste de una puesta en producción real:** entre 110 € y 290 € al año (VPS, base de datos gestionada, dominio y certificado SSL), sujeto a las condiciones de uso de las APIs externas.

### Alcance esperado

- **Producto mínimo viable:** registro, autenticación y roles; catálogo y búsqueda de obras; listas colaborativas por estado de ánimo o actividad; valoraciones y reseñas de obras; colecciones destacadas; retos semanales con votación y podio automático y puntos de reputación; y administración del sistema (objetivos 1 a 5).
- **Mejoras previstas:** seguimiento entre usuarios, reproductor de fragmentos de 30 segundos y perfil de logros con insignias y estadísticas visuales personales (objetivos 6 a 8).
- **Escalabilidad futura:** recomendaciones personalizadas, integración de más servicios musicales, notificaciones y versión para otras plataformas.

## 6. Bibliografía

- .NET MAUI y XAML → framework de interfaces multiplataforma. <https://learn.microsoft.com/dotnet/maui/>
- C# → documentación oficial del lenguaje. <https://learn.microsoft.com/dotnet/csharp/>
- CommunityToolkit (Mvvm y Maui) → patrón MVVM y componente MediaElement. <https://learn.microsoft.com/dotnet/communitytoolkit/>
- ASP.NET Core → desarrollo de la API web. <https://learn.microsoft.com/aspnet/core/>
- Entity Framework Core → acceso a datos y mapeo objeto-relacional. <https://learn.microsoft.com/ef/core/>
- Python y FastAPI → backend alternativo. <https://docs.python.org/3/> y <https://fastapi.tiangolo.com/>
- PostgreSQL y pgAdmin → gestor de base de datos y su herramienta de administración. <https://www.postgresql.org/docs/> y <https://www.pgadmin.org/docs/>
- Npgsql → proveedor de PostgreSQL para Entity Framework Core. <https://www.npgsql.org/efcore/>
- Aiven for PostgreSQL → base de datos gestionada y plan gratuito. <https://aiven.io/docs/products/postgresql>
- Deezer API → metadatos, carátulas y muestras. <https://developers.deezer.com/api>
- Last.fm API → metadatos y etiquetas musicales. <https://www.last.fm/api>
- Git y GitHub → control de versiones, repositorio y tablero de tareas. <https://git-scm.com/doc> y <https://docs.github.com/>
- Docker → contenedores. <https://docs.docker.com/>
- Visual Studio 2026 → entorno de desarrollo. <https://learn.microsoft.com/visualstudio/>
- Postman → pruebas de la API. <https://learning.postman.com/docs/>
- xUnit → pruebas unitarias en .NET. <https://xunit.net/>
- Figma → prototipos de interfaz. <https://help.figma.com/>
- Rate Your Music → aplicación similar citada en la introducción. <https://rateyourmusic.com/>
- RGPD → Reglamento (UE) 2016/679. <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- WCAG → pautas de accesibilidad web. <https://www.w3.org/WAI/standards-guidelines/wcag/>
