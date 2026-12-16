# Coom: videojuego First Person Shooter

> **Anteproyecto del proyecto intermodular**
> Jaime Farias Sánchez · IES Luis Carrillo de Sotomayor · DAM · 2.º curso · Curso 2026/2027

| Campo | Valor |
|---|---|
| **Título del proyecto** | Coom: videojuego de disparos en primera persona (3D) con backend propio |
| **Nombre del producto** | Coom |
| **Alumno** | Jaime Farias Sánchez |
| **Ciclo** | Desarrollo de Aplicaciones Multiplataforma (DAM) |
| **Tutor** | Manuel Navas Damas |

## Índice

- [1. Introducción](#1-introducción)
- [2. Objetivos](#2-objetivos)
- [3. Marco teórico-metodológico](#3-marco-teórico-metodológico)
- [4. Recursos](#4-recursos)
- [5. Presupuesto](#5-presupuesto)
- [7. GANTT](#7-gantt)
- [8. Bibliografía](#8-bibliografía)
- [9. Enlaces del proyecto](#9-enlaces-del-proyecto)

---

## 1. Introducción

**Contexto y problema.** Coom nace como un proyecto personal en mi tiempo libre: una parodia al Doom, con armas chorra y lleno de referencias. Más que cubrir una necesidad práctica, busca ofrecer al jugador una experiencia divertida y entretenida, hecha por alguien que disfruta del género.

**Solución propuesta.** Se desarrollará un videojuego de escritorio en 3D de disparos en primera persona (fps), destinado exclusivamente a PC y sin intención de portarlo a otras plataformas. Ofrecerá un alto nivel de movimiento, combate contra enemigos, múltiples armas y niveles explorables, y se complementará con un backend propio que gestionará partidas guardadas, clasificación y estadísticas en la nube.

**Diferenciación y actores.** La referencia directa es Doom, de id Software. Coom no pretende sustituirlo ni competir con él: es una carta de amor al clásico, con un enfoque humorístico.

- El **jugador** podrá crear su cuenta y cambiar su contraseña, ver su perfil y el de otros jugadores, guardar y cargar partidas en la nube, y subir su puntuación al pasarse el juego a la leaderboard global.
- El **administrador** podrá consultar y modificar los datos de los jugadores, así como añadir eventos globales (como, por ejemplo, niveles especiales de temporada o cambiar stats de armas o enemigos).

## 2. Objetivos

### Objetivo general

Desarrollar un videojuego 3D de disparos en primera persona que permita a los jugadores explorar niveles, combatir contra enemigos controlados por IA y progresar mediante armas y mejoras, con cuentas, partidas, clasificación y estadísticas almacenadas en un backend propio.

### Objetivos específicos

1. Implementar un sistema de movimiento avanzado (desplazamiento, saltos, dashes) mediante Blueprints y C++.
2. Desarrollar un sistema de armas y munición con múltiples armas y power-ups.
3. Implementar la IA de los enemigos y el combate PvE.
4. Implementar mejoras para el personaje y para las armas.
5. Diseñar niveles explorables con coleccionables y objetos.
6. Integrar el contenido artístico y sonoro: sprites, HUD, menús, sonidos y música.
7. Desarrollar un backend en Python con base de datos MongoDB que gestione cuentas de jugador, perfiles, guardados, clasificación (leaderboard) y estadísticas, y conectarlo con el juego.
8. **(MEJORA)** Ampliar el juego según el tiempo disponible: mejorar niveles, corregir errores, añadir más enemigos y un nuevo modo de juego.

### Requisitos no funcionales

- **Rendimiento:** el juego se optimizará antes de generar la beta final para mantener una ejecución fluida.
- **Mantenibilidad:** el código del backend se alojará en un repositorio de GitHub bajo control de versiones.
- **Seguridad:** el backend funcionará con tokens JWT, de modo que un jugador no podrá interactuar directamente con las cuentas de los demás.

## 3. Marco teórico-metodológico

### Disciplinas involucradas

- **Desarrollo de videojuegos:** lógica de juego con Blueprints y C++ en Unreal Engine 5 (relacionada con Programación multimedia y dispositivos móviles, que incluye videojuegos).
- **Inteligencia artificial:** comportamiento de los enemigos mediante árboles de comportamiento con condiciones.
- **Servicios y comunicación cliente-servidor:** backend en Python que atiende las peticiones del juego (Programación de servicios y procesos).
- **Bases de datos:** persistencia en MongoDB mediante PyMongo (Acceso a datos).
- **Seguridad:** autenticación y control de acceso de los jugadores con tokens JWT.
- **Diseño de interfaces y arte 2D:** sprites, HUD y menús (principios comunes con Diseño de interfaces).
- **Diseño de niveles:** escenarios con modelos 3D de Sketchfab y contenido de Fab, comprobando sus licencias (preferiblemente CC0, dominio público o atribución sin más).
- **Sonido:** efectos grabados y editados con Audacity, sonidos de freesound.org de dominio público, música clásica de dominio público y música libre de derechos.
- **Despliegue:** publicación del juego en GameJolt y del backend en un equipo propio.

### Arquitectura y modelo de datos

- **Arquitectura:** cliente-servidor. El cliente es el juego desarrollado en Unreal Engine 5; el servidor es un único script de Python (con PyMongo) que permanece en ejecución, atiende las peticiones del juego y se comunica con MongoDB en el servidor.
- **Entidades principales:** guardados (saves), clasificación (leaderboard), estadísticas y cuentas de jugador.
- **Integraciones externas:** Sketchfab, Fab y freesound.org (contenido), GameJolt (distribución del juego), GitHub (código del backend) y playit.gg (dominio del backend).

```mermaid
flowchart LR
    J["Juego (cliente)<br/>Unreal Engine 5"] -- peticiones --> B["Backend<br/>script Python + PyMongo"]
    B --> DB[("MongoDB")]
```

### Metodología

El trabajo se organizará en cinco fases sucesivas:

1. **Análisis y planificación:** revisión del estado del juego, actualización del GDD con las nuevas funcionalidades y estimación y ordenación de tareas.
2. **Núcleo jugable:** refinado del movimiento, armas y munición, IA y combate PvE, y mejoras del personaje y las armas.
3. **Contenido y arte:** montaje de niveles, puzles con llaves y puertas, sonidos, sprites, HUD y menús.
4. **Backend y datos:** modelo de datos en MongoDB, backend en Python y conexión con Unreal Engine 5.
5. **Pruebas, cierre y documentación:** pruebas jugables y corrección de errores, optimización, beta final, memoria.

**Despliegue.** Se publicará en GameJolt la versión compilada del juego (ejecutable y archivos) y el backend se ejecutará en un equipo propio.

**Pruebas.** El juego se probará manualmente jugándolo y corrigiendo los errores detectados; el backend se probará con una página HTML de pruebas, similar a Postman, incluida en su repositorio.

**Control de versiones y organización.** El backend se alojará en un repositorio de GitHub. El proyecto del juego (unos 2–3 GB entre modelos y texturas) no se alojará en GitHub por su tamaño, y no se emplearán ramas. Al ser un proyecto individual, no se aplicará una metodología ágil formal: el trabajo se organizará según las fases y tareas de la planificación.

## 4. Recursos

### Planificación temporal

El proyecto se inició el año anterior con aproximadamente un mes de dedicación y se retomó en octubre de 2026 para ampliarlo. La planificación (calendario de lunes a viernes, con el 12/10/2026 como festivo, y una dedicación de hasta 6 horas diarias) se reparte así:

| Fase | Inicio | Fin | Duración |
|---|---|---|---|
| 1. Análisis y planificación | 05/10/2026 | 08/10/2026 | 4 días |
| 2. Núcleo jugable | 09/10/2026 | 28/10/2026 | 13 días |
| 3. Contenido y arte | 29/10/2026 | 10/11/2026 | 9 días |
| 4. Backend y datos | 11/11/2026 | 19/11/2026 | 7 días |
| 5. Pruebas, cierre y documentación | 18/11/2026 | 25/11/2026 | 6 días |

**Hitos:**

- **H1** – Aprobación del anteproyecto (08/10/2026).
- **H2** – Entrega intermedia con versión jugable con niveles y contenido (10/11/2026).
- **H3** – Entrega final (04/12/2026).

### Tecnologías

| Ámbito | Tecnologías |
|---|---|
| Juego (cliente) | Unreal Engine 5 (Blueprints y C++); Fab (efectos y modelos de la comunidad); Sketchfab (modelos 3D); Audacity y freesound.org (sonido) |
| Backend | Python con PyMongo; autenticación con tokens JWT |
| Base de datos | MongoDB |
| Servicios | GameJolt (alojamiento del juego), GitHub (repositorio del backend) y playit.gg (dominio del backend) |

### Entorno de desarrollo

El juego se desarrolla en un portátil ASUS TUF F15 con Windows 11. El backend (un único archivo `.py` ejecutado desde la terminal) y MongoDB se ejecutan en un ordenador de sobremesa más antiguo, con procesador Intel Core i3-8100, gráfica GTX 1050, siempre encendido y al que se accede por escritorio remoto desde el portátil. El backend se edita con Visual Studio Code y se versiona en GitHub.

### Datos de prueba

Durante el desarrollo se cargarán unos pocos datos de prueba mediante la página HTML incluida en el repositorio del backend, que se borrarán una vez comprobado el funcionamiento. En producción, los datos los generarán los propios jugadores (los betatesters, por ejemplo) al jugar, lo que alimentará la clasificación con datos reales.

## 5. Presupuesto

### Presupuesto académico

- **Coste durante el curso:** nulo. El backend se aloja en un ordenador propio, el dominio se gestiona con playit.gg (gratuito) y el juego se publica en GameJolt (gratuito).
- **Coste de una puesta en producción real:** prácticamente nulo, salvo el consumo eléctrico del equipo que aloja el backend. Con un consumo medio estimado de entre 30 y 60 W durante las 24 horas del día (263–526 kWh al año) y un precio medio de 0,274 €/kWh (Eurostat, primer semestre de 2026, impuestos incluidos), el coste sería de **entre 72 € y 144 € al año de luz**.

### Alcance esperado

- **Producto mínimo viable:** juego con alto movimiento, armas y munición, enemigos con IA, niveles jugables, y backend conectado para cuentas, guardados, clasificación y estadísticas (objetivos 1 a 7).
- **Mejoras previstas:** objetivo 8 (MEJORA): mejorar niveles, corregir errores, añadir más enemigos y un nuevo modo de juego, priorizando según el tiempo disponible.
- **Escalabilidad futura:** modo multijugador, que queda fuera del proyecto por exigir rehacer gran parte del código.

## 7. GANTT

```mermaid
gantt
    title Planificación de Coom (octubre – diciembre 2026)
    dateFormat  YYYY-MM-DD
    axisFormat  %d/%m
    excludes    weekends

    section Fase 1
    Análisis y planificación            :f1, 2026-10-05, 2026-10-08
    H1 Aprobación del anteproyecto      :milestone, h1, 2026-10-08, 0d
    section Fase 2
    Núcleo jugable                      :f2, 2026-10-09, 2026-10-28
    section Fase 3
    Contenido y arte                    :f3, 2026-10-29, 2026-11-10
    H2 Entrega intermedia               :milestone, h2, 2026-11-10, 0d
    section Fase 4
    Backend y datos                     :f4, 2026-11-11, 2026-11-19
    section Fase 5
    Pruebas, cierre y documentación     :f5, 2026-11-18, 2026-11-25
    H3 Entrega final                    :milestone, h3, 2026-12-04, 0d
```

## 8. Bibliografía

- [Documentación de Unreal Engine 5](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-4-documentation) → manual oficial del motor y de Blueprints.
- [Fab](https://www.fab.com) → tienda de contenido para Unreal Engine.
- [Sketchfab: licencias](https://sketchfab.com/licenses) → condiciones de uso y atribución de los modelos 3D.
- [Freesound](https://freesound.org) → banco de sonidos y sus licencias.
- [Manual de Audacity](https://manual.audacityteam.org) → documentación oficial de edición de sonido.
- [Documentación de Python](https://docs.python.org/3/) → referencia oficial del lenguaje del backend.
- [Documentación de PyMongo](https://pymongo.readthedocs.io) → biblioteca oficial para usar MongoDB desde Python.
- [Documentación de MongoDB](https://www.mongodb.com/docs/) → manual oficial de la base de datos.
- [RFC 7519: JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519) → estándar de los tokens de autenticación.
- [Documentación de Visual Studio Code](https://code.visualstudio.com/docs) → guía oficial del editor.
- [Documentación de GitHub](https://docs.github.com) → alojamiento y control de versiones del backend.
- [GameJolt](https://gamejolt.com) → plataforma de publicación del juego.
- [playit.gg](https://playit.gg) → servicio de dominio y túnel para el backend.

## 9. Enlaces del proyecto

| Recurso | Enlace |
|---|---|
| Juego (GameJolt) | <https://gamejolt.com/games/coom/979162> |
| Backend (GitHub) | <https://github.com/Eltioflipe3D/BackendCoom> |
