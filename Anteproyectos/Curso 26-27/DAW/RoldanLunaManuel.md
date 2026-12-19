# Rutea
## Plataforma web de reservas de actividades de turismo activo

**Alumno:** Manuel Roldán Luna  
**Ciclo:** DAW

---

## 1. Introducción

Las pequeñas empresas de turismo activo (rutas a caballo, senderismo, rafting, catas de aceite o vino, entre otras actividades) gestionan sus reservas tanto por teléfono como por mensajería o redes sociales. Esta forma de gestión puede generar solapamientos, errores en el control de los aforos y, por lo tanto, pérdida de clientes, y obliga al visitante a contactar con cada empresa por separado. Esto afecta tanto a las empresas que carecen de herramientas propias como a los visitantes, que no cuentan con un espacio común donde consultar y contratar las distintas experiencias turísticas disponibles en una misma comarca.

Rutea es una aplicación web donde las distintas empresas podrán publicar sus actividades y sus salidas programadas, especificando un aforo máximo, y donde los visitantes podrán reservar plaza en línea. Cuando el aforo esté completo, el sistema tendrá además una lista de espera, por lo que si se cancela una reserva, la primera persona en la lista pasará a tener plaza.

Rutea se centrará en la oferta local de una comarca y en pequeñas empresas que buscan darse a conocer, con un panel sencillo para gestionar salidas y aforos. La aplicación tendrá tres perfiles:

- **Administrador:** dará de alta y supervisará a las empresas, gestionará las categorías y controlará los accesos.
- **Organizador (empresas):** publicará actividades y salidas, consultará los inscritos y gestionará su lista de espera.
- **Visitante:** se registrará, podrá buscar actividades, reservar plazas, cancelarlas y consultar su historial.

## 2. Objetivos

### Objetivo general

Desarrollar una aplicación web que permita a los visitantes reservar plazas en salidas y actividades de turismo activo, y a las empresas organizadoras gestionar sus actividades, aforos y listas de espera.

### Objetivos específicos

1. Implementar un sistema de autenticación y gestión de roles con control de acceso.
2. Gestionar el alta, validación y supervisión de las empresas organizadoras por parte del administrador.
3. Desarrollar un catálogo de actividades con información detallada (descripción, categoría, precio, duración y dificultad).
4. Permitir a los organizadores programar las actividades y salidas con fecha, hora y aforo máximo.
5. Permitir a los visitantes reservar plaza, cancelar y consultar su historial de reservas.
6. Implementar una lista de espera con asignación automática cuando una plaza queda libre.
7. Facilitar a los organizadores la consulta de inscritos por salida y la exportación del listado de participantes.
8. **(MEJORA)** Integrar un mapa con los puntos de encuentro de las salidas y notificaciones por correo electrónico.

### Requisitos no funcionales

- **Seguridad:** cifrado de contraseñas, control de acceso por rol y protección frente a inyección SQL.
- **Accesibilidad:** diseño adaptable a móvil y escritorio.
- **Rendimiento:** respuesta rápida en consultas de disponibilidad y reservas simultáneas.
- **Mantenibilidad:** código organizado por capas y bajo control de versiones.
- **Protección de datos:** cumplimiento del RGPD en el tratamiento de los datos personales.

## 3. Marco teórico-metodológico

### Disciplinas involucradas

- **Desarrollo web en entorno cliente:** interfaz dinámica con calendario y consulta de disponibilidad.
- **Desarrollo web en entorno servidor:** API REST, lógica de reservas, aforos y lista de espera.
- **Bases de datos:** diseño relacional de actividades, salidas, reservas y usuarios.
- **Diseño de interfaces web:** maquetación adaptable y accesible para cada rol.
- **Despliegue de aplicaciones web:** publicación en un servidor accesible.

### Arquitectura y modelo de datos

- **Arquitectura:** cliente-servidor con API REST, frontend independiente y backend organizado en MVC.
- **Entidades principales:** usuario, rol, empresa, categoría, actividad, salida, reserva y lista de espera.
- **Integraciones externas:** mapas (OpenStreetMap con Leaflet) y envío de correos mediante SMTP (ambos en la MEJORA).

