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
| Carrito, inicio de sesión, verificación del correo y confirmación para eliminar en alta fidelidad; sin las rutas del primer sitemap | #365 |
| Entrada del checkout con cuenta o invitado, retiro en tienda con información personal, segundo apellido, RUT validado, ciudad y código postal; contador del carrito como insignia | #367 |
| Repositorio ordenado: sin el sitio HTML del Hito 1 (queda en el tag hito-1), sin archivos generados y sin código sin uso | Orden-repo |

## Pendientes para la Entrega Final

| Pendiente | Depende de | Prioridad |
| --- | --- | --- |
| Sesión con cookies HttpOnly | Que la API entregue el token en una cookie (Backend) | Alta |
| "Dejar una reseña" (#325) | Diseño (UX) | Media |
| "Olvidé mi contraseña" | Diseño (UX) | Media |
| Probar la verificación del correo con un correo real | Que Backend envíe el enlace a `/verificar-correo?token=` | Media |
| Acceso con Google y Facebook | Credenciales de Google y Facebook | Baja |
| Mi cuenta: historial, seguimiento y cancelación de pedidos | Diseño (UX) | Media |
| Comunidad: Conversaciones, Reseñas Comunidad y Club de Lectura | Diseño (UX) | Baja |

**Posible desarrollo, sin compromiso: pago con pasarela.** LeeConNos es un proyecto educativo, así que hoy el pedido se crea en la API en estado pendiente de pago. El diseño del checkout ya incluye Webpay y Mercado Pago, y ambas pasarelas tienen un ambiente de pruebas gratuito, sin cobros reales. Lo evaluaremos si la pauta de la Entrega Final lo pide; requiere endpoints nuevos en Backend, porque `POST /pagos` simula un pago con datos de tarjeta.

## Para UX/UI

- **Diseños faltantes:** "Olvidé mi contraseña" y "Mi cuenta". "Dejar una reseña" queda fuera del Hito 3 por ser una acción posventa, y no hay formulario de tarjeta porque el diseño usa pasarelas externas.
- **Por responder:** la fila "Ahorro" del carrito (el carrito no trae el precio anterior) y los colores fuera del UI Kit.
- **Mensajes:**
  - La confirmación dice "¡Compra confirmada!" aunque el pedido queda pendiente de pago.
  - "¡Ya casi estás dentro!" anuncia un correo de verificación que aún no se envía.
- **Colores fuera del UI Kit:** usamos el token más cercano.
  - `#6e29d9` (anillo de carga) → `brand-primary-basic`.
  - `#f5fcf2` (degradado de la confirmación) → `green-success-50`.
  - `#fcfcfc` (tarjetas del perfil) → `neutral-50`.
  - `#808080` (fecha de las reseñas) → `neutral-500`.
- **Textos con errores de tipeo en el diseño:** van bien escritos en la app, por ejemplo "comezará", "Chille", "terminos", "Debito", "envio" y "¿No sabes que leer?".
- **Variante 3639:38538 del checkout:** la aplicamos a la sesión iniciada sin dirección guardada. Cómo llega el invitado a comprar lo define el video del flujo de UX: escribe su correo en "Comprar como invitado" y pulsa "Enviar" (#367).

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
- **Campos del checkout que la API no recibe:** segundo apellido, RUT, código postal y ciudad. UX los mantiene por ser un patrón de diseño, así que el formulario los pide y los valida, pero no se envían en el pedido. "Guardar mis datos para próximos envíos" no está implementado porque no tiene endpoint.
- **Filtros:** `GET /libros` acepta una sola editorial y un solo subgénero. Si aceptara varios, como `autores`, todo el filtrado quedaría en Backend.
- **Stock compartido:** cada pedido descuenta stock real de la base compartida. Conviene reiniciarla antes de la revisión del Hito.
