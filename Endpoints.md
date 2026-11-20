# Endpoints disponibles vs integrados

La documentación de la API está en <http://3.131.220.134:3000/docs>. Todas las llamadas pasan por `src/servicios/api.ts`, que:

- Llama a `/api/...`, que el proxy de Vite reenvía a la API.
- Envía las cookies HttpOnly de la sesión (`credentials: 'include'`).
- Renueva la sesión si venció.
- Traduce los errores de la API a mensajes claros.

**Integramos 33 de los 116 endpoints de la API (v0.4.3).** Los demás no tienen pantalla diseñada, son de administración o se descartaron por decisión técnica.

## Integrados

| Endpoint | Dónde se usa |
| --- | --- |
| `GET /libros` | Catálogo, búsqueda, filtros (varias editoriales y subgéneros a la vez) y carruseles del Home |
| `GET /libros/{id}` | Ficha de libro |
| `GET /libros/generos` | Filtro "Género" del Catálogo |
| `GET /libros/categorias` | Menú Catálogo del header |
| `GET /libros/{id}/relacionados` | "Te podría interesar" de la ficha |
| `GET /libros/{id}/resenas` | Reseñas de lectores y de libreros en la ficha |
| `GET /libros/{id}/recomendaciones-libreros` | "Te recomendamos este libro porque…" de la ficha |
| `GET /libreros` | Menú Descubre y cruce de reseñas con perfiles |
| `GET /libreros/{id}` | Perfil público del librero |
| `GET /libreros/yo` | Mi perfil de librero |
| `POST /libreros/{id}/preguntas` | "¿No sabes qué leer?" del perfil del librero |
| `GET /recomendaciones/destacadas` | "Recomendados de nuestros libreros" del Home |
| `POST /auth/login` | Modal de sesión y checkout |
| `POST /auth/registro` | Crear cuenta |
| `GET /auth/me` | Revisar la sesión al recargar |
| `POST /auth/refresh` | Renovar la sesión vencida (con la cookie `lcn_refresh`) |
| `POST /auth/logout` | Cerrar sesión |
| `POST /auth/verificar-email` | Verificar la cuenta desde el enlace del correo |
| `POST /auth/reenviar-verificacion` | "Reenviar correo" en los mensajes de verificación |
| `GET /carrito` | Carrito con sesión iniciada |
| `POST /carrito/items` | Agregar al carrito y pasar el carrito de invitado a la cuenta |
| `PATCH /carrito/items/{libroId}` | Cambiar cantidades |
| `DELETE /carrito/items/{libroId}` | Quitar un libro |
| `DELETE /carrito` | Vaciar el carrito después de comprar |
| `GET /listas-deseos/favoritos` | Favoritos de la cuenta |
| `POST /listas-deseos/favoritos/libros/{id}` | Guardar en favoritos |
| `DELETE /listas-deseos/favoritos/libros/{id}` | Quitar de favoritos |
| `POST /newsletter/suscripciones` | Newsletter del Home |
| `POST /cupones/validar` | Código de descuento del checkout |
| `POST /envios/cotizar` | Costo y días de envío del checkout |
| `GET /direcciones` | "Usar mi dirección guardada" del checkout |
| `POST /pedidos` | Crear el pedido con sesión iniciada, con una dirección guardada (`direccionId`) o guardando la nueva (`guardarDireccion`) |
| `POST /pedidos/invitado` | Crear el pedido como invitado |

## No integrados

