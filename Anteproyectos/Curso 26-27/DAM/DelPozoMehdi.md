# Auditor Red: Herramienta de Escritorio para la Auditoría de Redes Locales

**Alumno:** Mehdi Del Pozo  
**Ciclo:** 2º de Desarrollo de Aplicaciones Multiplataforma (DAM)  
**Curso:** 2026/2027

---

## 1. Introducción

Hoy en día, en casi cualquier casa, instituto o pequeña empresa hay muchos dispositivos conectados a la red. El problema es que muchas veces no se sabe qué equipos hay conectados, qué puertos tienen abiertos o si alguno tiene fallos de seguridad. Esto afecta sobre todo a quien se encarga de la red y no tiene herramientas profesionales.

**Auditor Red** será una aplicación de escritorio para Windows que ayudará a resolver este problema. Permitirá:

- Buscar los equipos de una red local
- Ver sus puertos y servicios
- Guardar un historial de los escaneos
- Consultar las vulnerabilidades conocidas (CVE) de lo que se encuentre

Ya existen programas parecidos, como _Zenmap_, _Angry IP Scanner_ o _Fing_.

Tendrá dos tipos de usuario: el **Administrador** y el **Técnico**. El Administrador podrá gestionar los usuarios y la base de datos, mientras que el Técnico solo podrá ejecutar escaneos y consultar resultados.

---

## 2. Objetivos

### 2.1 Objetivo General

Desarrollar una aplicación de escritorio que permita a administradores y técnicos escanear una red local, ver los equipos conectados y detectar posibles vulnerabilidades.

### 2.2 Objetivos Específicos

1. Implementar un inicio de sesión con roles: Administrador y Técnico.
2. Calcular el rango de IP a partir de la máscara y buscar los equipos activos con pings en paralelo.
3. Integrar **Nmap** para analizar puertos y servicios, leyendo sus resultados en XML. Ejecutándolo nativamente desde la aplicación mediante un servicio local con elevación de permisos.
4. Guardar un historial de escaneos en una base de datos centralizada (**Aiven**) y permitir consultarlo.
5. Consultar las vulnerabilidades (CVE) de los servicios mediante un flujo de **n8n**.
6. Permitir al Administrador gestionar los usuarios y la base de datos, mientras que el Técnico solo podrá ejecutar escaneos y consultar resultados.
7. Crear un panel de monitoreo en tiempo real de los equipos (*Mejora*).

---

## 3. Requisitos No Funcionales

- **Seguridad:** contraseñas cifradas con hash, permisos según el rol, consultas parametrizadas y validación de las IP que se escriban.
- **Usabilidad:** pantallas claras que se adapten al tamaño de la ventana.
- **Rendimiento:** la aplicación no se quedará bloqueada mientras escanea.
- **Mantenimiento:** código separado por capas (MVVM) y guardado en Git.

---

## 4. Marco Teórico-Metodológico

### 4.1 Disciplinas Involucradas

- **Desarrollo de interfaces:** las pantallas de la aplicación con .NET MAUI.
- **Programación de servicios y procesos:** pings en paralelo y ejecución de Nmap desde C#.
- **Acceso a datos:** guardar usuarios y escaneos en BBDD centralizada (Aiven).
- **Redes:** direcciones IP, máscaras, puertos y protocolos.
- **Seguridad informática:** control de acceso y vulnerabilidades.

### 4.2 Arquitectura y Modelo de Datos

Será una aplicación de escritorio con el patrón **MVVM**, separada en tres partes:

- **Vistas:** .NET MAUI
- **Lógica:** escaneo y Nmap
- **Datos:** MySQL en la nube

**Entidades principales:**

| Entidad | Descripción |
|---------|-------------|
| Usuario | Cuenta de acceso con rol asignado |
| Rol | Administrador o Técnico |
| Escaneo | Registro de un escaneo realizado |
| Equipo | Dispositivo detectado en la red |
| Servicio | Puerto abierto con su protocolo |
| Vulnerabilidad | CVE asociada a un servicio |

**Integraciones:**

- Nmap instalado en el equipo
- Webhook de n8n que consultará la API de la NVD para obtener los CVE

### 4.3 Metodología

