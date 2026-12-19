# AppPeques · Anteproyecto

> _Sistema multiplataforma de gestión de listas de nacimiento y puericultura_

| | |
|---|---|
| **Título** | Sistema multiplataforma de gestión de listas de nacimiento y puericultura |
| **Producto** | AppPeques |
| **Alumno** | Juan Antonio Ruiz Ramírez |
| **Ciclo** | C.F.G.S. Desarrollo de Aplicaciones Multiplataforma (2.º DAM) · Curso 2026/2027 |
| **Centro** | IES Luis Carrillo de Sotomayor |

El sistema se compone de tres aplicaciones conectadas a un mismo servicio central:

1. **Tienda**: aplicación de escritorio para el mostrador.
2. **Futuros padres**: aplicación móvil.
3. **Invitados**: página web, sin instalación.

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

Las **listas de nacimiento** permiten que familiares y amigos regalen a los futuros padres aquello que realmente necesitan. En muchos comercios de puericultura se gestionan todavía en papel o en hojas de cálculo:

- Los padres deben llamar o acudir a la tienda para saber qué se ha regalado.
- Los invitados no conocen en tiempo real lo que sigue disponible y se corre el riesgo de **duplicar regalos**.
- La tienda dedica tiempo a anotar pedidos, entregas y pagos, y le resulta difícil conocer la **rentabilidad real** de cada lista.

**AppPeques** será un sistema compuesto por una aplicación de escritorio para el mostrador, una aplicación móvil para los futuros padres y una página web para los invitados, conectadas a un mismo servicio central. La tienda dará de alta cada lista, gestionará sus artículos, controlará los pedidos a proveedores y realizará la liquidación final. Cada reserva quedará bloqueada al instante y se comunicará a los padres.

### Alternativas existentes

| Alternativa | Enfoque | Limitación para un comercio local |
|---|---|---|
| Lista de Nacimiento de El Corte Inglés | Ligada al catálogo de la propia cadena | No es utilizable por un comercio independiente |
| Babylist | Registro en línea orientado al comercio electrónico | Ajeno al inventario de un establecimiento local |
| Joy | Registro en línea orientado al comercio electrónico | Ajeno al inventario de un establecimiento local |

AppPeques se diferenciará por estar pensada para el **comercio físico independiente**: conectará la lista con su operativa y su fiscalidad, y mantendrá los datos bajo su control.

### Perfiles de usuario

| Perfil | Acceso | Permisos |
|---|---|---|
| **Tienda** | Aplicación de escritorio | Acceso completo a listas, artículos, logística y control económico |
| **Futuros padres** | Aplicación móvil, con las credenciales entregadas en el comercio | Consultar su lista y recibir avisos, sin modificar precios ni artículos |
| **Invitados** | Web, mediante un código o un QR, sin instalar nada ni registrarse | Ver lo disponible y reservar un regalo |

> [!NOTE]
> No existirá registro público: toda lista nacerá en la tienda.

---

## 2. Objetivos

### Objetivo general

**Desarrollar** una aplicación multiplataforma cliente-servidor que permita a un comercio de puericultura, a los futuros padres y a sus invitados gestionar, consultar y reservar en tiempo real los artículos de una lista de nacimiento, desde su alta en tienda hasta la liquidación final.

### Objetivos específicos

1. **Implementar** la autenticación y el control de acceso por roles, sin registro público, generando credenciales para los padres y un código único con QR para los invitados.
2. **Gestionar** las listas de nacimiento: datos de los padres, fecha probable de parto, entrega a cuenta, búsqueda y modo mostrador para clientes presenciales.
3. **Desarrollar** el mantenimiento de artículos con alta rápida (solo nombre y PVP obligatorios), IVA y recargo de equivalencia automáticos, carácter opcional y estados de seguimiento.
4. **Permitir** a los padres consultar su lista y a los invitados reservar desde la web, con nombre y dedicatoria, bloqueando el artículo al instante para evitar duplicados.
5. **Gestionar** la logística mediante hojas de pedido por proveedor que actualicen la disponibilidad en tienda al recibir cada artículo.
6. **Implementar** el cierre y la liquidación de la lista, validando que los artículos obligatorios estén pagados, descontando la entrega a cuenta y generando un informe PDF de rentabilidad.
7. **Integrar** notificaciones push que avisen a los padres, únicamente, cuando un invitado reserve o pague un artículo.
8. **Permitir** aportaciones parciales de varios invitados sobre artículos de importe elevado **(MEJORA)**.