| Endpoints | Motivo |
| --- | --- |
| `POST /pagos`, `POST /pagos/invitado`, `GET /pagos/pedido/{id}` | El diseño usa pasarelas externas (Webpay, Mercado Pago) y no un formulario de tarjeta. Conectarlas en su ambiente de pruebas es un posible desarrollo, sin compromiso ([Pendientes](Funcionalidades-y-pendientes)). El pedido queda pendiente de pago |
| `POST /libros/{id}/resenas`, `GET /resenas/mias` | "Dejar una reseña" no tiene diseño |
| `GET /pedidos`, `GET /pedidos/{id}`, seguimiento y cancelación | "Mi cuenta" no tiene diseño |
| `/auth/olvide-password`, `/auth/restablecer-password` | "Olvidé mi contraseña" no tiene diseño |
| `/auth/google`, `/auth/facebook` | Faltan las credenciales de Google y Facebook |
| `GET /libros/filtros` | Decisión técnica: entrega opciones de todo el catálogo (ver [Arquitectura](Arquitectura-y-decisiones-tecnicas#búsqueda-y-filtros)) |
| `/club-lectura` (13 endpoints) | Comunidad y club de lectura no tienen diseño |
| `GET /recomendaciones/para-mi` | El diseño del Home muestra recomendaciones de libreros, no personalizadas |
| `/libreros/{id}/seccion-curada`, `POST /libreros`, `PATCH /libreros/{id}`, seguir, recomendaciones y colecciones del librero | Administración del perfil del librero, sin diseño |
| `POST /newsletter/baja` | Sin pantalla para darse de baja |
| `POST /direcciones`, `PATCH /direcciones/{id}`, `DELETE /direcciones/{id}`, `POST /direcciones/{id}/predeterminada` | Administrar direcciones es parte de "Mi cuenta", que no tiene diseño. Las nuevas se guardan desde el checkout |
| `GET /libreros/{id}/preguntas`, `POST /libreros/{id}/preguntas/{preguntaId}/respuesta` | Responder preguntas es del panel del librero, sin diseño |
| `/imagenes` (3 endpoints), `GET /libros/{id}/imagenes`, `POST /libros/{id}/portada` | Administración de imágenes, sin diseño |
| `POST /libros`, `PATCH /libros/{id}`, `DELETE /libros/{id}`, `POST /libros/importar-isbn` | Administración del catálogo, sin diseño |
| `/usuarios` (6 endpoints), `/cupones` (administración), `/admin/reiniciar-stock` | Administración y rutas antiguas del Hito 1 |
| `GET /health` | Solo para comprobar la conexión durante el desarrollo |

## DTO

Los DTO copian lo que documenta Swagger. Cada servicio los transforma en los datos que usan las pantallas.

| Archivo | DTO |
| --- | --- |
| `src/tipos/api.ts` | `ErrorRespuestaDto`, `PaginadoDto` |
| `src/tipos/libro.ts` | `LibroResponseDto`, `GeneroDto`, `BuscarLibrosRequest` |
| `src/tipos/auth.ts` | `LoginRequestDto`, `RegistroRequestDto`, `RefreshTokenRequestDto`, `AuthResponseDto`, `UsuarioResponseDto` |
| `src/tipos/carrito.ts` | `AgregarItemRequestDto`, `ActualizarItemRequestDto`, `CarritoItemResponseDto`, `CarritoResponseDto` |
| `src/tipos/pedido.ts` | `CotizarEnvioRequestDto`, `CotizacionEnvioDto`, `DireccionDto`, `CrearPedidoRequestDto`, `CrearPedidoInvitadoRequestDto`, `PedidoResponseDto`, `PedidoInvitadoResponseDto`, `PedidoItemResponseDto`, `ValidarCuponRequestDto`, `CuponAplicadoDto` |
| `src/tipos/librero.ts` | `LibreroResumenDto`, `LibreroPerfilDto`, `LibroResumenDto`, `IndispensableResponseDto`, `ColeccionResponseDto`, `RecomendacionLibreroResponseDto` |
| `src/tipos/comunidad.ts` | `ResenaResponseDto`, `ResenasPaginadasDto`, `BuscarResenasRequest`, `ResumenCalificacionDto`, `ListaDeseosResponseDto`, `SuscribirNewsletterDto`, `SuscripcionResponseDto`, `CategoriaDto`, `GrupoCategoriasDto` |
