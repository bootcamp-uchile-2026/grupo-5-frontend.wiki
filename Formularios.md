# Formularios diseñados vs implementados

- **Validación:** cada formulario guarda sus campos en el estado de React y valida antes de enviar. El error se muestra bajo el campo que corresponde.
- **Errores de la API:** se muestran como un mensaje claro, no como el código.

| Formulario | Diseñado | Implementado | Qué valida | Backend |
| --- | --- | --- | --- | --- |
| Iniciar sesión (modal y checkout) | Sí | Sí | Correo válido y contraseña | `POST /auth/login` |
| Crear cuenta | Sí | Sí | Nombre, apellido, correo, contraseña de al menos 8 caracteres, confirmación y términos | `POST /auth/registro` |
| Comprar como invitado | Sí | Sí | Correo válido | `POST /pedidos/invitado` |
| Información de envío | Sí | Sí | Nombre, primer apellido, dirección, numeración, depto, región, comuna y celular chileno; que la comuna tenga despacho | `POST /envios/cotizar`, `POST /pedidos` |
| Datos de quien retira (invitado con retiro en tienda) | No, solución nuestra | Sí | Nombre, apellido y teléfono | `POST /pedidos/invitado` |
| Método de envío y de pago | Sí | Sí | Aceptar los términos (el botón "Pagar ahora" queda gris hasta aceptarlos) | Va en el pedido |
| Código de descuento | Sí | Sí | Que el código exista, esté vigente y alcance el monto mínimo (lo valida Backend) | `POST /cupones/validar` |
| Buscador | Sí | Sí | Al menos 2 caracteres, igual que la API | `GET /libros?q=` |
| Filtros y orden del Catálogo | Sí | Sí | Precio mínimo menor o igual al máximo | `GET /libros` |
| Cantidad (ficha y carrito) | Sí | Sí | Entre 1 y el stock disponible, con un máximo de 10 | `/carrito` |
| Newsletter | Sí | Sí | Correo válido | `POST /newsletter/suscripciones` |
| ¿No sabes qué leer? (perfil del librero) | Sí | Sí, sin envío | Máximo 500 caracteres | Backend no tiene este servicio |
| Pago con tarjeta | No | No | — | `POST /pagos`, pendiente de diseño |
| Dejar una reseña | No | No | — | `POST /libros/{id}/resenas`, pendiente de diseño |
| Olvidé mi contraseña | No | No | — | `POST /auth/olvide-password`, pendiente de diseño |

## Campos del diseño que no agregamos

El formulario "Información de envío" del checkout (Figma) incluye campos que la API no recibe.

`POST /pedidos` solo acepta el nombre de quien recibe, la calle, la comuna, la región y el teléfono. Para no pedirle al comprador datos que no se usan, estos campos quedaron fuera y anotados para Backend y UX:

- Segundo apellido, RUT, código postal y ciudad.
- La casilla "Guardar mis datos para próximos envíos", que además no tiene endpoint.
- El campo E-mail del formulario: el correo ya se pide en la tarjeta de invitado.
