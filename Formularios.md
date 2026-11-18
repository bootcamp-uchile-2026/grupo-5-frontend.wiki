# Formularios diseñados vs implementados

- **Validación:** cada formulario guarda sus campos en el estado de React y valida antes de enviar. El error se muestra bajo el campo que corresponde.
- **Errores de la API:** se muestran como un mensaje claro, no como el código.

| Formulario | Diseñado | Implementado | Qué valida | Backend |
| --- | --- | --- | --- | --- |
| Iniciar sesión (modal y checkout) | Sí | Sí | Correo válido y contraseña | `POST /auth/login` |
| Crear cuenta | Sí | Sí | Nombre, apellido, correo, contraseña de al menos 8 caracteres, confirmación y términos | `POST /auth/registro` |
| Comprar como invitado (desplegable "Comprar como invitado" del checkout, botón "Enviar") | Sí, en el video del flujo de UX | Sí | Correo válido | `POST /pedidos/invitado` |
| Información de envío (despacho) | Sí | Sí | Nombre, primer apellido, RUT con dígito verificador, dirección, numeración, depto, región, comuna, ciudad y celular chileno; que la comuna tenga despacho. Segundo apellido y código postal son opcionales (el código postal, si se escribe, debe tener 7 dígitos) | `POST /envios/cotizar`, `POST /pedidos` |
| Información personal (retiro en tienda) | Sí, en el video del flujo de UX | Sí | Nombre, primer apellido, RUT con dígito verificador y teléfono; segundo apellido opcional | `POST /pedidos`, `POST /pedidos/invitado` |
| Método de envío y de pago | Sí | Sí | Aceptar los términos (el botón "Pagar ahora" queda gris hasta aceptarlos) | Va en el pedido |
| Código de descuento | Sí | Sí | Que el código exista, esté vigente y alcance el monto mínimo (lo valida Backend) | `POST /cupones/validar` |
| Buscador | Sí | Sí | Al menos 2 caracteres, igual que la API | `GET /libros?q=` |
| Filtros y orden del Catálogo | Sí | Sí | Precio mínimo menor o igual al máximo | `GET /libros` |
| Cantidad (ficha y carrito) | Sí | Sí | Entre 1 y el stock disponible, con un máximo de 10 | `/carrito` |
| Newsletter | Sí | Sí | Correo válido | `POST /newsletter/suscripciones` |
| ¿No sabes qué leer? (perfil del librero) | Sí | Sí. El lápiz del campo envía la pregunta, porque el diseño no tiene botón | Entre 10 y 1000 caracteres. Usa el nombre y el correo de la sesión; sin sesión abre el inicio de sesión, como dice la nota del diseño | `POST /libreros/{id}/preguntas` |
| Pago con tarjeta | No: el diseño usa pasarelas externas (Webpay, Mercado Pago) | No | — | `POST /pagos` (simulado) |
| Dejar una reseña | No | No | — | `POST /libros/{id}/resenas`, pendiente de diseño |
| Olvidé mi contraseña | No | No | — | `POST /auth/olvide-password`, pendiente de diseño |

## Campos de la dirección

Desde la API v0.4.0, el pedido recibe todos los campos del diseño del checkout.

- **Segundo apellido:** va dentro de `nombreReceptor`, junto al nombre y el primer apellido, como indicó Backend.
- **RUT, ciudad y código postal:** van en `direccion.rut`, `direccion.ciudad` y `direccion.codigoPostal`, con sesión y como invitado. El RUT se revisa con el dígito verificador (módulo 11) antes de enviar: `rutValido` en `src/utils/validacion.ts`.
- **"Guardar mis datos para próximos envíos":** casilla bajo el formulario de dirección nueva (Figma, node 3493:17610). Solo aparece con sesión y envía `guardarDireccion: true`.
- **"Usar mi dirección guardada":** las direcciones vienen de `GET /direcciones` y el pedido envía `direccionId` en vez de la dirección.
- **Retiro en tienda:** el RUT de quien retira se pide y se valida, pero no se envía, porque el pedido con retiro no lleva dirección.
- **No agregamos el campo E-mail del formulario de envío:** el correo ya se pide en la opción de invitado o viene de la cuenta.
