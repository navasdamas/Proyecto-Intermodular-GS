# [Nombre del proyecto]: plataforma web de alquiler de parcelas de camping

**Autor:** Alejandro Moraga García
**Ciclo:** 2º Desarrollo de Aplicaciones Web (DAW) · IES Luis Carrillo de Sotomayor
**Curso:** 2026-2027

## 1. Descripción del proyecto

Aplicación web para que un camping real gestione el **alquiler de parcelas**
para caravanas, furgonetas y similares. Los clientes consultan la
disponibilidad, reservan y pagan con tarjeta desde la web. La gestión interna
(clientes y facturación) se hace en un CRM propio hecho con **Odoo**, que actúa
como backend y se conecta con la web mediante una API.

## 2. Objetivos

- Permitir alquilar parcelas online (solo alquiler, nunca venta).
- Aplicar tarifas según **temporada** (alta/baja) y según la parcela
  (con luz o sin luz, y su tamaño).
- Registrar clientes y generar facturas automáticamente en Odoo.
- Ofrecer una web **responsive** y accesible.

## 3. Requisitos

### 3.1 Funcionales

1. Registro e inicio de sesión de clientes.
2. Consulta de parcelas disponibles por fechas.
3. Reserva y pago con tarjeta.
4. Tarifas distintas por temporada y por tipo de parcela.
5. Registro de clientes y facturación en Odoo.

### 3.2 No funcionales

| Categoría | Requisito |
|---|---|
| Usabilidad | Interfaz clara y **responsive** (móvil, tablet, escritorio) |
| Accesibilidad | [completar, p. ej. contraste y navegación con teclado] |
| Seguridad | Protección frente a **inyección SQL** y [completar] |
| Rendimiento | [completar] |

## 4. Arquitectura y tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | HTML, CSS, JavaScript [completar] |
| Backend | Python (sin framework) |
| CRM / base de datos | Odoo |
| Comunicación | API [completar, p. ej. REST] |
| Despliegue | Web en la nube, Odoo en local |

```text
Cliente (navegador) --> Web (nube) --> API --> Odoo (local)
```

## 5. Planificación

| Fase | Fechas |
|---|---|
| Anteproyecto | 16/11/2026 - 04/12/2026 |
| Desarrollo del proyecto | 01/12/2026 - 27/05/2027 |
| Entrega | 04/06/2027 |

## 6. Cliente

Proyecto con **cliente real**: el propietario de un camping interesado en la
aplicación, que ha aportado los requisitos anteriores.

## 7. Enlaces

- [Odoo](https://www.odoo.com)
- [Repositorio del proyecto]([completar])