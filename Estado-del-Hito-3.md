# Estado del Hito 3

Requisitos de la Aplicación Web según el documento "Entrega - Hito 3", con su estado al cierre del hito.

## Interfaces y componentes

| Requisito | Estado | Dónde verlo |
| --- | --- | --- |
| Vistas Home, Catálogo, Ficha de producto, Carrito y Checkout | Listo, en alta fidelidad | [Pantallas](Pantallas-disenadas-vs-implementadas) |
| Componentes reutilizables a partir del UI Kit | Listo. Los colores, la tipografía, los radios y las sombras de `tokens.css` son los del UI Kit | [Arquitectura](Arquitectura-y-decisiones-tecnicas#ui-kit) |
| Formularios con sus validaciones | Listo para los formularios diseñados, incluido el RUT con dígito verificador. "Dejar una reseña" no tiene diseño, y el pago usa pasarelas externas, sin formulario propio | [Formularios](Formularios) |
| Navegación entre vistas | Listo | [Arquitectura](Arquitectura-y-decisiones-tecnicas#rutas) |
| Correspondencia con los flujos de UX/UI | Listo para el flujo de compra. Pendientes los flujos sin diseño | [Pantallas](Pantallas-disenadas-vs-implementadas#flujos) |

## Integración con Backend

| Requisito | Estado | Dónde verlo |
| --- | --- | --- |
| Consumo de servicios HTTP/REST | Listo: 33 endpoints integrados | [Endpoints](Endpoints) |
| DTO de request y response | Listo, en `src/tipos/` | [Endpoints](Endpoints#dto) |
| Búsqueda y filtros conectados a Backend | Listo, con `GET /libros` | [Arquitectura](Arquitectura-y-decisiones-tecnicas#búsqueda-y-filtros) |
| Principales funcionalidades de la API | Listo. El pago con pasarela queda como posible desarrollo, sin compromiso: el pedido se crea pendiente de pago | [Endpoints](Endpoints) |
| Manejo de respuestas y errores | Listo: los errores de la API se muestran como mensajes claros | [Arquitectura](Arquitectura-y-decisiones-tecnicas#errores) |

## Autenticación, autorización y estado

| Requisito | Estado | Dónde verlo |
| --- | --- | --- |
| Autenticación con los servicios de Backend | Listo: inicio de sesión y registro | [Arquitectura](Arquitectura-y-decisiones-tecnicas#sesión) |
| JWT | Listo, con renovación automática del token | [Arquitectura](Arquitectura-y-decisiones-tecnicas#sesión) |
| Sesión con cookies HttpOnly | **En curso.** El Frontend envía las cookies (`credentials: 'include'`) y cierra sesión con `POST /auth/logout`; la cookie funciona cuando la API use HTTPS. Mientras tanto se usa el header Bearer | [Pendientes](Funcionalidades-y-pendientes#para-backend) |
| Vistas protegidas según el perfil | Listo: "Mi cuenta" pide sesión y "Mi perfil de librero" pide el perfil LIBRERO | [Arquitectura](Arquitectura-y-decisiones-tecnicas#rutas-protegidas) |
| Carrito global con Zustand | Listo | [Arquitectura](Arquitectura-y-decisiones-tecnicas#carrito) |
| Carrito actualizable desde varias vistas | Listo: tarjetas, ficha, panel lateral y checkout | [Arquitectura](Arquitectura-y-decisiones-tecnicas#carrito) |

## Documentación

| Requisito | Dónde está |
| --- | --- |
| Wireframes diseñados vs implementados, con su fidelidad | [Pantallas diseñadas vs implementadas](Pantallas-disenadas-vs-implementadas) |
| Wireflows implementados o pendientes | [Pantallas diseñadas vs implementadas](Pantallas-disenadas-vs-implementadas#flujos) |
| Formularios diseñados vs implementados | [Formularios](Formularios) |
| Endpoints disponibles vs integrados | [Endpoints](Endpoints) |
| Funcionalidades completadas y pendientes | [Funcionalidades y pendientes](Funcionalidades-y-pendientes) |
| Decisiones técnicas | [Arquitectura y decisiones técnicas](Arquitectura-y-decisiones-tecnicas) |
