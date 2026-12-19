# Anteproyecto: Aplicación GoalZone

| Producto | Alumno | Ciclo |
|---|---|---|
| GoalZone | Raúl Cabezas Córdoba | 2º DAM (Desarrollo de Aplicaciones Multiplataforma) |

## Índice

1. [Introducción](#1-introducción)
2. [Objetivos](#2-objetivos)
3. [Marco teórico-metodológico](#3-marco-teórico-metodológico)
4. [Recursos](#4-recursos)
5. [Presupuesto](#5-presupuesto)
6. [Bibliografía](#6-bibliografía)

---

## 1. Introducción

Hoy en día, millones de aficionados consultan resultados, plantillas y estadísticas desde el móvil. Sin embargo, la información suele estar repartida entre varias aplicaciones, llena de publicidad o centrada solo en los resultados del día. Quien quiere conocer el historial de un club, el palmarés de un equipo o la trayectoria de un jugador debe navegar por muchas pantallas y fuentes distintas.

**GoalZone** será una aplicación multiplataforma, desarrollada en C#, que reunirá en un único lugar la información de equipos, jugadores, competiciones, partidos y trofeos. Los datos se almacenarán en una base de datos propia y se ofrecerán mediante una interfaz clara y rápida, con fichas detalladas, clasificaciones y un palmarés histórico por club.

Existen aplicaciones similares como [FotMob](https://www.fotmob.com) o [BeSoccer](https://www.besoccer.com), muy orientadas al resultado en directo y a las notificaciones. GoalZone se diferenciará por centrarse en la consulta de datos históricos y de contexto (plantillas, trayectoria de jugadores y trofeos), con un panel de administración propio para mantener esos datos.

La aplicación tendrá tres perfiles:

| Perfil | Qué puede hacer |
|---|---|
| **Invitado** | Consultar la información pública. |
| **Usuario registrado** | Además, marcar favoritos y personalizar su inicio. |
| **Administrador** | Gestionar los datos y los usuarios del sistema. |

## 2. Objetivos

### Objetivo general

Desarrollar una aplicación multiplataforma en C# que permita a los aficionados consultar y seguir información de equipos, jugadores, competiciones y trofeos de fútbol a partir de una base de datos propia.

### Objetivos específicos

1. Implementar un sistema de registro, login y gestión de roles (invitado, usuario y administrador).
2. Desarrollar el módulo de equipos, con ficha del club, escudo, estadio y plantilla.
3. Desarrollar el módulo de jugadores, con ficha personal, posición, equipo actual y estadísticas por temporada.
4. Permitir consultar competiciones, calendarios, resultados y clasificaciones.
5. Gestionar el palmarés, mostrando los trofeos conseguidos por cada equipo y jugador.
6. Permitir al usuario registrado marcar equipos y jugadores favoritos y ver una pantalla de inicio personalizada.
7. Implementar un panel de administración para gestionar equipos, jugadores, competiciones, trofeos y usuarios.
8. Integrar un comparador de jugadores y avisos de partidos de los equipos favoritos (**MEJORA**).

### Requisitos no funcionales

- **Seguridad:** contraseñas cifradas con hash, control de acceso por rol y consultas parametrizadas frente a inyección SQL.
- **Usabilidad:** diseño adaptable a distintos tamaños de pantalla y navegación sencilla.
- **Rendimiento:** respuestas de la API en tiempos adecuados, con paginación en los listados largos.
- **Mantenibilidad:** código organizado por capas, bajo control de versiones.
- **Protección de datos:** cumplimiento del RGPD en el tratamiento de los datos de los usuarios registrados.

## 3. Marco teórico-metodológico

### Disciplinas involucradas

| Disciplina | Aplicación en el proyecto |
|---|---|
| Desarrollo en entorno cliente | Creación de la interfaz de la aplicación multiplataforma. |
| Desarrollo en entorno servidor | API que contiene la lógica de negocio y el acceso a datos. |
| Bases de datos | Diseño relacional para almacenar equipos, jugadores, partidos y trofeos. |
| Diseño de interfaces | Pantallas, navegación y experiencia de usuario. |
| Seguridad | Autenticación, sesiones, roles y protección de datos. |
| Despliegue | Publicación de la API y la base de datos en un servidor accesible. |
| Consumo de servicios externos | Importación de datos desde una API pública de fútbol. |

### Arquitectura y modelo de datos

- **Arquitectura:** cliente-servidor con API REST. La aplicación cliente consumirá la API, que será la única con acceso a la base de datos. El cliente seguirá el patrón `MVVM` y la API una estructura por capas.
- **Entidades principales:** usuario, rol, equipo, jugador, competición, temporada, partido, estadística de jugador, trofeo y favorito.
- **Integraciones externas:** API pública de datos de fútbol para la carga inicial y la actualización de datos.

```text
Aplicación cliente (.NET MAUI)  -->  API REST (ASP.NET Core)  -->  Base de datos (MySQL)
```

### Metodología

1. **Análisis:** requisitos, actores y casos de uso.
2. **Diseño:** modelo de datos, arquitectura y prototipos de las pantallas.
3. **Desarrollo iterativo:** sprints de dos semanas, empezando por autenticación y roles, y siguiendo por equipos, jugadores, competiciones, trofeos y administración. Las tareas se gestionarán con un tablero Kanban en GitHub Projects.
4. **Pruebas:** unitarias de la lógica de negocio, de integración de la API y de usabilidad para cada rol.
5. **Despliegue:** publicación de la API en un servicio PaaS y distribución de la aplicación cliente.

**Control de versiones:** repositorio Git en GitHub con la siguiente estrategia de ramas:

```text
main        -> versión estable
develop     -> integración
(una rama por funcionalidad)
```

## 4. Recursos

### Planificación temporal

El tiempo disponible hasta la entrega final se repartirá entre las fases de la metodología. El diagrama de Gantt detallado se elaborará en la planificación del proyecto.

| Fase | Peso aproximado |
|---|---:|
| Análisis y diseño | 20 % |
| Desarrollo | 55 % |
| Pruebas y corrección | 15 % |
| Despliegue y documentación | 10 % |

### Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | C# y XAML con .NET MAUI |
| Backend | C# con ASP.NET Core Web API y Entity Framework Core |
| Base de datos | MySQL |
| Autenticación | Tokens JWT de ASP.NET Core |
| Pruebas | xUnit.net |
| Datos | API football-data.org |

### Entorno de desarrollo

- Ordenador personal con Windows y conexión a internet.
- Visual Studio como IDE y MySQLWorkbench para la base de datos.
- Git y GitHub para el control de versiones.
- Servicio PaaS (Azure App Service) para el despliegue.

### Datos de prueba

La base de datos se poblará con scripts de carga (*seeders*) que usarán datos públicos de equipos, jugadores, partidos y trofeos importados desde la API football-data.org, completados con datos ficticios. Los usuarios de prueba serán ficticios, por lo que no se tratarán datos reales de personas.

## 5. Presupuesto

### Presupuesto académico

| Escenario | Coste |
|---|---|
| Durante el curso | Nulo, ya que se usarán herramientas gratuitas o con licencia educativa y el plan gratuito de la API de datos. |
| Puesta en producción real | Entre 100 € y 300 € al año en alojamiento, base de datos y dominio. Si fuese necesario un plan de pago de la API de datos, se sumaría a esa cantidad. |

### Alcance esperado

**Producto mínimo viable:**

- Login y roles.
- Consulta de equipos y jugadores.
- Competiciones, resultados y clasificaciones.
- Palmarés de trofeos.
- Favoritos.
- Panel de administración.

**Mejoras previstas:** comparador de jugadores y avisos de partidos de los equipos favoritos.

**Escalabilidad futura:** resultados en directo, versión para iOS, estadísticas avanzadas y soporte para más ligas.

## 6. Bibliografía

| Recurso | Descripción | Enlace |
|---|---|---|
| C# y .NET | Documentación oficial del lenguaje y la plataforma | [learn.microsoft.com/dotnet](https://learn.microsoft.com/dotnet/) |
| .NET MAUI | Framework multiplataforma para la interfaz | [learn.microsoft.com/dotnet/maui](https://learn.microsoft.com/dotnet/maui/) |
| ASP.NET Core | Framework para la API REST y la autenticación JWT | [learn.microsoft.com/aspnet/core](https://learn.microsoft.com/aspnet/core/) |
| Entity Framework Core | ORM para el acceso a datos | [learn.microsoft.com/ef/core](https://learn.microsoft.com/ef/core/) |
| MySQL y MySQLWorkbench | Documentación del gestor y su herramienta de administración | [dev.mysql.com/doc](https://dev.mysql.com/doc/) |
| football-data.org | API pública de datos de fútbol | [Quickstart](https://www.football-data.org/documentation/quickstart) |
| xUnit.net | Framework de pruebas unitarias | [xunit.net](https://xunit.net/) |
| Git y GitHub | Control de versiones y gestión de tareas | [docs.github.com](https://docs.github.com/) |
| Visual Studio | Documentación del IDE | [learn.microsoft.com/visualstudio](https://learn.microsoft.com/visualstudio/) |
| Azure App Service | Plataforma de despliegue (PaaS) | [learn.microsoft.com/azure/app-service](https://learn.microsoft.com/azure/app-service/) |
| RGPD | Reglamento de protección de datos | [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj) |
| FotMob y BeSoccer | Aplicaciones similares analizadas | [FotMob](https://www.fotmob.com) · [BeSoccer](https://www.besoccer.com) |