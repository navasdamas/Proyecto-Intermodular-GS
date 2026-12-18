# Anteproyecto · UCAL Hub

> **Plataforma integral de gestión del club de baloncesto UCAL Lucena: ERP Odoo, web de noticias y app .NET MAUI**

| Producto | Alumno | Ciclo | Tutor |
|----------|--------|-------|-------|
| UCAL Hub | Héctor Mora Sánchez | DAM | Jesús Castellano |

---

## Índice

1. [Introducción](#1-introducción)
2. [Objetivos](#2-objetivos)
3. [Marco teórico-metodológico](#3-marco-teórico-metodológico)
4. [Recursos](#4-recursos)
5. [Presupuesto](#5-presupuesto)
6. [Bibliografía](#6-bibliografía)

---

## 1. Introducción

### 1.1. El problema

El club de baloncesto **UCAL Lucena**, como cualquier club de cantera, gestiona a diario decenas de jugadores, varios equipos y muchas familias con herramientas dispersas:

- Hojas de cálculo.
- Grupos de WhatsApp.
- Cuotas cobradas a mano.
- Noticias repartidas por redes sociales.

El resultado son mensajes que se pierden, calendarios desactualizados, entrenadores que no saben cuántos jugadores acudirán y familias que no tienen un canal claro para hablar con ellos. Afecta a la **directiva**, a los **entrenadores** (muchas veces voluntarios que comparten su número personal) y a las **familias** de los jugadores.

### 1.2. La solución: UCAL Hub

**UCAL Hub** es el ecosistema digital de UCAL Lucena, formado por tres piezas conectadas:

1. Un **sistema de gestión interna** del club (ERP Odoo).
2. Una **página web pública** donde el club publicará sus noticias.
3. Una **aplicación móvil** para entrenadores y familias.

En la aplicación se podrán consultar los partidos de cada equipo, las fechas de entrenamientos y encuentros, confirmar la asistencia a cada uno y hablar directamente con el entrenador sin recurrir a WhatsApp.

Aplicaciones como *TeamSnap*, *SportEasy* o *Spond* resuelven bien la comunicación de cada equipo, pero son servicios cerrados que no integran la administración del club. UCAL Hub aporta **una única fuente de datos** que une la gestión (equipos, jugadores, cuotas) con la comunicación diaria y que UCAL Lucena controla por completo.

### 1.3. Perfiles de usuario

| Perfil | Funciones principales |
|--------|-----------------------|
| **Administrador** (directiva) | Gestiona temporadas, equipos, jugadores, familias, cuotas y noticias. |
| **Entrenador** | Gestiona el calendario de sus equipos, consulta la asistencia prevista y se comunica con las familias. |
| **Familia** (padre, madre o tutor) | Consulta el calendario y los partidos, confirma la asistencia de sus hijos y escribe al entrenador. |
| **Jugador mayor de edad** | Tiene cuenta propia para consultar su calendario, confirmar su asistencia y hablar con el entrenador (en los menores lo hace su tutor). |
| **Visitante** | Lee las noticias y los resultados públicos en la web. |

---

## 2. Objetivos

### 2.1. Objetivo general

**Desarrollar** una plataforma de gestión para un club de baloncesto, formada por un ERP Odoo, una web de noticias y una aplicación móvil con .NET MAUI, que permita a la directiva, los entrenadores y las familias administrar el club, consultar partidos y entrenamientos, confirmar la asistencia y comunicarse sin depender de WhatsApp.

### 2.2. Objetivos específicos

1. **Implementar** la autenticación y gestión de roles (administrador, entrenador, familia y jugador mayor de edad) en el ERP y en la aplicación móvil.
2. **Gestionar** en Odoo la estructura deportiva: temporadas, categorías, equipos, jugadores, entrenadores y familias.
3. **Gestionar** en Odoo las inscripciones y cuotas de los jugadores con su facturación y control de pagos.
4. **Desarrollar** una página web de noticias del club, con publicación desde el panel de administración y consulta pública.
5. **Desarrollar** en la app móvil la visualización de partidos de cada equipo del club, con fechas, rivales y resultados.
6. **Permitir** a familias y jugadores mayores de edad consultar entrenamientos y partidos y confirmar la asistencia, con recuento por evento para el entrenador.
7. **Integrar** un chat entre familias o jugadores mayores de edad y el entrenador, dentro de la app, que sustituya a los grupos de WhatsApp. *(MEJORA)*
8. **Enviar** notificaciones push de cambios de horario, nuevos mensajes y recordatorios de asistencia. *(MEJORA)*

### 2.3. Requisitos no funcionales

- **Seguridad:** contraseñas cifradas, acceso a la API por token, control por rol y protección frente a inyección SQL y XSS.
- **Usabilidad y accesibilidad:** app y web adaptables a distintos dispositivos, con pautas WCAG básicas.
- **Rendimiento:** respuestas ágiles para un club de unos 100–300 jugadores y 10–15 equipos.
- **Mantenibilidad:** módulos de Odoo organizados por funcionalidad, app con patrón MVVM y control de versiones.
- **Protección de datos:** cumplimiento del RGPD, con especial cuidado en los datos de menores y cuenta propia solo para mayores de edad.

---

## 3. Marco teórico-metodológico

### 3.1. Disciplinas involucradas

| Disciplina | Aplicación en el proyecto |
|------------|---------------------------|
| Sistemas de gestión empresarial | Configuración y ampliación de Odoo como ERP del club (cuotas, facturación, contactos). |
| Desarrollo en entorno servidor | Módulos propios en Python y API REST que expone los datos del club. |
| Desarrollo en entorno cliente | Sitio web de noticias con las herramientas web de Odoo. |
| Programación multimedia y de dispositivos móviles | Aplicación multiplataforma con .NET MAUI. |
| Desarrollo de interfaces | Diseño de pantallas usables y accesibles para cada rol. |
| Bases de datos y acceso a datos | Modelo relacional en PostgreSQL gestionado a través del ORM de Odoo. |
| Comunicación en tiempo real | Mensajería entre familias y entrenadores y notificaciones push. |
| Seguridad y protección de datos | Autenticación, roles y tratamiento de datos según el RGPD: tutores para menores y cuenta propia para mayores de edad. |
| Despliegue | Publicación del sistema en un servidor mediante contenedores. |

### 3.2. Arquitectura y modelo de datos

- **Arquitectura:** cliente-servidor con API REST. **Odoo** será el núcleo y la única fuente de datos; la web se servirá desde Odoo y la app **.NET MAUI** (patrón MVVM) consumirá la API mediante un módulo propio con autenticación por token.
- **Entidades principales:** temporada, categoría, equipo, jugador, familia/tutor, entrenador, cuenta de usuario con rol, evento (entrenamiento o partido), asistencia, conversación y mensaje, noticia, cuota y factura.
- **Integraciones externas:** Firebase Cloud Messaging (notificaciones push) y servidor de correo para avisos y recuperación de contraseña.
- **Decisión pendiente:** el chat se resolverá con mensajería propia en Odoo o con un pequeño servicio ASP.NET Core SignalR; la elección se justificará en el análisis.

Esquema general de la arquitectura:

```text
┌──────────────────────┐        ┌──────────────────────────────┐
│  App .NET MAUI       │  REST  │            Odoo              │
│  (MVVM · Android)    │◄──────►│  Módulos propios (Python)    │
└──────────────────────┘ token  │  API REST · Website · Blog   │
                                └──────────────┬───────────────┘
┌──────────────────────┐   HTTP                │ ORM
│  Web de noticias     │◄──────────────────────┤
│  (visitantes)        │                ┌──────▼───────┐
└──────────────────────┘                │  PostgreSQL  │
                                        └──────────────┘
        Firebase Cloud Messaging ──► notificaciones push
```

### 3.3. Metodología

1. **Análisis:** requisitos, actores y casos de uso con entrevistas a entrenadores y familias.
2. **Diseño:** modelo de datos, arquitectura, contrato de la API y prototipos de las pantallas.
3. **Desarrollo iterativo:** Scrum con *sprints* de 1 semana y tablero en GitHub Projects. Orden de trabajo:
   - Entorno y roles.
   - Estructura del club y cuotas en Odoo.
   - API y web de noticias.
   - App (partidos, calendario y asistencia) y chat.
   - Notificaciones, si hay tiempo.
4. **Pruebas:** pruebas unitarias con los frameworks de pruebas de Odoo y de .NET, pruebas de integración de la API y pruebas de usabilidad con cada rol.
5. **Despliegue:** Odoo y PostgreSQL en contenedores sobre un servidor VPS; app distribuida como paquete Android.

**Control de versiones:** repositorio Git en GitHub con ramas `main` (estable), `develop` y `feature/*`, integradas mediante *pull requests*:

```bash
git switch develop
git switch -c feature/asistencia
# ... desarrollo ...
git push -u origin feature/asistencia   # y pull request hacia develop
```

---

## 4. Recursos

### 4.1. Planificación temporal

Duración total estimada: **unas 15 semanas, del 8 de enero al 23 de abril de 2027**.

| Fase | Fechas | Contenido | Semanas | Peso |
|------|--------|-----------|:-------:|:----:|
| **Análisis** | 8–22 ene | Reuniones con el club, requisitos por rol, viabilidad de Odoo y anteproyecto | 2 | 15 % |
| **Diseño** | 25 ene–5 feb | Casos de uso, modelo de datos, wireframes y arquitectura | 2 | 12 % |
| **Desarrollo** | 8 feb–15 mar | 5 sprints semanales: entorno y roles; Odoo (club y cuotas); API y web de noticias; app (partidos, calendario, asistencia); chat | 5 | 35 % |
| **Pruebas y corrección** | 17 mar–6 abr | Unitarias, integración, pruebas con el club y corrección de errores | 3 | 21 % |
| **Despliegue y documentación** | 7–23 abr | Despliegue, manuales, memoria y presentación | 2,5 | 17 % |

**Hitos:**

- [ ] Aprobación del anteproyecto — **22 de enero**.
- [ ] Entrega intermedia con prototipo funcional — **15 de marzo**.
- [ ] Entrega final — **23 de abril**.

### 4.2. Tecnologías

| Capa | Tecnología |
|------|------------|
| Núcleo, backend y API | Odoo Community (Python) con módulos propios y controladores REST |
| Frontend web | Módulos Website y Blog de Odoo para la web de noticias |
| App móvil | C# y .NET MAUI con patrón MVVM; Android como objetivo principal |
| Base de datos | PostgreSQL |
| Servicios y chat | Firebase Cloud Messaging; mensajería de Odoo o ASP.NET Core SignalR (a decidir en el análisis) |
| Despliegue y control de versiones | Docker en un VPS; Git y GitHub |

### 4.3. Entorno de desarrollo

- Equipo personal con **Windows 11** y conexión a internet.
- **Visual Studio** para .NET MAUI con emulador Android y un móvil físico para pruebas.
- **Visual Studio Code** para los módulos de Odoo.
- Cliente de **PostgreSQL**.
- **Docker Desktop**.
- **Git** y **GitHub**.

### 4.4. Datos de prueba

Se cargarán con scripts (*seeders*) datos **ficticios**: dos temporadas, unos 8 equipos, unos 100 jugadores, sus familias, calendarios de partidos y entrenamientos, mensajes y noticias de ejemplo.

> ⚠️ No se usarán datos reales de menores. Si se hiciera una prueba piloto con un club real, los datos se anonimizarían y se pediría el consentimiento de los tutores.

---

## 5. Presupuesto

### 5.1. Presupuesto académico

| Concepto | Coste |
|----------|-------|
| Desarrollo durante el curso (Odoo Community, PostgreSQL, Docker, Visual Studio y GitHub gratuitos, plan gratuito de Firebase) | **0 €** |
| Puesta en producción real (VPS, dominio, copias de seguridad y correo) | **150 € – 400 € / año** |
| Publicación en Google Play | 25 € (pago único) |
| Publicación en App Store (si se distribuye en iOS) | 99 € / año |

### 5.2. Alcance esperado

- **Producto mínimo viable (objetivos 1–7):** ERP con roles, equipos, jugadores y cuotas; web de noticias; app con partidos, calendario, asistencia y chat, todo desplegado en un servidor.
- **Mejoras previstas:** notificaciones push (objetivo 8).
- **Escalabilidad futura:**
  - Estadísticas de jugadores y partidos.
  - Convocatorias automáticas.
  - Pago online de cuotas desde la app.
  - Tienda de equipación con el comercio electrónico de Odoo.
  - Reserva de pabellones.
  - Versión para iOS.
  - Uso por varios clubes.

---

## 6. Bibliografía

| Recurso | Descripción |
|---------|-------------|
| [Odoo](https://www.odoo.com/documentation/) | Documentación oficial: ERP, Website, Blog, desarrollo de módulos y API externa |
| [.NET MAUI](https://learn.microsoft.com/dotnet/maui/) | Documentación oficial de Microsoft para apps multiplataforma con C# |
| [ASP.NET Core SignalR](https://learn.microsoft.com/aspnet/core/signalr/) | Documentación oficial de comunicación en tiempo real |
| [PostgreSQL](https://www.postgresql.org/docs/) | Documentación oficial del sistema gestor de base de datos |
| [Python](https://docs.python.org/3/) | Documentación oficial del lenguaje de los módulos de Odoo |
| [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging) | Notificaciones push multiplataforma |
| [Git y GitHub](https://docs.github.com/) | Documentación de control de versiones, ramas y GitHub Projects |
| [Docker](https://docs.docker.com/) | Documentación oficial de contenedores |
| [RGPD](https://eur-lex.europa.eu/eli/reg/2016/679/oj) | Reglamento (UE) 2016/679 de protección de datos |
| [WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/) | Pautas de accesibilidad para el contenido web (W3C) |
