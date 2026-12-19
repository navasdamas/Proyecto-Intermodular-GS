# Anteproyecto · Kinesia App

> **Aplicación multiplataforma de gestión clínica y seguimiento de pacientes para fisioterapia**

| Campo | Datos |
|-------|-------|
| **Alumna** | Lucía Rojano Bujalance |
| **Ciclo** | CFGS Desarrollo de Aplicaciones Multiplataforma (2º DAM) |
| **Centro** | IES Luis Carrillo de Sotomayor (Baena, Córdoba) |
| **Curso** | 2026/2027 |
| **Producto** | Kinesia App |
| **Tutor** | Manuel Navas Damas |

---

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

### Problema

En una consulta pequeña de fisioterapia, las citas se gestionan por teléfono o WhatsApp, la historia clínica se guarda en papel u hojas de cálculo y los cobros se apuntan a mano. Esto provoca:

- Citas perdidas y huecos sin aprovechar en la agenda.
- Información clínica dispersa y difícil de consultar.
- Poco seguimiento del paciente entre sesiones, justo cuando se decide buena parte de su recuperación.

Además, los datos de salud exigen una **protección especial** según el RGPD.

### Solución propuesta

**Kinesia App** será una aplicación multiplataforma (Android, iPhone, Windows y tablet) para la clínica de fisioterapia Kinesia App de Baena (Córdoba). Reunirá en un mismo sistema:

- La **agenda de citas**, con lista de espera y control de asistencia.
- Los **cobros y bonos** de sesiones.
- La **historia clínica digital**.
- El **seguimiento del paciente**, que registrará su dolor y si ha hecho los ejercicios.

Los requisitos se han obtenido con un cuestionario respondido por el fisioterapeuta de la clínica.

### Aplicaciones similares