| Fase | Descripción |
|------|-------------|
| **Análisis** | Requisitos, casos de uso y pruebas de Nmap a mano |
| **Diseño** | Bocetos de las pantallas, diagrama de clases y base de datos |
| **Desarrollo iterativo** | Por partes (login, búsqueda de equipos, Nmap, historial, n8n y, si da tiempo, monitoreo), con un tablero Trello |
| **Pruebas** | Unitarias con xUnit, pruebas en máquinas virtuales y de uso con cada rol |
| **Despliegue** | Publicación de la aplicación para Windows y n8n en un contenedor Docker |
| **Control de versiones** | Git y GitHub, con las ramas `main`, `develop` y una por funcionalidad |

---

## 5. Tecnologías

| Tecnología | Versión / Herramienta | Propósito |
|------------|----------------------|-----------|
| **.NET MAUI** | .NET 8+ | Framework frontend (XAML) |
| **C#** | C# 12 | Lógica de la aplicación |
| **MySQL** | MySQL 8.0 | Base de datos centralizada (Aiven) |
| **Nmap** | Última estable | Escaneo de puertos y servicios |
| **n8n** | Self-hosted | Automatización de consultas CVE |
| **xUnit** | xUnit.NET | Pruebas unitarias |
| **Git / GitHub** | — | Control de versiones |
| **Docker** | Docker Desktop | Contenedor n8n |
| **VirtualBox** | VirtualBox 7 | Máquinas virtuales de prueba |
| **JetBrains Rider** | Rider 2026.x | Entorno de desarrollo |

---

## 6. Planificación Temporal

| Fase | Porcentaje | Fechas |
|------|------------|--------|
| **Análisis y diseño** | 23 % | 16/11/2026 – 21/12/2026 |
| **Desarrollo** | 51 % | 22/12/2026 – 10/03/2027 |
| **Pruebas y correcciones** | 13 % | 11/03/2027 – 31/03/2027 |
| **Despliegue y documentación** | 13 % | 01/04/2027 – 20/04/2027 |
| **Entrega y defensa** | — | Fin de ciclo |

---

## 7. Presupuesto

### 7.1 Presupuesto Académico

Sin coste durante el curso, porque se usará el PC propio y herramientas gratuitas.

### 7.2 Presupuesto de Puesta en Producción

En una puesta en producción real habría que pagar:

- **Servidor para n8n:** 60–150 €/año
- **Dominio:** 10–20 €/año
- **Certificado para firmar la aplicación:** hasta 380 €/año

**Total aproximado:** entre **70 €** y **550 €** al año.

---

## 8. Alcance Esperado

### Producto Mínimo Viable (MVP)

- Login con roles de Administrador y Técnico
- Búsqueda de equipos en la red
- Análisis de puertos y servicios con Nmap
- Historial de escaneos
- Consulta de vulnerabilidades con n8n
- Gestión de usuarios y configuración

### Mejoras Previstas

- Panel de monitoreo en tiempo real (*Mejora*)
- Si se complica, se simplificará.

### Escalabilidad Futura

- Informes en PDF
- Escaneos programados
- Avisos de equipos nuevos
- Versión para Android

---

## 9. Entorno de Desarrollo

- **PC:** PC con Linux y conexión a internet
- **IDE:** JetBrains Rider
- **Control de versiones:** Git y GitHub
- **Contenedores:** Docker
- **Virtualización:** VirtualBox
- La aplicación se compilará y probará en una máquina virtual Windows.

### Datos de Prueba

Máquinas virtuales Linux y Windows en una red aislada, con distintos puertos abiertos, y usuarios inventados (posibilidad de usar máquinas de _Metasploitable_).

---

## 10. Bibliografía

- [.NET MAUI y C#](https://learn.microsoft.com/es-es/dotnet/maui/) → Documentación oficial del framework y del lenguaje
- [JetBrains Rider](https://www.jetbrains.com/rider/) → Guía para desarrollar con MAUI en Rider
- [Nmap](https://nmap.org/book/) → Manual del escáner de puertos
- [n8n](https://docs.n8n.io/) → Documentación de flujos y webhooks
- [Docker](https://docs.docker.com/) → Documentación de contenedores
- [API de la NVD](https://nvd.nist.gov/) → Consulta de vulnerabilidades CVE
- [xUnit](https://xunit.net/) → Pruebas unitarias en .NET
- [Git y GitHub](https://docs.github.com/) → Control de versiones y tablero de tareas
- [VirtualBox](https://www.virtualbox.org/) → Máquinas virtuales para las pruebas

---

**Autor:** Mehdi Del Pozo  
**Curso:** DAM - 2º - 2026/2027