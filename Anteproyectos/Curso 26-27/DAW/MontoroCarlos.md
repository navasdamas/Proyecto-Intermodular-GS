# COREBIT — Componentes y Tecnología
### Plataforma Web de Comercio Electrónico y Configuración de Hardware Informático

> **Autor:** Carlos Montoro Navas  
> **Ciclo Formativo:** Desarrollo de Aplicaciones Web (2º DAW) — Curso 2026-2027  
> **Centro Educativo:** IES Luis Carrillo de Sotomayor  

---

## Índice

1. [1. Introducción](#1-introducción)
2. [2. Objetivos](#2-objetivos)
   - [Objetivo general](#objetivo-general)
   - [Objetivos específicos](#objetivos-específicos)
3. [3. Marco teórico-metodológico](#3-marco-teórico-metodológico)
   - [Disciplinas involucradas](#disciplinas-involucradas)
   - [Metodología](#metodología)
4. [4. Recursos](#4-recursos)
   - [Planificación temporal](#planificación-temporal)
   - [Tecnologías](#tecnologías)
   - [Entorno de desarrollo](#entorno-de-desarrollo)
   - [Datos de prueba](#datos-de-prueba)
5. [5. Presupuesto](#5-presupuesto)
   - [Presupuesto académico](#presupuesto-académico)
   - [Alcance esperado](#alcance-esperado)
6. [6. Bibliografía](#6-bibliografía)

---

## 1. Introducción

Comprar piezas de ordenador y electrónica por internet suele ser complicado: cuesta comparar detalles técnicos, asegurarse de que las piezas encajan entre sí y comprobar si existe stock real. Esta situación genera problemas tanto a usuarios aficionados como a pequeños montadores de equipos.

**CoreBit** será una tienda online especializada en hardware, periféricos y electrónica diseñada para consultar fichas técnicas, verificar si los componentes son compatibles entre sí y realizar pedidos de forma sencilla. A diferencia de grandes plataformas como *PcComponentes*, apostará por una interfaz más directa y limpia, con filtros técnicos claros, un asistente paso a paso para evitar errores de compatibilidad y un panel ágil para la administración de la tienda.

### Perfiles de usuario de la plataforma

* **Invitado:** Puede navegar por el catálogo, utilizar el buscador y probar la compatibilidad de piezas sin necesidad de crear una cuenta.
* **Cliente registrado:** Puede gestionar su cuenta, guardar listas o montajes favoritos, añadir productos al carrito y efectuar compras.
* **Administrador:** Se encarga de gestionar los productos, las categorías, las reglas de compatibilidad, los usuarios y el estado de los pedidos.

---

## 2. Objetivos

### Objetivo general

Crear una aplicación web de comercio electrónico que facilite a los usuarios **encontrar, comparar y comprar** componentes informáticos y productos tecnológicos de manera guiada y segura.

### Objetivos específicos

1. **Registro y acceso por roles:** Crear un sistema para que clientes y administradores puedan registrarse e iniciar sesión, asignando a cada perfil los permisos correspondientes.
2. **Catálogo con filtros:** Organizar los productos por categorías y especificaciones técnicas, incorporando un buscador y filtros avanzados para localizar piezas fácilmente.
3. **Comprobador de compatibilidad:** Implementar una herramienta para montar equipos o revisar que las piezas clave encajen entre sí (placa base, procesador, memoria RAM y fuente de alimentación).
4. **Carrito y compras:** Desarrollar un carrito persistente que guarde los productos seleccionados y un proceso de compra que calcule el importe final y descuente el stock automáticamente.
5. **Panel de gestión:** Construir una zona de administración para controlar el catálogo, las reglas de compatibilidad, los clientes y el estado de los pedidos.
6. **Pagos y correos de confirmación:** Integrar una pasarela de pago de prueba para simular transacciones y enviar el resumen del pedido por correo electrónico.
7. **Opiniones verificadas:** Habilitar un apartado de valoraciones para que únicamente quienes hayan adquirido un producto puedan puntuarlo y dejar una reseña.

---

## 3. Marco teórico-metodológico

### Disciplinas involucradas

| Disciplina | Aplicación en el proyecto CoreBit |
| :--- | :--- |
| **Desarrollo en entorno cliente** | Creación de la interfaz interactiva, filtros dinámicos, carrito y validaciones en el navegador. |
| **Desarrollo en entorno servidor** | Implementación de la lógica de negocio, autenticación, reglas de compatibilidad y gestión de pedidos. |
| **Bases de datos** | Diseño y consulta del modelo relacional de productos, especificaciones, compatibilidades, usuarios y pedidos. |
| **Diseño de interfaces** | Establecimiento de la estructura visual, jerarquía de la información técnica y diseño adaptativo (*responsive*). |
| **Seguridad** | Protección de credenciales, gestión de sesiones y permisos, y validación de entradas de usuario. |
| **Despliegue** | Preparación y publicación de la aplicación en un entorno accesible para pruebas y defensa final. |
| **Comercio electrónico** | Modelado de catálogos, carritos de compra, control de inventario y ciclo de vida de los pedidos. |

### Metodología

El desarrollo seguirá un enfoque iterativo e incremental dividido en cinco fases:

* **Análisis:** Definición de requisitos funcionales y no funcionales (rendimiento, seguridad, etc.), identificación de actores y casos de uso diarios.
* **Diseño:** Planificación del modelo de datos, arquitectura entre componentes del sistema y prototipado de pantallas y flujos de navegación.
* **Desarrollo por fases:** Construcción progresiva priorizando las funcionalidades troncales: autenticación y roles, catálogo con filtros, comprobador de compatibilidad, carrito/pedidos y panel de administración.
* **Pruebas:** Verificación funcional, de integración, usabilidad y seguridad para cada rol, combinando pruebas automatizadas con revisiones manuales documentadas.
* **Despliegue:** Publicación de la aplicación en un entorno en la nube para su uso real y redacción de la memoria y manuales finales.

---

## 4. Recursos

### Planificación temporal

El cronograma abarca **28 semanas** (de noviembre a mayo), organizadas en 5 bloques principales y 18 tareas:

| ID | Fase / Tarea | Sem. Inicio | Sem. Fin | Duración (Sem.) | Peso (%) | Estado |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **1** | **1. ANÁLISIS Y DISEÑO** | **1** | **5** | **5** | **16%** | **Completado** |
| 1.1 | Definición de requisitos, actores y casos de uso | 1 | 2 | 2 | 5% | Completado |
| 1.2 | Modelo de datos (E-R) y arquitectura del sistema | 2 | 4 | 3 | 5% | Completado |
| 1.3 | Prototipos de interfaz y flujos de navegación | 4 | 5 | 2 | 6% | En curso |
| **2** | **2. DESARROLLO ITERATIVO** | **6** | **21** | **16** | **60%** | **Pendiente** |
| 2.1 | Autenticación, registro y gestión de roles | 6 | 8 | 3 | 8% | Pendiente |
| 2.2 | Catálogo técnico, categorías y búsqueda con filtros | 9 | 12 | 4 | 16% | Pendiente |
| 2.3 | Carrito de compra persistente y gestión de pedidos | 13 | 15 | 3 | 14% | Pendiente |
| 2.4 | Comprobador de compatibilidad de componentes | 16 | 18 | 3 | 12% | Pendiente |
| 2.5 | Panel de administración (productos, stock y pedidos) | 19 | 21 | 3 | 10% | Pendiente |
| **3** | **3. PRUEBAS Y CORRECCIÓN** | **21** | **25** | **5** | **12%** | **Pendiente** |
| 3.1 | Pruebas funcionales y de integración por rol | 21 | 22 | 2 | 5% | Pendiente |
| 3.2 | Pruebas de usabilidad (*responsive*) y seguridad | 23 | 24 | 2 | 4% | Pendiente |
| 3.3 | Corrección de errores (*bugs*) y optimización | 24 | 25 | 2 | 3% | Pendiente |
| **4** | **4. DESPLIEGUE Y DOCUMENTACIÓN** | **24** | **27** | **4** | **9%** | **Pendiente** |
| 4.1 | Configuración del servidor y despliegue en producción | 25 | 26 | 2 | 5% | Pendiente |
| 4.2 | Elaboración de la memoria final y manuales | 24 | 27 | 4 | 4% | Pendiente |
| **5** | **5. DEFENSA FINAL** | **27** | **28** | **2** | **3%** | **Pendiente** |
| 5.1 | Preparación de presentación y defensa del proyecto | 27 | 28 | 2 | 3% | Pendiente |
| — | **TOTAL PROYECTO COREBIT** | **1** | **28** | **28** | **100%** | **2/18 tareas** |

### Tecnologías

* **Frontend:** `HTML5`, `CSS3` y `JavaScript`.
* **Backend / Lógica de aplicación:** `JavaScript` (`Node.js`).
* **Base de datos:** `MySQL` / `PostgreSQL`.

### Entorno de desarrollo

* **Equipo y sistema operativo:** Ordenador con conexión a internet y sistema operativo Windows.
* **Editor / IDE:** Visual Studio Code.
* **Gestión de bases de datos:** DBeaver / MySQL Workbench / pgAdmin.
* **Control de versiones:** Git y GitHub / GitLab.

### Datos de prueba

La base de datos se poblará mediante *scripts* de carga (*seeders*) y datos ficticios estructurados para simular un catálogo realista de componentes informáticos, precios, niveles de stock y reglas de compatibilidad, garantizando en todo momento que no se emplean datos personales reales:

```sql
-- Ejemplo conceptual de carga de datos de prueba (Seeder)
INSERT INTO categorias (nombre, slug) VALUES
('Procesadores', 'procesadores'),
('Placas Base', 'placas-base'),
('Memorias RAM', 'memorias-ram'),
('Fuentes de Alimentación', 'fuentes-alimentacion');
```

---

## 5. Presupuesto

### Presupuesto académico

* **Durante el curso (`0 €`):** Sin coste económico, al emplear software libre, herramientas abiertas y planes gratuitos para estudiantes.
* **En producción real (`60 € – 240 € / año`):** Estimación anual en caso de despliegue comercial en internet, cubriendo alojamiento web o servidor VPS, registro de dominio, almacenamiento de imágenes y servicios externos de envío de correo o pasarela de pago.

### Alcance esperado

1. **Primera versión (MVP — lo esencial):**
   * Registro e inicio de sesión según el rol de usuario.
   * Catálogo técnico con búsqueda y filtros.
   * Comprobador básico de compatibilidad entre componentes clave.
   * Carrito de compra, gestión de pedidos y panel sencillo de administración.
2. **Siguientes mejoras:**
   * Pasarela de pagos en entorno de pruebas.
   * Envío automático de confirmaciones de pedido por correo electrónico.
   * Sistema de reseñas y valoraciones verificadas por compra.
3. **Crecimiento a futuro:**
   * Soporte multimarca o apertura de la plataforma a otros vendedores (*marketplace*).
   * Motor de recomendaciones basado en el historial de navegación o compras.
   * Generación automática de facturas y comparador avanzado de múltiples productos en paralelo.

---

## 6. Bibliografía

* **HTML:** [MDN Web Docs — HTML](https://developer.mozilla.org/es/docs/Web/HTML)
* **CSS:** [MDN Web Docs — CSS](https://developer.mozilla.org/es/docs/Web/CSS)
* **JavaScript:** [MDN Web Docs — JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript)
* **MySQL:** [Documentación oficial de MySQL](https://dev.mysql.com/doc/)
* **PostgreSQL:** [Documentación oficial de PostgreSQL](https://www.postgresql.org/docs/)
* **Normativa de protección de datos:** [RGPD — Reglamento (UE) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
* **Accesibilidad web:** [Pautas de Accesibilidad para el Contenido Web (WCAG) — W3C](https://www.w3.org/WAI/standards-guidelines/wcag/)