### Metodología

- **Análisis:** se recogerán los requisitos y se definirán los casos de uso de cada perfil, con especial atención a la reserva, la cancelación y la lista de espera.
- **Diseño:** se diseñará el modelo de datos relacional, la estructura de la API y los bocetos de las pantallas de cada perfil.
- **Desarrollo:** se trabajará en iteraciones de dos semanas, empezando por lo imprescindible: autenticación y roles, empresas y actividades, salidas con aforo, reservas y lista de espera. El mapa y los correos se dejarán para el final, si hay tiempo. Las tareas se organizarán en un tablero Kanban.
- **Pruebas:** se probará con Jest la lógica del aforo y de la lista de espera, y se revisará a mano el funcionamiento de cada perfil.
- **Despliegue:** la aplicación se publicará en un servidor VPS con Linux, con Node.js y MySQL instalados, accesible mediante un dominio y conexión segura (HTTPS). Se redactará además un manual de usuario.
- **Control de versiones:** se usará Git, con una rama principal (`main`), una de desarrollo (`develop`) y una rama por cada funcionalidad.

## 4. Recursos

### Planificación temporal

El proyecto se desarrollará entre noviembre de 2026 y la primera semana de mayo de 2027, repartido en cinco fases (ver diagrama de Gantt) y con tres hitos: aprobación del anteproyecto (finales de noviembre), entrega intermedia (mediados de febrero) y entrega final (primera semana de mayo).

![Diagrama de Gantt](gantt.png)

### Tecnologías

- **Frontend:** HTML, CSS y TypeScript con React.
- **Backend:** Node.js y TypeScript. Como framework se está considerando usar Express por su sencillez, su amplia documentación y su rapidez para crear la API REST; la elección final se confirmará en el análisis.
- **Base de datos:** MySQL.
- **Librerías y servicios:** Jest (pruebas) y Leaflet (mapas, MEJORA).

### Entorno de desarrollo

Ordenador personal con internet, Visual Studio Code, MySQL Workbench y Git con repositorio remoto.

### Datos de prueba

Empresas, actividades, salidas y usuarios ficticios cargados mediante scripts de carga de datos.

## 5. Presupuesto

### Presupuesto académico

- **Coste durante el curso:** nulo, al emplearse software libre y planes gratuitos.
- **Coste en producción real:** entre 80 € y 250 € al año por alojamiento en VPS, dominio y copias de seguridad.

### Alcance esperado

- **Producto mínimo viable:** autenticación y roles, gestión de empresas, catálogo de actividades, salidas con aforo, reservas y cancelaciones, lista de espera y listado de inscritos.
- **Mejoras previstas:** mapa de puntos de encuentro y notificaciones por correo.
- **Escalabilidad futura:** pagos en línea, valoraciones de los visitantes y estadísticas para las empresas.

## 6. Bibliografía

- **Node.js** → Documentación oficial del entorno de ejecución. <https://nodejs.org/docs>
- **Express** → Framework web para Node.js. <https://expressjs.com>
- **MySQL** → Documentación oficial del sistema gestor. <https://dev.mysql.com/doc/>
- **TypeScript** → Documentación oficial del lenguaje. <https://www.typescriptlang.org/docs/>
- **React** → Librería para interfaces de usuario. <https://react.dev>
- **Jest** → Framework de pruebas para JavaScript. <https://jestjs.io/docs/getting-started>
- **Leaflet** → Librería de mapas interactivos. <https://leafletjs.com>
- **MDN Web Docs** → Documentación de HTML, CSS y JavaScript. <https://developer.mozilla.org>
- **Git** → Documentación oficial del control de versiones. <https://git-scm.com/doc>
- **WCAG** → Pautas de accesibilidad web. <https://www.w3.org/WAI/standards-guidelines/wcag/>
- **RGPD** → Reglamento (UE) 2016/679. <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
