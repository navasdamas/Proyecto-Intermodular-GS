# ANTEPROYECTO DE APLICACIÓN MÓVIL Y BACKEND

## Patitas al día
**Plataforma integral para clínicas veterinarias y propietarios: App Android sincronizada con Odoo y PostgreSQL**

| Campo | Información |
| :--- | :--- |
| **Autor/Alumno** | Abner David Carpio Villarroel |
| **Ciclo Formativo / Titulación** | CFGS Desarrollo de Aplicaciones Multiplataforma (DAM) |
| **Centro Educativo** | IES Luis Carrillo de Sotomayor |
| **Fecha de presentación** | 04/12/2026 |

---

## ÍNDICE DE CONTENIDOS

1. [Resumen ejecutivo](#1-resumen-ejecutivo)
2. [Contexto y justificación](#2-contexto-y-justificación)
   * 2.1. [Problemática y necesidad real](#21-problemática-y-necesidad-real)
   * 2.2. [Orientación comercial y diferenciación](#22-orientación-comercial-y-diferenciación)
3. [Objetivos del proyecto](#3-objetivos-del-proyecto)
   * 3.1. [Objetivo general](#31-objetivo-general)
   * 3.2. [Objetivos específicos](#32-objetivos-específicos)
4. [Alcance y limitaciones](#4-alcance-y-limitaciones)
5. [Actores, roles y requisitos del sistema](#5-actores-roles-y-requisitos-del-sistema)
   * 5.1. [Actores y matriz de roles de usuario](#51-actores-y-matriz-de-roles-de-usuario)
   * 5.2. [Requisitos funcionales](#52-requisitos-funcionales)
   * 5.3. [Requisitos no funcionales](#53-requisitos-no-funcionales)
6. [Metodología y planificación preliminar](#6-metodología-y-planificación-preliminar)
   * 6.1. [Fases de desarrollo y control de versiones](#61-fases-de-desarrollo-y-control-de-versiones)
   * 6.2. [Planificación temporal](#62-planificación-temporal)
7. [Diseño técnico y arquitectura](#7-diseño-técnico-y-arquitectura)
   * 7.1. [Arquitectura cliente-servidor y disciplinas involucradas](#71-arquitectura-cliente-servidor-y-disciplinas-involucradas)
   * 7.2. [Stack tecnológico y entorno de desarrollo](#72-stack-tecnológico-y-entorno-de-desarrollo)
   * 7.3. [Diseño de la interfaz de usuario (UI/UX)](#73-diseño-de-la-interfaz-de-usuario-uiux)
   * 7.4. [Modelo de datos relacional en Odoo (PostgreSQL)](#74-modelo-de-datos-relacional-en-odoo-postgresql)
   * 7.5. [Seguridad, permisos y privacidad](#75-seguridad-permisos-y-privacidad)
8. [Plan de pruebas y datos de prueba](#8-plan-de-pruebas-y-datos-de-prueba)
9. [Recursos, presupuesto y entregables](#9-recursos-presupuesto-y-entregables)
   * 9.1. [Recursos humanos y materiales](#91-recursos-humanos-y-materiales)
   * 9.2. [Estimación presupuestaria](#92-estimación-presupuestaria)
   * 9.3. [Entregables del proyecto](#93-entregables-del-proyecto)
10. [Análisis de riesgos](#10-análisis-de-riesgos)
11. [Posibles mejoras y trabajos futuros](#11-posibles-mejoras-y-trabajos-futuros)
12. [Bibliografía y referencias técnicas](#12-bibliografía-y-referencias-técnicas)

---

## 1. Resumen ejecutivo

**Patitas al día** evoluciona de una aplicación estrictamente local a una plataforma integral cliente-servidor orientada a clínicas veterinarias y propietarios de mascotas. La solución combina una aplicación móvil nativa en Android (desarrollada con Kotlin, Jetpack Compose y Material 3) con un backend centralizado basado en Odoo sobre PostgreSQL, conectado mediante una API REST.

El sistema permite a las clínicas veterinarias gestionar los historiales clínicos, citas, vacunas y clientes desde el panel web de Odoo, mientras que los propietarios disponen en su teléfono Android de acceso sincronizado en tiempo real (con soporte de consulta local/offline) a las fichas de sus mascotas, recordatorios persistentes y recuerdos multimedia (fotografías, vídeos y notas de voz).

---

## 2. Contexto y justificación

### 2.1. Problemática y necesidad real
En el ámbito veterinario, la comunicación entre clínicas y propietarios suele depender de cartillas físicas en papel, llamadas telefónicas y recordatorios manuales. Esto provoca que los clientes olviden fechas de vacunación o revisiones, pierdan el historial de peso o medicaciones, y no dispongan de una herramienta unificada donde consultar la evolución médica de sus animales ni guardar recuerdos cotidianos. Por su parte, las clínicas carecen de una extensión móvil sencilla para fidelizar a sus clientes y sincronizar automáticamente sus registros.

### 2.2. Orientación comercial y diferenciación
A diferencia de una aplicación aislada para un único usuario local —cuyo alcance comercial es limitado—, orientar **Patitas al día** a clínicas veterinarias multiplica su utilidad real y su proyección comercial. Al integrar Odoo como ERP/backend centralizado sobre PostgreSQL, la clínica puede dar de alta clientes y mascotas, registrar actos clínicos y vacunas desde su ordenador, y reflejarlos al instante en la app Android del propietario mediante una API REST segura.

---

## 3. Objetivos del proyecto

### 3.1. Objetivo general
Desarrollar una plataforma cliente-servidor para clínicas veterinarias compuesta por una aplicación móvil nativa en Android y un backend en Odoo sobre PostgreSQL conectado vía API REST, permitiendo gestionar diferentes roles de usuario, historiales sanitarios, vacunas, recordatorios y recuerdos multimedia de las mascotas.

### 3.2. Objetivos específicos
1. **Implementar autenticación y gestión de roles de usuario:** Diferenciar permisos y vistas entre Administrador de clínica, Veterinario y Cliente/Propietario.
2. **Diseñar e implementar un módulo personalizado en Odoo con base de datos relacional PostgreSQL:** Modelar y relacionar las entidades principales (Clientes/Propietarios, Mascotas, Cuidados, Vacunas y Citas/Recordatorios).
3. **Exponer una API REST para sincronización con Android:** Desarrollar endpoints seguros en Odoo para autenticación, consulta y actualización de mascotas, cuidados, vacunas y citas desde la aplicación móvil.
4. **Gestionar perfiles múltiples de mascotas y su historial sanitario:** Permitir visualizar y mantener fichas separadas con datos básicos, cálculo automático de edad, alimentación, vacunas, citas veterinarias y peso.
5. **Programar recordatorios locales persistentes:** Sincronizar avisos de vacunas y citas con alarmas nativas de Android capaces de persistir tras el reinicio del dispositivo.
6. **Integrar captura y almacenamiento multimedia:** Permitir adjuntar fotografías (cámara o galería), vídeos y notas de voz asociadas a cada mascota en la app Android.
7. **Ofrecer una pantalla de inicio informativa y configuración visual:** Mostrar resumen de la mascota activa, estadísticas de cuidados, próximos recordatorios, consejos diarios y selector persistente de tema claro/oscuro.

---

## 4. Alcance y limitaciones

| Alcance del proyecto (MVP) | Limitaciones y exclusiones actuales |
| :--- | :--- |
| • Backend en Odoo con base de datos relacional PostgreSQL y modelos de Mascota, Cuidados y Vacunas. | • Sin pasarela de pagos online ni facturación electrónica integrada desde la app móvil en la primera fase. |
| • API REST para comunicación y sincronización bidireccional con la app Android. | • Sin sistema de mensajería instantánea/chat en tiempo real entre cliente y veterinario. |
| • Gestión de 3 roles: Administrador, Veterinario y Cliente/Propietario. | • Sin exportación automática de informes médicos en PDF ni módulos de inteligencia artificial en esta entrega. |
| • App Android con perfiles múltiples de mascotas, cálculo de edad e historial categorizado. | • Sin sincronización de archivos pesados (vídeos largos) en la nube si no se amplía la capacidad del servidor. |
| • Recordatorios locales persistentes mediante `AlarmManager` y `BroadcastReceivers`. | |
| • Captura/reproducción multimedia (fotos, vídeos, notas de voz) y tema claro/oscuro. | |

---

## 5. Actores, roles y requisitos del sistema

### 5.1. Actores y matriz de roles de usuario
El sistema implementa un control de acceso basado en roles (RBAC) gestionado desde Odoo y reflejado en la aplicación móvil:

| Rol/Actor | Plataforma | Permisos y acciones principales |
| :--- | :--- | :--- |
| **Administrador de clínica** | Odoo (Web) | Gestiona usuarios, roles, veterinarios, clientes, catálogo de vacunas y supervisión global de la base de datos. |
| **Veterinario** | Odoo (Web) / App | Alta y edición de mascotas de clientes, registro de vacunas oficiales, citas veterinarias, diagnósticos y seguimiento de peso. |
| **Cliente / Propietario** | App Android | Consulta sus mascotas, vacunas oficiales y citas sincronizadas; añade cuidados cotidianos (alimentación, notas), recordatorios y recuerdos multimedia. |

### 5.2. Requisitos funcionales

| Código | Módulo | Descripción del requisito |
| :--- | :--- | :--- |
| **RF-01** | Autenticación y roles | Inicio de sesión seguro contra Odoo y control de acceso por rol (Administrador, Veterinario y Cliente). |
| **RF-02** | Gestión de mascotas | Crear, editar y consultar fichas (nombre, especie, raza, fecha de nacimiento, peso, notas, foto) con cálculo automático de edad. |
| **RF-03** | Cuidados y vacunas | Registrar, filtrar, editar y eliminar eventos de alimentación, vacunas oficiales, citas veterinarias, peso y notas. |
| **RF-04** | Sincronización API REST | Sincronizar los datos de mascotas, cuidados y vacunas entre la base de datos PostgreSQL de Odoo y la app Android. |
| **RF-05** | Recordatorios | Programar notificaciones locales por fecha y hora, cancelándolas al editar/borrar y restaurándolas tras reiniciar el teléfono. |
| **RF-06** | Gestión multimedia | Importar imágenes de galería, capturar fotos con cámara, reproducir vídeos, grabar/reproducir notas de voz y ampliar imágenes. |
| **RF-07** | Inicio, perfil y ajustes | Mostrar mascota activa, contadores, próximos avisos, consejo diario, datos del propietario y tema claro/oscuro persistente. |

### 5.3. Requisitos no funcionales
* **RNF-01 (Seguridad y control de acceso):** Autenticación segura mediante API REST (tokens/sesiones), contraseñas cifradas en Odoo y aislamiento de datos según rol (un cliente solo accede a sus propias mascotas).
* **RNF-02 (Integridad relacional):** Uso de PostgreSQL a través del ORM de Odoo para garantizar consistencia referencial entre propietarios, mascotas, cuidados y vacunas.
* **RNF-03 (Compatibilidad):** App Android compilada sobre Android SDK 37 con soporte desde Android 13 (Minimum SDK 33).
* **RNF-04 (Usabilidad):** Interfaz en Material Design 3 con Jetpack Compose, navegación inferior clara y modo claro/oscuro.
* **RNF-05 (Fiabilidad):** Caché local en Android para consulta básica sin conexión y persistencia de alarmas tras el reinicio del dispositivo.

---

## 6. Metodología y planificación preliminar

### 6.1. Fases de desarrollo y control de versiones
1. **Análisis:** Levantamiento de requisitos de la clínica y propietarios, definición de roles (Admin, Veterinario, Cliente) y casos de uso.
2. **Diseño:** Modelado entidad-relación en PostgreSQL para el módulo de Odoo, especificación de endpoints REST y diseño visual en Material 3.
3. **Desarrollo iterativo:** Creación del módulo Odoo (modelos y seguridad), exposición de API REST y adaptación de la app Android para consumir y sincronizar los datos.
4. **Pruebas y validación:** Pruebas unitarias en Kotlin, pruebas de endpoints REST, validación de permisos por rol e integridad en PostgreSQL.
5. **Despliegue y documentación:** Despliegue del servidor Odoo/PostgreSQL, generación del APK Android y redacción de la memoria técnica.

> **Control de versiones:** Repositorio Git para gestionar el código del módulo Odoo y de la aplicación Android.

### 6.2. Planificación temporal

| Fase del proyecto | Peso estimado | Duración estimada |
| :--- | :---: | :---: |
| Análisis y diseño (incluye modelo relacional) | 20% | 15 días |
| Desarrollo iterativo (Odoo + API REST + Android) | 60% | 28 días |
| Pruebas y corrección | 10% | 5 días |
| Despliegue y documentación | 10% | 4 días |

---

## 7. Diseño técnico y arquitectura

### 7.1. Arquitectura cliente-servidor y disciplinas involucradas
El sistema adopta una arquitectura cliente-servidor desacoplada con tres capas principales:
* **Capa cliente (App Android):** Interfaz declarativa desarrollada con Kotlin, Jetpack Compose y Material 3. Incluye caché local (`SharedPreferences` / almacenamiento privado multimedia) para consultas rápidas y funcionamiento básico sin conexión.
* **Capa de servidor y lógica de negocio (Odoo):** Backend ERP desarrollado en Python/XML con un módulo personalizado que gestiona usuarios, roles, seguridad y expone una API REST en formato JSON para la sincronización con Android.
* **Capa de datos (PostgreSQL):** Sistema gestor de bases de datos relacional administrado mediante el ORM de Odoo, garantizando integridad referencial, consultas eficientes y copias de seguridad centralizadas.

**Disciplinas involucradas:** Desarrollo móvil nativo (Android), desarrollo backend/ERP (Odoo), bases de datos relacionales (PostgreSQL), diseño de APIs REST, diseño de interfaces (UI/UX), seguridad y control de roles (RBAC), multimedia y testing.

### 7.2. Stack tecnológico y entorno de desarrollo

| Capa / Ámbito | Tecnologías y versiones |
| :--- | :--- |
| **Frontend móvil (Android)** | Kotlin 2.2.10, Jetpack Compose, Material Design 3, Android SDK (Compile 37 / Min 33) |
| **Backend/ERP** | Odoo (módulo personalizado en Python y XML) con controladores API REST |
| **Base de datos relacional** | PostgreSQL (gestionada mediante el ORM de Odoo) |
| **Comunicación** | API REST sobre HTTP/HTTPS con intercambio de datos en JSON |
| **Multimedia y alarmas** | Android `MediaRecorder`, `MediaPlayer`, `AlarmManager` y `NotificationCompat` |
| **Testing y compilación** | JUnit, AndroidX Test, Java 11, Android Gradle Plugin (AGP) 9.5.3 |
| **Entorno de desarrollo** | Android Studio, entorno local/contenedor para Odoo y PostgreSQL |

### 7.3. Diseño de la interfaz de usuario (UI/UX)
La aplicación móvil mantiene una navegación inferior intuitiva de cinco apartados:

| Sección | Contenido y función principal |
| :--- | :--- |
| **1. Inicio** | Perfil de la mascota activa, resumen de comidas/vacunas/fotos, próximos recordatorios, consejo diario y estado de sincronización. |
| **2. Cuidados** | Historial sincronizado de cuidados y vacunas con filtros por categoría, edición y creación rápida. |
| **3. Recuerdos** | Galería multimedia privada con visor ampliado de fotos, reproductor de vídeos y notas de voz. |
| **4. Ficha** | Datos de cada mascota, perfil del propietario autenticado e información de la clínica veterinaria. |
| **5. Configuración** | Selector de tema claro/oscuro, gestión de sesión de usuario y sincronización manual/automática. |

### 7.4. Modelo de datos relacional en Odoo (PostgreSQL)
El núcleo de la base de datos relacional se define mediante modelos personalizados en Odoo vinculados entre sí mediante claves foráneas (`Many2one` / `One2many`):
* **Propietario / Usuario (`res.partner` / `res.users`):** Datos de contacto, credenciales y rol asignado (Admin, Veterinario o Cliente). Un propietario puede tener asociadas una o varias mascotas.
* **Mascota (`patitas.mascota`):** Identificador único, nombre, especie, raza, fecha de nacimiento, peso actual, notas, fotografía y relación `Many2one` con su propietario.
* **Cuidados (`patitas.cuidado`):** Identificador, tipo de cuidado (alimentación, cita veterinaria, peso, nota), título, descripción, fecha, peso opcional, recordatorio y relación `Many2one` con la mascota.
* **Vacunas (`patitas.vacuna`):** Identificador, nombre de la vacuna, lote/fabricante, fecha de administración, próxima dosis (recordatorio), observaciones, veterinario responsable y relación `Many2one` con la mascota.

### 7.5. Seguridad, permisos y privacidad
* **Permisos Android:** Notificaciones (`POST_NOTIFICATIONS`), grabación de audio (`RECORD_AUDIO`), arranque del sistema (`RECEIVE_BOOT_COMPLETED`) e Internet (`INTERNET`) para la API REST.
* **Seguridad en backend:** Reglas de registro (*Record Rules*) y listas de control de acceso (ACL) en Odoo para garantizar que cada cliente solo pueda leer/editar sus propias mascotas y que solo el personal veterinario valide vacunas oficiales.

---

## 8. Plan de pruebas y datos de prueba

* **Pruebas unitarias (JUnit):** Verificación de separación de registros por mascota, actualización de fichas y cálculo exacto de la edad.
* **Pruebas instrumentales (AndroidX Test):** Comprobación del paquete de ejecución en entorno Android.
* **Pruebas de API REST y roles:** Validación de autenticación, sincronización bidireccional con PostgreSQL y comprobación de que un rol Cliente no pueda acceder a mascotas de otros clientes.
* **Datos de prueba:** Carga inicial (seed/demo data) en Odoo con perfiles ficticios de veterinarios, clientes, mascotas, vacunas y cuidados para demostración.

---

## 9. Recursos, presupuesto y entregables

### 9.1. Recursos humanos y materiales
* **Equipo humano:** Abner David Carpio Villarroel.
* **Equipamiento y software:** Ordenador personal, dispositivo Android (API ≥ 33), Android Studio, Odoo Community Edition y PostgreSQL (software libre).

### 9.2. Estimación presupuestaria

| Escenario | Coste estimado | Desglose y observaciones |
| :--- | :--- | :--- |
| **Desarrollo académico** | 0 € | Uso de herramientas open source (Android SDK, Kotlin, Odoo Community, PostgreSQL) desplegadas en entorno local. |
| **Puesta en producción real** | 120 € - 360 €/año | Servidor VPS para alojar Odoo y PostgreSQL, dominio propio y cuota única orientativa de Google Play (~23 €/25 USD pago único). |

### 9.3. Entregables del proyecto
1. Documento de Anteproyecto (presente documento).
2. Módulo personalizado de Odoo con modelos relacionales sobre PostgreSQL y API REST.
3. Código fuente y APK de la aplicación móvil Android en Kotlin.
4. Memoria técnica y manual de usuario (por rol).

---

## 10. Análisis de riesgos

| Riesgo | Prob. | Impacto | Mitigación propuesta |
| :--- | :---: | :---: | :--- |
| Pérdida temporal de conexión en el dispositivo móvil | Media | Medio | Mantener caché local de lectura en Android y reintentar la sincronización al recuperar red. |
| Acceso no autorizado a datos de otros clientes vía API REST | Baja | Alto | Aplicar estrictamente *Record Rules*, ACL en Odoo y validación de usuario autenticado en cada endpoint. |
| Restricciones de batería del fabricante sobre las alarmas en segundo plano | Media | Medio | Emplear `AlarmManager` siguiendo las directrices oficiales de Android y solicitar permisos explícitos. |

---

## 11. Posibles mejoras y trabajos futuros

* **Facturación y tienda clínica:** Integración con el módulo de facturación y ventas de Odoo para pagos de consultas y productos.
* **Informes y analítica:** Exportación de cartillas de vacunación en PDF y gráficas de evolución de peso.
* **Comunicación avanzada:** Chat en tiempo real y notificaciones push remotas desde el servidor.
* **Distribución:** Internacionalización (multiidioma) y publicación oficial en Google Play Store.

---

## 12. Bibliografía y referencias técnicas

* **Odoo Developer Documentation** (Desarrollo de módulos, ORM y controladores web/REST): [https://www.odoo.com/documentation/](https://www.odoo.com/documentation/)
* **PostgreSQL Documentation** (Referencia oficial de la base de datos relacional): [https://www.postgresql.org/docs/](https://www.postgresql.org/docs/)
* **Android Developers** (Documentación oficial del SDK): [https://developer.android.com/](https://developer.android.com/)
* **Kotlin Documentation** (Referencia oficial del lenguaje Kotlin v2.2): [https://kotlinlang.org/docs/home.html](https://kotlinlang.org/docs/home.html)
* **Jetpack Compose** (Documentación oficial de interfaces declarativas): [https://developer.android.com/jetpack/compose](https://developer.android.com/jetpack/compose)
* **Material Design 3** (Guías y componentes de diseño para Android): [https://m3.material.io/](https://m3.material.io/)
* **Android AlarmManager & NotificationCompat** (Gestión de alarmas y avisos): [https://developer.android.com/develop/background-work/services/alarms](https://developer.android.com/develop/background-work/services/alarms)
* **JUnit 4 & AndroidX Test** (Documentación oficial de pruebas en Android): [https://developer.android.com/training/testing](https://developer.android.com/training/testing)
```[cite: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