| Aplicación | Qué hace | Relación con Kinesia App |
|------------|----------|--------------------------|
| [Doctoralia](https://www.doctoralia.es/) | Reserva de citas médicas | Solo cubre la agenda |
| [Clinic Cloud](https://clinic-cloud.com/) | Gestión de clínicas | Software genérico, no pensado para el seguimiento del paciente en casa |
| PROET | Programas de ejercicios del Colegio de Fisioterapeutas | La clínica ya la usa: Kinesia App **no la sustituye**, guarda el enlace al programa de cada paciente |

Kinesia App añadirá lo que PROET no hace: el **registro del dolor y del cumplimiento de los ejercicios**, con aviso al fisioterapeuta si el dolor llega a 8 sobre 10.

### Actores

| Perfil | Funciones principales |
|--------|-----------------------|
| **Administración** | Gestiona agenda, cobros, bonos y usuarios |
| **Fisioterapeuta** | Lleva la historia clínica, los informes y el seguimiento |
| **Paciente** | Se registra, pide y cancela citas, sube sus pruebas médicas y registra su evolución |

> En los pacientes menores de edad, la cuenta la gestionará su **tutor legal**.

---

## 2. Objetivos

### Objetivo general

Desarrollar una **aplicación multiplataforma en .NET MAUI**, con una API en **ASP.NET Core** y base de datos **PostgreSQL**, que permita a una clínica de fisioterapia gestionar su agenda, cobros, bonos e historia clínica, y a sus pacientes pedir cita y registrar su evolución, con protección de los datos de salud.

### Objetivos específicos

1. Implementar el **registro, inicio de sesión y gestión de perfiles** (administración, fisioterapeuta, paciente y tutor de un menor), con segundo factor para el personal clínico.
2. Desarrollar la **agenda de citas**: horario de mañana y tarde, reservas hasta 2 horas antes con un máximo de 3 citas pendientes, confirmación por la clínica, cancelación con 24 horas, cambios de cita y registro de asistencia.
3. Gestionar **cobros, bonos y justificantes** (efectivo, tarjeta o Bizum), con descuento automático de la sesión del bono, registro de ingresos e informe mensual.
4. Gestionar la **ficha del paciente** (DNI, contacto, profesión y origen: privado, médico o mutua) y la firma de **consentimientos** en la tablet del mostrador.
5. Desarrollar la **historia clínica**: valoración inicial, notas SOAP sin borrado y con adendas, pruebas adjuntas e informes de evolución y alta compartidos con el paciente.
6. Permitir al paciente registrar su **dolor (escala EVA)** y los ejercicios hechos, con el enlace a su programa de PROET, gráficas de evolución y aviso al fisioterapeuta si el dolor es de 8 o más.
7. Enviar **recordatorios por correo** 24 horas antes de cada cita. *(MEJORA)*
8. Añadir **lista de espera** con aviso automático y **recordatorios por WhatsApp**. *(MEJORA)*

### Requisitos no funcionales

- **Seguridad:** contraseñas cifradas con hash, sesiones con tokens JWT, segundo factor para el personal clínico y permisos por perfil comprobados siempre en la API, nunca solo en la app.
- **Protección de datos:** cumplimiento del RGPD y la LOPDGDD para datos de salud, servidor en la UE, adjuntos sin enlaces públicos y conservación de la historia clínica según la Ley 41/2002 (mínimo 5 años). El paciente solo verá sus datos personales y lo que el fisioterapeuta le comparta.
- **Usabilidad y accesibilidad:** pantallas adaptadas a móvil, tablet y ordenador; pautas WCAG 2.1 básicas (contraste y letra grande para pacientes mayores); todo en español.
- **Rendimiento:** respuesta inferior a 2 segundos en las pantallas habituales, con un volumen previsto de unos cientos de pacientes.
- **Mantenibilidad:** todo en C#, con una biblioteca de clases de modelos compartida por la app y la API, control de versiones y pruebas automáticas.

---

## 3. Marco teórico-metodológico

### Disciplinas involucradas

| Módulo / área | Aplicación en el proyecto |
|---------------|---------------------------|
| Programación multimedia y dispositivos móviles | App .NET MAUI para Android, iPhone, Windows y tablet |
| Desarrollo de interfaces | Pantallas en XAML, componentes reutilizables en bibliotecas de clases, estilos y recursos |
| Acceso a datos | Base de datos PostgreSQL con Entity Framework Core y migraciones |
| Programación de servicios y procesos | API REST en ASP.NET Core y servicio en segundo plano para los recordatorios |
| Sistemas de gestión empresarial | Cobros, bonos, registro de ingresos e informes |
| Seguridad informática | Autenticación, roles, segundo factor y cifrado de datos sensibles |
| Dominio sanitario | Historia clínica SOAP, consentimiento informado y escala EVA del dolor |

### Arquitectura

Arquitectura **cliente-servidor en tres capas**, toda en C#. La app MAUI solo mostrará datos y los pedirá a la API; la API comprobará permisos, aplicará las reglas (reservas, bonos, conservación) y será la única que acceda a la base de datos.

```mermaid
flowchart LR
    subgraph Cliente["App .NET MAUI (C# · XAML)"]
        A1[Android · iPhone]
        A2[Windows - clínica]
        A3[Tablet - mostrador]
    end
    subgraph Servidor["API ASP.NET Core (C#) · servidor en la UE"]
        B1[Acceso, roles y 2.º factor]
        B2[Controladores REST]
        B3[Servicio de recordatorios]
        B4[Archivos adjuntos]
    end
    DB[(PostgreSQL<br/>Entity Framework Core)]
    subgraph Externos
        C1[Correo - avisos]
        C2[PROET - enlace]
        C3[WhatsApp - mejora]
    end
    Cliente -- "HTTPS · JWT" --> Servidor
    Servidor --> DB
    Servidor --> Externos
```

Estructura prevista de la solución en Visual Studio:

```text
Kinesia.sln
├── Kinesia.App/        → app .NET MAUI (vistas XAML)
├── Kinesia.Api/        → API REST en ASP.NET Core
├── Kinesia.Modelos/    → biblioteca de clases compartida (entidades)
└── Kinesia.Pruebas/    → pruebas unitarias con xUnit
```

### Modelo de datos

**Entidades principales:** usuario y perfil, paciente y tutor, origen de derivación, consentimiento, cita, horario y bloqueo, asistencia, lista de espera, cobro, bono y justificante, valoración, nota SOAP y adenda, adjunto, informe, registro de dolor y ejercicios, y enlace a PROET.

**Integraciones externas:**

- Correo para los recordatorios (cuenta de pruebas durante el curso).
- Enlace a los programas de PROET.
- WhatsApp Business *(MEJORA)*.

### Metodología

1. **Análisis:** requisitos obtenidos con un cuestionario de 75 preguntas respondido por el fisioterapeuta de la clínica, y casos de uso por perfil.
2. **Diseño:** modelo de datos, arquitectura y prototipos de pantallas con la identidad de la marca.
3. **Desarrollo iterativo:** incrementos de dos semanas en el orden de prioridad de la clínica (acceso, agenda, cobros, pacientes, historia clínica y seguimiento), cada uno guiado por una especificación escrita. Tareas en un tablero de GitHub Projects.
4. **Pruebas:** xUnit para la lógica de la API (reservas, bonos y permisos), pruebas de la API con Swagger y pruebas de uso con un usuario de cada perfil.
5. **Despliegue:** API y base de datos en un servidor de la UE con Docker; app Android e instalador de Windows generados desde Visual Studio.

**Control de versiones:** repositorio privado en GitHub, rama `main` estable y una rama por funcionalidad que se fusionará tras pasar las pruebas.

---

## 4. Recursos

### Planificación temporal

Duración: del **11/11/2026 al 07/05/2027**, 108 días laborables según el diagrama de Gantt del proyecto.

| Fase | Fechas | Días | Peso |
|------|--------|-----:|-----:|
| Análisis y diseño (incluye el anteproyecto) | 11/11 – 18/12 | 26 | 24 % |
| Desarrollo | 21/12 – 05/04 | 58 | 54 % |
| Pruebas y corrección | 06/04 – 21/04 | 12 | 11 % |
| Despliegue y documentación | 22/04 – 07/05 | 12 | 11 % |

**Hitos:**

- [x] Entrega del anteproyecto: 04/12/2026
- [ ] Entrega intermedia: 18/02/2027
- [ ] Entrega final: 07/05/2027

### Tecnologías

| Capa | Tecnología |
|------|------------|
| Lenguaje | C# en toda la aplicación |
| App | .NET MAUI con XAML (Android, iOS y Windows) |
| Servidor | ASP.NET Core Web API, con autenticación JWT |
| Base de datos | PostgreSQL con Entity Framework Core |
| Pruebas | xUnit y Swagger |
| Apoyo | Python para generar los datos ficticios de prueba |

### Entorno de desarrollo

- Visual Studio 2022 Community con la carga de trabajo .NET MAUI y emulador Android.
- Docker Desktop para ejecutar PostgreSQL en local, y pgAdmin para consultarlo.
- Git y GitHub para el control de versiones.
- Asistentes de programación con IA (Claude Code y Codex), siempre con revisión de la alumna.

### Datos de prueba

Se usarán **solo datos ficticios**, generados con un script de Python: pacientes inventados, citas, cobros, bonos, notas clínicas y registros de dolor. Los avisos se probarán con una cuenta de correo creada solo para el proyecto. **No se tratarán datos reales de pacientes durante el curso.**

---

## 5. Presupuesto

### Coste académico: 0 €

Visual Studio Community, PostgreSQL y Docker son gratuitos y todo se ejecutará en local.

### Coste de una puesta en producción real: entre 150 € y 500 € al año

| Concepto | Coste estimado |
|----------|----------------|
| Servidor en la UE para la API y la base de datos | 8 – 15 €/mes |
| Dominio | 10 – 15 €/año |
| Correo para los avisos | 0 – 15 €/mes |
| Publicación en Google Play | 25 $ (un solo pago) |
| Publicación en la App Store | 99 $/año |
| WhatsApp Business *(MEJORA)* | Por mensaje enviado |

---

## 6. Alcance esperado

### Producto mínimo viable (por prioridad de la clínica)

- Registro, inicio de sesión y perfiles *(obj. 1)*.
- Agenda con confirmación, cancelación, cambios de cita y asistencia *(obj. 2)*.
- Cobros, bonos, justificantes e informe mensual *(obj. 3)*.
- Ficha del paciente y consentimientos *(obj. 4)*.
- Historia clínica, adjuntos e informes *(obj. 5)*.
- Registro del dolor y de los ejercicios, con gráficas y aviso *(obj. 6)*.

### Mejoras previstas

- Recordatorios por correo *(obj. 7)*.
- Lista de espera automática y recordatorios por WhatsApp *(obj. 8)*.

### Escalabilidad futura

- Varios fisioterapeutas con derivación de pacientes entre ellos.
- Mutuas y aseguradoras, sesiones en grupo y a domicilio.
- Pago online y sincronización con Google Calendar.

---

## 7. Bibliografía

- [C#](https://learn.microsoft.com/es-es/dotnet/csharp/) — guía del lenguaje.
- [.NET MAUI](https://learn.microsoft.com/es-es/dotnet/maui/) — documentación oficial.
- [ASP.NET Core](https://learn.microsoft.com/es-es/aspnet/core/web-api/) — creación de API web.
- [Entity Framework Core](https://learn.microsoft.com/es-es/ef/core/) — acceso a datos y migraciones.
- [Npgsql](https://www.npgsql.org/efcore/) — proveedor de PostgreSQL para EF Core.
- [PostgreSQL](https://www.postgresql.org/docs/) — documentación oficial.
- [xUnit](https://xunit.net/) — pruebas unitarias en .NET.
- [Swagger](https://learn.microsoft.com/es-es/aspnet/core/tutorials/getting-started-with-swashbuckle) — documentación y prueba de la API.
- [Visual Studio 2022](https://learn.microsoft.com/es-es/visualstudio/) — entorno de desarrollo.
- [Docker](https://docs.docker.com/) — contenedores para el entorno local.
- [Git y GitHub](https://docs.github.com/) — control de versiones y GitHub Projects.
- [Python](https://docs.python.org/es/3/) — script de datos de prueba.
- [RGPD](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — Reglamento (UE) 2016/679 de protección de datos.
- [WCAG 2.1](https://www.w3.org/TR/WCAG21/) — pautas de accesibilidad del W3C.