### Requisitos no funcionales

- **Seguridad:** contraseñas almacenadas con hash, autorización por rol en el servidor, DTO filtrados (sin costes ni proveedores fuera de la tienda) y protección frente a inyección SQL y XSS.
- **Usabilidad y accesibilidad:** diseño adaptable a escritorio y móvil, reserva en pocos pasos y pautas básicas [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
- **Rendimiento y fiabilidad:** respuesta habitual inferior a 2 segundos y reservas concurrentes sin duplicidades.
- **Mantenibilidad:** arquitectura en capas, nomenclatura en español, importes en tipo `decimal` y control de versiones.
- **Protección de datos:** cumplimiento del RGPD, recogiendo solo los datos personales necesarios.

---

## 3. Marco teórico-metodológico

### Disciplinas involucradas

| Disciplina | Aplicación en el proyecto |
|---|---|
| Desarrollo de interfaces | Aplicación nativa de mostrador y móvil |
| Programación multimedia y dispositivos móviles | Cliente Android y notificaciones push |
| Acceso a datos | Persistencia, mapeo objeto-relacional y transacciones |
| Bases de datos | Modelo relacional normalizado para listas, artículos y reservas |
| Programación de servicios y procesos | API REST y control de reservas concurrentes |
| Diseño web | Vista adaptable para los invitados |
| Sistemas de gestión empresarial | Inventario, proveedores, IVA y recargo de equivalencia |
| Seguridad y despliegue | Autenticación, protección de datos e instaladores |

### Arquitectura y modelo de datos

Se adoptará un modelo **cliente-servidor centralizado en tres capas** sobre .NET 10, con una biblioteca común (`NucleoCompartido`) compartida por todos los proyectos.

```mermaid
flowchart TB
    T["Tienda<br/>.NET MAUI · Windows"] --> API
    P["Futuros padres<br/>.NET MAUI · Android"] --> API
    I["Invitados<br/>Navegador · QR o código"] --> WEB
    API["ServidorApi · ASP.NET Core<br/>API REST · roles · DTO filtrados por perfil"]
    WEB["WebInvitados<br/>Razor Pages"]
    API --> DB[("PostgreSQL<br/>Base de datos relacional en 3FN")]
    API --> S["Servicios<br/>FCM (push) · QR · PDF"]
```

_`NucleoCompartido`: entidades, DTO, validaciones y lógica fiscal comunes._

- **Entidades principales:** usuarios, listas de nacimiento, artículos, líneas de lista, reservas, proveedores y hojas de pedido.
- **Integraciones externas:** Firebase Cloud Messaging para los avisos push. La generación de QR y de informes PDF se resolverá con librerías.
- **Regla fiscal:**

```text
coste real = precio de compra × (1 + (IVA + recargo) / 100)
beneficio  = PVP − coste real
```

### Metodología

El trabajo será **iterativo e incremental**, en iteraciones de dos semanas durante el desarrollo, con un tablero Kanban en GitHub Projects.

| Fase | Contenido |
|---|---|
| **Análisis** | Requisitos, actores, casos de uso y reglas de negocio |
| **Diseño** | Modelo entidad-relación en 3FN, diagrama de clases, API y prototipos de los tres perfiles |
| **Desarrollo** | Entorno, datos y lógica fiscal; autenticación y API; clientes y web; notificaciones y cierre |
| **Pruebas** | Unitarias y de persistencia con xUnit, de integración e interfaz, y de usabilidad por rol |
| **Despliegue** | Publicación del servidor y la web, e instaladores `.exe` y `.apk` verificados en un equipo limpio |
| **Control de versiones** | Repositorio Git en GitHub, con ramas `main`, `develop` y una por funcionalidad |

---

## 4. Recursos

### Planificación temporal

El proyecto se desarrollará entre el **16/11/2026 y el 07/05/2027**, con defensa del **12 al 14/05/2027**. Hay fases solapadas y se respetan los periodos no lectivos.

```mermaid
gantt
    title Planificación de AppPeques
    dateFormat  YYYY-MM-DD
    axisFormat  %b
    section Fases
    Análisis               :a1, 2026-11-16, 2026-12-17
    Diseño                 :a2, 2026-12-07, 2027-01-15
    Desarrollo iterativo   :a3, 2027-01-15, 2027-03-15
    Pruebas                :a4, 2027-03-22, 2027-04-20
    Despliegue             :a5, 2027-04-26, 2027-04-30
    Documentación          :a6, 2027-01-15, 2027-05-07
    section Hitos
    Anteproyecto           :milestone, m1, 2026-12-04, 0d
    Aprobación             :milestone, m2, 2026-12-17, 0d
    MVP                    :milestone, m3, 2027-03-09, 0d
    Entrega                :milestone, m4, 2027-05-07, 0d
    Defensa                :m5, 2027-05-12, 2027-05-14
```

| Bloque | Peso |
|---|---|
| Análisis y diseño | 29 % |
| Desarrollo | 35 % |
| Pruebas, corrección y contingencia | 13 % |
| Despliegue y documentación | 23 % |

> [!IMPORTANT]
> **Ruta crítica:** casi todas las tareas son críticas; el mayor riesgo está en la API por roles, los clientes multiplataforma y la concurrencia de reservas.

### Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | .NET MAUI (Windows y Android) y ASP.NET Core Razor Pages con HTML y CSS |
| Backend | C# sobre .NET 10 y ASP.NET Core Web API |
| Base de datos | PostgreSQL con Entity Framework Core |
| Librerías y servicios | QuestPDF (informes), QRCoder (códigos QR), Firebase Cloud Messaging (push) y xUnit (pruebas) |

### Entorno de desarrollo

- Ordenador personal con Windows 11 y conexión a Internet.
- Visual Studio y pgAdmin.
- Git y GitHub.
- Figma para los prototipos.
- Emulador y móvil Android.

### Datos de prueba

Un script de carga (_seeder_) generará datos **ficticios**: padres, listas, proveedores, artículos con y sin precio de compra, y reservas en distintos estados. No se usarán datos personales reales.

---

## 5. Presupuesto

### Presupuesto académico

| Escenario | Coste | Detalle |
|---|---|---|
| Durante el curso | **0 €** | Software libre, ediciones gratuitas (licencia Community de QuestPDF y de Visual Studio) y planes sin coste |
| En producción | **80 € – 200 € / año** (estimación) | Servidor VPS, dominio y copias de seguridad |
| Publicación en Google Play | ~25 USD (pago único) | Opcional |

### Alcance esperado

- [ ] **Producto mínimo viable** (objetivos 1 a 7): acceso por roles; listas y artículos; consulta de padres y reserva web; hojas de pedido; cierre con PDF; notificaciones push.
- [ ] **Mejoras previstas** (objetivo 8): aportaciones parciales de varios invitados.
- [ ] **Escalabilidad futura:** sincronización con Shopify, pago en línea (Stripe, Bizum o Redsys), avisos por WhatsApp Business y versión para iOS.

---

## 6. Bibliografía

- [.NET y C#](https://learn.microsoft.com/es-es/dotnet/csharp/): documentación del lenguaje y la plataforma.
- [.NET MAUI](https://learn.microsoft.com/es-es/dotnet/maui/): aplicaciones nativas multiplataforma.
- [ASP.NET Core](https://learn.microsoft.com/es-es/aspnet/core/): Web API y Razor Pages, con HTML y CSS.
- [Entity Framework Core](https://learn.microsoft.com/es-es/ef/core/): acceso a datos y migraciones.
- [PostgreSQL](https://www.postgresql.org/docs/) y [pgAdmin](https://www.pgadmin.org/docs/): gestor de base de datos y su administración.
- [QuestPDF](https://www.questpdf.com/) y [QRCoder](https://github.com/Shane32/QRCoder): informes PDF y códigos QR.
- [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging): notificaciones push.
- [xUnit](https://xunit.net/): pruebas unitarias en .NET.
- [Visual Studio](https://learn.microsoft.com/es-es/visualstudio/) y [Figma](https://help.figma.com/): entorno de desarrollo y prototipado.
- [Git](https://git-scm.com/doc) y [GitHub](https://docs.github.com/es): control de versiones y tablero de tareas.

---

_Juan Antonio Ruiz Ramírez · 2.º DAM · IES Luis Carrillo de Sotomayor · Curso 2026/2027_
