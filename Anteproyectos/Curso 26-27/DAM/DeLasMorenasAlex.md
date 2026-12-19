# Anteproyecto: AgricolaJobs

> Sistema de gestión de empleo agrícola para dispositivos móviles
> **Trabajador · Empresa · Administrador**

| Campo | Datos |
|-------|-------|
| **Título** | Sistema de gestión de empleo agrícola |
| **Producto** | AgricolaJobs |
| **Alumno** | Alex De Las Morenas Ordóñez |
| **Ciclo** | Desarrollo de Aplicaciones Multiplataforma (2.º DAM) |
| **Centro** | IES Luis Carrillo de Sotomayor |
| **Curso** | 2026/2027 |

## Índice

1. [Introducción](#1-introducción)
2. [Objetivos](#2-objetivos)
3. [Marco teórico-metodológico](#3-marco-teórico-metodológico)
4. [Recursos](#4-recursos)
5. [Presupuesto](#5-presupuesto)
6. [Alcance esperado](#6-alcance-esperado)
7. [Bibliografía](#7-bibliografía)

---

## 1. Introducción

Las campañas agrícolas, como la recogida de la aceituna, requieren mano de obra temporal en plazos muy cortos. Con frecuencia, los puestos se cubren mediante contactos personales, grupos de mensajería o anuncios dispersos. Los trabajadores no tienen un lugar único donde consultar ofertas y conocer el estado de sus solicitudes, y las empresas tienen dificultades para organizar a los candidatos.

**AgricolaJobs** será una aplicación móvil que conectará a trabajadores y empresas del sector agrícola. A diferencia de portales generalistas como InfoJobs o Indeed, se centrará en un único sector y ofrecerá un flujo sencillo de solicitud, aceptación y rechazo. El proyecto parte de una versión web desarrollada el curso anterior, que se rediseñará y ampliará para el móvil.

La aplicación tendrá tres actores:

| Actor | Qué podrá hacer |
|-------|-----------------|
| **Trabajador** | Consultar ofertas, solicitarlas, recibir notificaciones y editar su perfil. |
| **Empresa** | Gestionar sus empleos activos e inactivos, revisar las solicitudes de cada empleo y recibir notificaciones. |
| **Administrador** | Consultar todos los usuarios y empresas con sus datos y los avisos de soporte. |

## 2. Objetivos

### Objetivo general

Desarrollar una aplicación móvil que permita a trabajadores y empresas del sector agrícola publicar, buscar y gestionar ofertas de empleo, con un panel de administración para supervisar la plataforma.

### Objetivos específicos

1. Implementar la autenticación y la gestión de roles (trabajador, empresa y administrador).
2. Desarrollar el módulo del trabajador para buscar empleos, solicitarlos y consultar el estado de cada solicitud.
3. Desarrollar el módulo de empresa para publicar empleos, activarlos o desactivarlos y revisar sus solicitudes (en solicitud, aceptadas y rechazadas).
4. Implementar el panel de administración para consultar usuarios y empresas con todos sus datos y los avisos de soporte.
5. Permitir a trabajadores y empresas editar los datos de su perfil, salvo la imagen.
6. Integrar un sistema de notificaciones para trabajadores y empresas.
7. Desplegar la API y la aplicación en un entorno accesible y documentar su uso.

### Requisitos no funcionales

- **Seguridad:** contraseñas cifradas, control de acceso por rol y protección frente a inyección SQL y XSS.
- **Usabilidad y accesibilidad:** diseño adaptable a distintas pantallas y pautas WCAG básicas.
- **Rendimiento:** tiempos de respuesta adecuados al volumen de datos previsto.
- **Mantenibilidad:** código por capas y bajo control de versiones.
- **Protección de datos:** cumplimiento del RGPD.

## 3. Marco teórico-metodológico

### Disciplinas involucradas

| Disciplina | Aplicación en el proyecto |
|------------|---------------------------|
| Desarrollo en entorno cliente | Aplicación Android para los tres roles |
| Desarrollo en entorno servidor | API REST con autenticación y control de acceso por rol |
| Bases de datos | Usuarios, empleos y solicitudes |
| Diseño de interfaces | Prototipos y pantallas móviles para cada rol |
| Seguridad | Tokens de acceso, contraseñas cifradas y validación de datos |
| Despliegue | API y base de datos en contenedores |

Estas disciplinas reflejan los módulos de *Desarrollo de interfaces*, *Programación multimedia y dispositivos móviles* y *Acceso a datos*.

### Arquitectura y modelo de datos

Arquitectura **cliente-servidor**, con una API REST independiente de la aplicación y un servidor organizado por capas (controladores, servicios y repositorios).

```mermaid
flowchart LR
    A["Aplicación Android<br/>Kotlin + Jetpack Compose"] --> B["API REST<br/>Kotlin + Spring Boot"]
    B --> C[("PostgreSQL")]
```

- **Entidades principales:** `usuario`, `trabajador`, `empresa`, `empleo`, `solicitud`, `notificación` y `aviso de soporte`.
- **Integraciones externas:** no se prevén APIs de terceros en esta fase.

### Metodología

- **Análisis:** requisitos, actores y casos de uso a partir de la versión web anterior.
- **Diseño:** modelo de datos, arquitectura y prototipos de pantallas.
- **Desarrollo iterativo:** por módulos (login y roles, trabajador, empresa, administración, perfil y notificaciones), sin *sprints* formales.
- **Pruebas:** unitarias con JUnit, de integración sobre la API y de usabilidad con una persona por rol.
- **Despliegue:** contenedores con Docker en un VPS.
- **Control de versiones:** repositorio Git remoto con ramas `main`, `develop` y una rama *feature* por módulo.

## 4. Recursos

### Planificación temporal

El proyecto dura **26 semanas**, del 16/11/2026 al 18/05/2027, de lunes a viernes y con festivos incluidos.

| Fase | Fechas | Días laborables | Peso |
|------|--------|----------------:|-----:|
| Análisis y diseño | 16/11/2026 – 17/12/2026 | 22 | 17,9 % |
| Desarrollo | 18/12/2026 – 08/04/2027 | 74 | 60,2 % |
| Pruebas y corrección | 09/04/2027 – 29/04/2027 | 15 | 12,2 % |
| Despliegue y documentación | 30/04/2027 – 17/05/2027 | 12 | 9,8 % |

**Hitos:**

| Hito | Fecha |
|------|-------|
| Aprobación del anteproyecto | 30/11/2026 |
| Entrega intermedia | 26/02/2027 |
| Entrega final | 18/05/2027 |

```mermaid
gantt
    title Planificación de AgricolaJobs
    dateFormat YYYY-MM-DD
    axisFormat %m/%Y
    section Fases
    Análisis y diseño           :2026-11-16, 2026-12-18
    Desarrollo                  :2026-12-18, 2027-04-09
    Pruebas y corrección        :2027-04-09, 2027-04-30
    Despliegue y documentación  :2027-04-30, 2027-05-18
    section Hitos
    Aprobación del anteproyecto :milestone, 2026-11-30, 0d
    Entrega intermedia          :milestone, 2027-02-26, 0d
    Entrega final               :milestone, 2027-05-18, 0d
```

### Tecnologías

| Capa | Tecnología |
|------|------------|
| Frontend | Kotlin y Jetpack Compose (Android) |
| Backend | Kotlin y Spring Boot (API REST) |
| Base de datos | PostgreSQL |
| Librerías específicas | JUnit para las pruebas unitarias |
| Servicios específicos | Docker para la API y la base de datos |

### Entorno y datos de prueba

- **Equipo:** ordenador personal con Internet y Windows; Android Studio como IDE (con emulador y cliente de base de datos), Git y Docker.
- **Datos de prueba:** datos ficticios cargados con *scripts* (*seeders*): usuarios de cada rol, empresas, empleos y solicitudes. No se usarán datos reales.

## 5. Presupuesto

| Escenario | Coste |
|-----------|-------|
| Durante el curso | Sin costes, al usar software libre y herramientas gratuitas |
| En producción real | Entre 70 € y 150 € al año (estimación de un VPS básico y un dominio) |

## 6. Alcance esperado

- **Producto mínimo viable:** aplicación desplegada con autenticación y roles, módulos de trabajador y empresa, panel de administración, edición de perfil y notificaciones (objetivos 1 a 7).
- **Mejoras previstas:** ninguna definida en esta fase; si se añaden, se marcarán como `(MEJORA)`.
- **Escalabilidad futura:** nuevos clientes (iOS o web) sobre la misma API REST.

## 7. Bibliografía

- [Kotlin](https://kotlinlang.org/docs/home.html): documentación oficial del lenguaje.
- [Jetpack Compose](https://developer.android.com/jetpack/compose): guía oficial de interfaces para Android.
- [Android Studio](https://developer.android.com/studio): documentación oficial del IDE.
- [Spring Boot](https://spring.io/projects/spring-boot): documentación oficial del framework del servidor.
- [PostgreSQL](https://www.postgresql.org/docs/): documentación oficial del sistema gestor.
- [Docker](https://docs.docker.com/): documentación oficial de contenedores.
- [Git](https://git-scm.com/doc): documentación oficial del control de versiones.
- [JUnit](https://junit.org/junit5/docs/current/user-guide/): guía oficial de pruebas unitarias.
- [RGPD](https://eur-lex.europa.eu/eli/reg/2016/679/oj): Reglamento (UE) 2016/679 de protección de datos.
- [WCAG 2.1](https://www.w3.org/TR/WCAG21/): pautas de accesibilidad para contenidos web.
