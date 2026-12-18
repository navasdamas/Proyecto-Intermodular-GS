# Mi gestor de viajes

> **IES Luis Carrillo de Sotomayor · Anteproyecto de Proyecto Intermodular**

| Campo | Valor |
|---|---|
| **Producto** | Mi gestor de viajes |
| **Ciclo formativo** | 2º CFGS Desarrollo de Aplicaciones Multiplataforma (DAM) |
| **Alumno** | José Antonio Güeto Cantero |

## Índice

1. [Introducción](#1-introducción)
2. [Objetivos](#2-objetivos)
3. [Marco teórico-metodológico](#3-marco-teórico-metodológico)
4. [Recursos](#4-recursos)
5. [Alcance esperado y limitaciones](#5-alcance-esperado-y-limitaciones)
6. [Bibliografía](#6-bibliografía)

---

## 1. Introducción

Al planificar un desplazamiento por cuenta propia, la información relevante sobre itinerarios, fechas y tarifas aéreas suele quedar dispersa entre notas personales, capturas de pantalla, navegadores y distintas aplicaciones de búsqueda. Esta fragmentación dificulta comparar de forma ordenada las ofertas encontradas para una misma ruta y recordar en qué fecha concreta se observó cada precio.

Para resolver esta necesidad, se desarrollará **Mi gestor de viajes**, una aplicación multiplataforma (versión móvil para Android y versión de escritorio para PC) que reunirá en un único espacio la organización de viajes y el seguimiento de tarifas aéreas. El usuario registrará el origen, el destino y la fecha de salida de cada viaje, anotará y comparará precios encontrados manualmente y consultará ofertas de vuelos reales mediante la integración con la API de **Duffel**, además de conservar recuerdos multimedia asociados a cada itinerario.

A diferencia de metabuscadores comerciales como Skyscanner o Google Flights, que orientan su funcionamiento a la intermediación de compra y al seguimiento masivo en servidores externos, la aplicación centralizará los datos de forma privada en el propio dispositivo y ayudará a tomar decisiones mejor informadas sin prometer la predicción de la evolución futura de los precios.

El sistema estará dirigido a un único perfil principal: el *viajero independiente*, una persona que organiza sus viajes por cuenta propia desde el ordenador y desde el móvil y gestiona localmente sus itinerarios, sus credenciales personales de consulta de vuelos, sus alertas de precio y sus archivos multimedia, sin necesidad de registro en plataformas externas.

## 2. Objetivos

### Objetivo general

Desarrollar una aplicación multiplataforma (Android y escritorio PC) que facilite la organización integral de viajes personales, la consulta de ofertas aéreas y la comparación centralizada de precios de vuelos.

### Objetivos específicos

1. Permitir registrar, editar, buscar y clasificar viajes próximos y pasados indicando origen, destino y fecha de salida.
2. Implementar un módulo para guardar y comparar ofertas de vuelo manuales registradas por aerolínea, fecha de observación y precio en euros.
3. Integrar la consulta de ofertas de vuelos mediante la API REST de Duffel, con sugerencia de aeropuertos por códigos IATA y filtrado por precio, escalas, equipaje y horario.
4. Configurar un sistema opcional de alertas periódicas que notifique cuando se detecte una oferta que cumpla un precio objetivo definido por el usuario **(MEJORA)**.
5. Asociar recuerdos multimedia a cada viaje, permitiendo adjuntar imágenes convertidas a JPEG en blanco y negro y grabar o reproducir notas de audio desde la ficha del itinerario **(MEJORA)**.

### Requisitos no funcionales

| Requisito | Descripción |
|---|---|
| **Seguridad** | Cifrado seguro del token personal de Duffel en el dispositivo (Android Keystore en móvil y almacenamiento seguro del sistema en escritorio) y validación de permisos de red, almacenamiento y notificaciones. |
| **Usabilidad y accesibilidad** | Interfaz clara y adaptable a pantallas táctiles Android y ventanas de escritorio, siguiendo Material Design 3 y pautas básicas WCAG. |
| **Rendimiento** | Consultas instantáneas sobre SQLite local y ejecución eficiente en segundo plano respetando las restricciones de batería y red. |
| **Mantenibilidad** | Código estructurado en capas con lógica de negocio compartida entre Android y escritorio, bajo control de versiones con Git. |
| **Privacidad** | Almacenamiento estrictamente local de itinerarios, tarifas y archivos multimedia, sin envío de datos personales a servidores propios. |

## 3. Marco teórico-metodológico

### Disciplinas involucradas

- **Desarrollo de aplicaciones multiplataforma y móviles:** solución compartida en Kotlin para Android y escritorio PC, gestión del ciclo de vida, captura y reproducción de audio y procesamiento de imágenes.
- **Desarrollo de interfaces:** pantallas declarativas adaptativas para móvil y escritorio, navegación entre fichas de viaje, formularios con autocompletado IATA y filtros interactivos.
- **Programación de servicios y procesos:** consumo asíncrono de servicios web RESTful y tareas periódicas en segundo plano con WorkManager (Android) y tareas programadas (escritorio).
- **Acceso a datos:** modelado relacional y persistencia en SQLite de viajes, ofertas manuales y referencias multimedia.
- **Seguridad informática:** custodia criptográfica de credenciales API en almacenamiento seguro local y comunicaciones cifradas por HTTPS.

### Arquitectura y modelo de datos

La aplicación seguirá una **arquitectura multiplataforma cliente-servidor ligera de almacenamiento local**, con patrón *MVVM (Model-View-ViewModel)* y núcleo lógico compartido en Kotlin Multiplatform. Toda la información del usuario reside en su dispositivo y la comunicación externa se limita a peticiones HTTPS a la API REST de Duffel.

El modelo de datos local en SQLite se organiza en cuatro entidades:

| Entidad | Atributos principales |
|---|---|
| `Viaje` | origen, destino, código IATA, fecha de salida, estado (próximo/pasado) |
| `OfertaManual` | aerolínea, fecha de observación, precio en euros |
| `AlertaPrecio` | precio objetivo, estado activo, última comprobación |
| `RecuerdoMultimedia` | ruta al archivo JPEG en blanco y negro o pista de audio asociada |

Esquema orientativo de las tablas principales:

```sql
CREATE TABLE viaje (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    origen        TEXT NOT NULL,
    destino       TEXT NOT NULL,
    codigo_iata   TEXT NOT NULL,
    fecha_salida  TEXT NOT NULL,   -- ISO 8601
    estado        TEXT CHECK (estado IN ('proximo', 'pasado'))
);

CREATE TABLE oferta_manual (
    id                 INTEGER PRIMARY KEY AUTOINCREMENT,
    viaje_id           INTEGER REFERENCES viaje(id),
    aerolinea          TEXT NOT NULL,
    fecha_observacion  TEXT NOT NULL,
    precio_eur         REAL NOT NULL
);
```

### Metodología

Se aplicará una **metodología iterativa e incremental** con tablero Kanban. El control de versiones se gestionará con Git en un repositorio remoto, con una rama estable `main` y ramas por módulo funcional (`feature/*`). El proceso se divide en cinco fases:

1. **Análisis:** requisitos funcionales y no funcionales, estudio de los endpoints de Duffel y delimitación de casos de uso y limitaciones.
2. **Diseño:** esquema relacional en SQLite, arquitectura MVVM multiplataforma y prototipado de pantallas en Compose.
3. **Desarrollo iterativo:** CRUD de viajes y ofertas manuales, integración con Duffel, cifrado local del token, alertas periódicas y gestión multimedia.
4. **Pruebas:** validación con el *sandbox* de Duffel, verificación de persistencia en SQLite y pruebas de usabilidad en Android y PC.
5. **Despliegue:** instaladores firmados para Android (APK/AAB) y escritorio, documentación técnica y manual de usuario.

## 4. Recursos

### Planificación temporal

El desarrollo se distribuye en las **12 semanas** previstas en el módulo:

| Fase del proyecto | Duración estimada | Peso relativo | Hitos principales |
|---|---|---:|---|
| Análisis y diseño | Semanas 1–2 (2 sem.) | 16,7 % | Requisitos, modelo SQLite, análisis API Duffel y bocetos UI |
| Desarrollo | Semanas 3–9 (7 sem.) | 58,3 % | Gestión de viajes, comparador, API Duffel, alertas y multimedia |
| Pruebas y corrección | Semanas 10–11 (2 sem.) | 16,7 % | Pruebas con sandbox de Duffel, control de errores y ajustes UI |
| Despliegue y documentación | Semana 12 (1 sem.) | 8,3 % | Instaladores Android y PC, memoria final y presentación |

### Tecnologías

- **Lenguaje y plataforma:** Kotlin y Kotlin Multiplatform (KMP) para compartir lógica entre Android y escritorio (JVM).
- **Interfaz de usuario:** Jetpack Compose y Compose Multiplatform con Material Design 3.
- **Base de datos local:** SQLite.
- **Servicios externos y red:** API REST de Duffel (ofertas de vuelos y códigos IATA).
- **Seguridad y segundo plano:** Android Keystore (móvil), almacenamiento cifrado local (PC) y WorkManager para alertas periódicas.

### Entorno de desarrollo

Ordenador personal con conexión a internet, **Android Studio** e **IntelliJ IDEA**, emulador AVD, terminal físico Android y equipo de escritorio. Se usará Figma para el diseño de pantallas, Postman para inspeccionar peticiones HTTP y Git/GitHub para el control de versiones.

### Datos de prueba

Itinerarios ficticios con códigos IATA reales (`MAD`, `BCN`, `LON`, `PAR`), precios manuales simulados en euros y el entorno gratuito *Test Mode* de Duffel, junto con fotografías y audios de muestra sin información sensible de terceros.

## 5. Alcance esperado y limitaciones

### Alcance esperado

- **Producto mínimo viable (MVP):** aplicación operativa en Android y escritorio con SQLite local que permite crear, editar, buscar y clasificar viajes; registrar y comparar ofertas manuales por aerolínea, fecha y precio; y consultar vuelos con la API de Duffel con sugerencia IATA, filtros avanzados y custodia segura del token.
- **Mejoras previstas:** alertas automáticas de precio con WorkManager (periodicidad aproximada diaria, sujeta al ahorro energético, conexión, token de producción y permiso de notificaciones) y recuerdos multimedia por viaje (JPEG en blanco y negro y audio).
- **Escalabilidad futura:** conversión automática de divisas, copias de seguridad cifradas (exportar/importar) y sincronización opcional en la nube.

### Limitaciones del sistema

- No gestiona reservas ni compras de billetes: es solo una herramienta de organización y consulta.
- Las tarifas son dinámicas y las consultas reales a Duffel dependen de la cobertura del proveedor y pueden conllevar costes asociados al token.
- No hay conversión de monedas: el comparador opera solo en euros (€).
- La integración directa con el token de Duffel está concebida para uso personal.

## 6. Bibliografía

- [Kotlin & Kotlin Multiplatform Documentation](https://kotlinlang.org/docs/home.html): documentación oficial del lenguaje y del desarrollo multiplataforma.
- [Jetpack Compose & Compose Multiplatform](https://www.jetbrains.com/compose-multiplatform/): toolkit declarativo para interfaces en Android y escritorio.
- [Android Developers: Guardar datos con SQLite](https://developer.android.com/training/data-storage/sqlite): persistencia en bases de datos locales.
- [Duffel API Documentation](https://duffel.com/docs/api/overview/welcome): API REST de vuelos, ofertas y aeropuertos IATA.
- [Android Keystore System](https://developer.android.com/privacy-and-security/keystore): almacenamiento seguro de claves y tokens.
- [Android WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager): tareas periódicas y diferibles en segundo plano.
- [Material Design 3](https://m3.material.io/): especificaciones de diseño visual, componentes y accesibilidad.
