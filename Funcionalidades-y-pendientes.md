# Funcionalidades y pendientes

## Completadas en el Hito 3

| Funcionalidad | Historia o tarea |
| --- | --- |
| Home, Catálogo y Ficha de libro en alta fidelidad | #288, #290, #291 |
| Perfil del librero en alta fidelidad, para todos los libreros | #359 |
| Checkout en alta fidelidad (cinco variantes), pantalla de espera y confirmación | #361 |
| Tokens de `tokens.css` alineados con el UI Kit | #288 |
| Ficha, libreros, Home, menús, newsletter y favoritos desde la API | #244 |
| Registro con nombre, apellido y novedades | #31 |
| Acceso según perfil: "Mi perfil de librero" solo para LIBRERO | HU-013, #332 |
| Favoritos guardados en la cuenta | HU-014 |
| Repositorio ordenado: sin el sitio HTML del Hito 1 (queda en el tag hito-1), sin archivos generados y sin código sin uso | Orden-repo |

## Pendientes para la Entrega Final

| Pendiente | Depende de | Prioridad |
| --- | --- | --- |
| Pago con tarjeta (`POST /pagos`). Hoy el pedido queda pendiente de pago aunque la confirmación dice "¡Compra confirmada!" | Diseño del formulario de tarjeta (UX) | Alta |
| Sesión con cookies HttpOnly | Que la API entregue el token en una cookie (Backend) | Alta |
| "Dejar una reseña" (#325) | Diseño (UX) | Media |
| "Olvidé mi contraseña" y verificación de correo | Diseño (UX) | Media |
| Acceso con Google y Facebook | Credenciales de Google y Facebook | Baja |
| Mi cuenta: historial, seguimiento y cancelación de pedidos | Diseño (UX) | Media |
| Pasar a alta fidelidad el Carrito (3388:56304) y el modal de inicio de sesión y registro (3408:8870) | Frontend | Alta |
| Comunidad: Conversaciones, Reseñas Comunidad y Club de Lectura | Diseño (UX) | Baja |
| Quitar las rutas del primer sitemap (`/descubrir`, `/recomendaciones`, `/biblioteca`), que ya no existen en el diseño | Frontend | Baja |

## Para UX/UI

- **Diseños faltantes:** formulario de tarjeta, "Dejar una reseña", "Olvidé mi contraseña", "Mi cuenta" y "Datos de quien retira" (invitado que retira en tienda).
- **Mensajes:**
  - La confirmación dice "¡Compra confirmada!" aunque el pedido queda pendiente de pago.
  - "¡Ya casi estás dentro!" anuncia un correo de verificación que aún no se envía.
- **Colores fuera del UI Kit:** usamos el token más cercano.
  - `#6e29d9` (anillo de carga) → `brand-primary-basic`.
  - `#f5fcf2` (degradado de la confirmación) → `green-success-50`.
  - `#0d6ff0` ("compra como invitado") → violeta.
  - `#fcfcfc` (tarjetas del perfil) → `neutral-50`.
  - `#808080` (fecha de las reseñas) → `neutral-500`.
- **Textos con errores de tipeo en el diseño:** van bien escritos en la app, por ejemplo "comezará", "Chille", "terminos", "Debito", "envio" y "¿No sabes que leer?".
- **Variante 3639:38538 del checkout:** no indica cómo un invitado llega a ese estado. La aplicamos a la sesión iniciada sin dirección guardada.

## Para Backend

- **Cookies HttpOnly:** hoy la sesión se guarda en el navegador (`localStorage`), incluido el refreshToken. Para cumplir con las cookies que pide el Hito, la API tiene que:
  - Entregar el token en una cookie HttpOnly.
  - Leer el refreshToken desde esa cookie.
  - Aceptar credenciales en CORS.
- **Datos que faltan en la API:**
  - Fotos de libreros (`fotoUrl` llega vacío) y de autores.
  - Ubicación del lector en las reseñas.
  - Direcciones guardadas de la cuenta.
  - Un id común entre la reseña y el perfil del librero.
  - Datos de prueba más completos (descripciones y reseñas más largas).
- **Campos del checkout del diseño que la API no recibe:** segundo apellido, RUT, código postal, ciudad y "Guardar mis datos para próximos envíos".
- **Filtros:** `GET /libros` acepta una sola editorial y un solo subgénero. Si aceptara varios, como `autores`, todo el filtrado quedaría en Backend.
- **Stock compartido:** cada pedido descuenta stock real de la base compartida. Conviene reiniciarla antes de la revisión del Hito.
