# LeeConNos — Aplicación Web

Wiki del repositorio Frontend de **LeeConNos**, la librería independiente con curaduría de libreros y club de lectura del equipo **Legión Atenea** (grupo 5, Taller de Bootcamps DCC, Universidad de Chile).

La aplicación está hecha con React 19, TypeScript y Vite. Sigue el diseño de alta fidelidad y el UI Kit de UX/UI en Figma, y está conectada con la API de Backend.

## Estado al Hito 3

- **Vistas en alta fidelidad:** Home, Catálogo, Ficha de libro, Perfil del librero, Checkout (cinco variantes y la entrada con cuenta o invitado y retiro en tienda), pantalla de espera de la compra y Confirmación.
- **Datos reales:** catálogo, búsqueda y filtros, carrito, sesión con JWT, favoritos, reseñas, libreros, newsletter, cupones, envío, pedidos, direcciones guardadas y preguntas al librero vienen de la API (33 endpoints integrados).
- **Pendiente para la Entrega Final:** activar la sesión con cookies HttpOnly (la web ya las envía; falta HTTPS en la API), "Dejar una reseña", "Mi cuenta" y las secciones de Comunidad. Conectar Webpay o Mercado Pago en su ambiente de pruebas queda como posible desarrollo, sin compromiso. El detalle está en [Funcionalidades y pendientes](Funcionalidades-y-pendientes).

## Páginas de esta wiki

| Página | Qué contiene |
| --- | --- |
| [Estado del Hito 3](Estado-del-Hito-3) | Cada requisito del Hito 3 para Frontend, su estado y dónde verlo |
| [Instalación y ejecución](Instalacion-y-ejecucion) | Requisitos, variables de entorno, comandos y cuentas de prueba |
| [Arquitectura y decisiones técnicas](Arquitectura-y-decisiones-tecnicas) | Estructura del código, sesión, carrito, rutas protegidas y decisiones tomadas |
| [Pantallas diseñadas vs implementadas](Pantallas-disenadas-vs-implementadas) | Pantallas y flujos de Figma, su nivel de fidelidad y lo pendiente |
| [Formularios](Formularios) | Formularios diseñados vs implementados y sus validaciones |
| [Endpoints](Endpoints) | Endpoints de la API disponibles vs integrados y los DTO |
| [Funcionalidades y pendientes](Funcionalidades-y-pendientes) | Lo completado, lo pendiente y las notas para UX/UI y Backend |

## Enlaces

- Repositorio: <https://github.com/bootcamp-uchile-2026/grupo-5-frontend>
- Diseño en Figma: <https://www.figma.com/design/JzdqSyqXuavHa5hV3zJIIT/Versi%C3%B3n-2---Figma>
- Documentación de la API (Swagger): <http://3.131.220.134:3000/docs>
