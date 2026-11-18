# Pantallas diseñadas vs implementadas

Diseño de referencia: [Figma, Versión 2](https://www.figma.com/design/JzdqSyqXuavHa5hV3zJIIT/Versi%C3%B3n-2---Figma).

## Nivel de fidelidad

- **Alta:** igual al diseño de alta fidelidad, medido a 1440 px y revisado en móvil (375 px).
- **Wireframe:** sigue el wireframe del Hito 2; no hay revisión contra un diseño de alta.
- **Video de UX:** no tiene frame en Figma; sigue el video del flujo que compartió UX.
- **Sin diseño:** la pantalla existe como "en construcción" o con una solución nuestra, anotada para UX.

## Pantallas

| Pantalla | Diseño (node en Figma) | Implementado | Fidelidad | Datos |
| --- | --- | --- | --- | --- |
| Home | 1547:5271 | Sí | Alta | API: carruseles de libros y recomendados de libreros |
| Header, menús y footer | Componentes globales | Sí | Alta | API: categorías del menú Catálogo y libreros del menú Descubre |
| Catálogo y búsqueda | 3516:28011 | Sí | Alta | API, incluidos filtros y orden |
| Ficha de libro | 3516:27850 | Sí | Alta | API: libro, recomendaciones y reseñas de libreros, reseñas de lectores y relacionados |
| Perfil del librero | 3516:27619 (Gregorio Samsa) | Sí, para todos los libreros | Alta | API: `GET /libreros/{slug}` |
| Mi perfil de librero | Mismo diseño | Sí | Alta | API: `GET /libreros/yo` |
| Carrito (panel bajo el ícono del carro) | 3388:56304 | Sí | Alta | API con sesión; local como invitado |
| Confirmación para eliminar un producto | 3416:25598 | Sí, en el carrito y el checkout | Alta | API: carrito y favoritos |
| Iniciar sesión (modal) y su estado de error | 3408:8870, 3408:8940 | Sí | Alta | API |
| Crear cuenta (modal) | Solo wireframe | Sí, con el estilo del inicio de sesión | Alta (estilo) | API |
| "¡Ya casi estás dentro!" | 3263:40035 | Sí | Alta | API: `POST /auth/reenviar-verificacion` |
| "¡Tu cuenta ya está lista!" y "No hemos podido verificar tu cuenta" | 3262:39965, 3263:39974 | Sí, en `/verificar-correo?token=` | Alta | API: `POST /auth/verificar-email` |
| Checkout: iniciar sesión | 1651:17178 | Sí | Alta | API |
| Checkout: sesión con dirección guardada | 3059:46245 | Sí | Alta | API: `GET /direcciones` y `direccionId` |
| Checkout: agregar una nueva dirección | 3493:17045 | Sí, con "Guardar mis datos" | Alta | API: `guardarDireccion` |
| Checkout: compra como invitado | 3478:29140 | Sí | Alta | API |
| Checkout: sesión sin dirección guardada | 3639:38538 | Sí | Alta | API |
| Checkout: "¿Cómo quieres continuar?" (con tu cuenta o como invitado) y aviso "Ya puedes realizar tu compra" | Video del flujo de UX | Sí | Video de UX | API |
| Checkout: retiro en tienda con "Información personal" | Video del flujo de UX | Sí | Video de UX | API |
| Pantalla de espera de la compra | 3495:18208 | Sí | Alta | — |
| Confirmación de compra | 1563:10247 | Sí | Alta | API: número de pedido y montos calculados por Backend |
| Pago con pasarela (Webpay, Mercado Pago) | Como medios de pago en el checkout | Posible desarrollo, sin compromiso | — | Necesita endpoints nuevos en Backend |
| Dejar una reseña | Sin diseño | No | — | `POST /libros/{id}/resenas` disponible |
| Mi cuenta | Sin diseño | En construcción | — | Pedidos, seguimiento y cancelación disponibles en la API |
| Comunidad (Conversaciones, Reseñas Comunidad y Club de Lectura) | Sin diseño | En construcción | — | Club de lectura disponible en la API |
| Pantallas angostas (responsive) | El diseño web es de escritorio; el diseño mobile corresponde a la app Mobile | Adaptación propia, revisada a 375 px | — | — |

Estados que agregamos aunque no estaban diseñados: carga, error con "Reintentar", "Sin stock", "Acceso denegado" y los mensajes de error de cada campo.

## Flujos

| Flujo | Estado |
| --- | --- |
| Inicio → Catálogo o búsqueda → Ficha → Carrito → Checkout → Espera → Confirmación | Implementado con la API. El pedido se crea pendiente de pago; la pasarela es un posible desarrollo |
| Checkout: elegir entre la cuenta o la compra como invitado (correo y "Enviar") | Implementado según el video de UX |
| Despacho a domicilio o retiro en tienda (con información personal y RUT) | Implementado |
| Código de descuento | Implementado |
| Crear cuenta → "¡Ya casi estás dentro!" → enlace del correo → cuenta lista o enlace vencido | Implementado. Falta confirmar con Backend el enlace que trae el correo (`/verificar-correo?token=`) |
| Favoritos desde tarjetas y ficha | Implementado, con sesión |
| Descubrir libreros → Perfil del librero | Implementado |
| Newsletter | Implementado |
| Dejar una reseña | Pendiente de diseño |
| Olvidé mi contraseña | Pendiente de diseño (la API ya tiene el servicio) |
| Acceso con Google o Facebook | Pendiente: faltan las credenciales de Google y Facebook |
| Mi cuenta (historial, seguimiento y cancelación de pedidos) | Pendiente de diseño |
| Comunidad: Conversaciones, Reseñas Comunidad y Club de Lectura | Pendiente de diseño |
