# Arquitectura y decisiones técnicas

## Estructura

```
react-app/
├─ .env.example          URL de la API (VITE_API_URL)
└─ src/
   ├─ App.tsx            Rutas, barra de navegación, carrito y modal de sesión
   ├─ paginas/           Una vista por ruta
   ├─ componentes/       Componentes y hooks reutilizables
   ├─ servicios/         Cliente de la API (api.ts) y un servicio por tema
   ├─ tipos/             DTO de la API y tipos de la aplicación
   ├─ estado/            Stores de Zustand (sesión, carrito, favoritos y modal de sesión)
   ├─ datos/             Datos de prueba y datos fijos (géneros, regiones, fotos del diseño)
   ├─ utils/             Formatos, validaciones y mensajes de error
   ├─ estilos/           CSS de cada vista y componente, y tokens del UI Kit
   └─ assets/            Logos, íconos e imágenes del diseño
```

**Las páginas no llaman a la API directamente.** Le piden los datos a un servicio (`src/servicios`), y el servicio decide si consulta la API o usa datos de prueba. Así:

- La URL de la API está en un solo lugar (`.env`).
- Todas las llamadas pasan por un solo archivo (`api.ts`).
- La aplicación funciona completa sin la API (modo dummy).

| Servicio | Temas |
| --- | --- |
| `catalogoServicio.ts` | Libros, géneros, categorías, ficha y relacionados |
| `authServicio.ts` | Inicio de sesión, registro, sesión y renovación del token |
| `carritoServicio.ts` | Carrito local (invitado) o de la cuenta |
| `checkoutServicio.ts` | Cupones, cotización de envío y pedidos |
| `libreroServicio.ts` | Perfiles de libreros, recomendaciones destacadas y recomendaciones de la ficha |
| `resenaServicio.ts` | Reseñas de lectores |
| `favoritosServicio.ts` | Lista de favoritos de la cuenta |
| `newsletterServicio.ts` | Suscripción al newsletter |

## Rutas

| Ruta | Vista | Acceso |
| --- | --- | --- |
| `/` | Home | Libre |
| `/catalogo` | Catálogo y búsqueda (`?q=`). Los filtros, el orden y la página quedan en la URL | Libre |
| `/ficha-libro?libro=<id>` | Ficha de libro | Libre |
| `/perfil-librero?librero=<slug>` | Perfil público de un librero | Libre |
| `/checkout` | Checkout | Libre: se puede comprar como invitado |
| `/confirmacion-compra` | Confirmación. Necesita los datos del pedido recién creado | Libre |
| `/mi-cuenta` | En construcción (sin diseño) | Requiere sesión |
| `/mi-perfil-librero` | Perfil del librero con sesión iniciada | Requiere el perfil LIBRERO |
| `/comunidad` | En construcción: sus tres opciones (Conversaciones, Reseñas Comunidad y Club de Lectura) aún no tienen diseño | Libre |
| `/verificar-correo?token=<token>` | Destino del enlace del correo de verificación: valida el token y abre el resultado sobre el Inicio | Libre |
| Cualquier otra | Página no encontrada | Libre |

El carrito (panel lateral) y el inicio de sesión y registro (modal) están disponibles en todas las vistas.

## Sesión

- **JWT:** el inicio de sesión y el registro usan `POST /auth/login` y `POST /auth/registro`. El token se envía en cada llamada privada.
- **Revisión al recargar:** se comprueba con `GET /auth/me` que la sesión siga vigente.
- **Renovación automática:** el token dura 2 horas y el refreshToken, 7 días. Si una llamada privada responde 401, se pide un token nuevo con `POST /auth/refresh` y se repite la llamada sin que el usuario lo note.
  - Si varias llamadas fallan a la vez, se renueva una sola vez.
  - Solo si la renovación también falla, se cierra la sesión y se abre el modal para volver a entrar.
- **Cerrar sesión:** `POST /auth/logout` invalida el refreshToken en la API. La sesión del navegador se cierra aunque la API no responda.
- **Cookies HttpOnly:** todas las llamadas van con `credentials: 'include'`, así que el navegador envía y recibe la cookie de sesión de la API (`lcn_refresh`). La cookie empieza a funcionar cuando la API use HTTPS; mientras tanto se mantiene el token en el header (`Authorization: Bearer`), como pidió Backend.
- **Dónde se guarda:** la sesión está en un store de Zustand persistido en `localStorage`. Cuando las cookies funcionen, el refreshToken dejará de guardarse ahí.

## Rutas protegidas

Las rutas privadas se envuelven en `RutaProtegida` (`src/componentes/RutaProtegida.tsx`):

- **Sin sesión:** abre el inicio de sesión y, al iniciarla, muestra la página.
- **Con perfiles (`roles={["LIBRERO"]}`):** con un perfil sin permiso muestra "Acceso denegado", igual que el 403 de la API.

El menú del usuario también cambia según el perfil: "Mi perfil de librero" solo aparece para la cuenta LIBRERO.

## Carrito

- **Store:** el estado global está en `src/estado/carritoStore.ts` (Zustand).
- **Desde dónde se actualiza:** las tarjetas de producto, la ficha ("Agregar al carrito" y "Comprar ahora"), el panel lateral (cantidades y eliminar) y el checkout (eliminar).
- **Sin sesión:** el carrito vive en el navegador.
- **Con sesión:** usa `/carrito` de la API.
- **Al iniciar sesión:** los libros que se agregaron como invitado pasan al carrito de la cuenta.
- **Al cerrar sesión:** el carrito se ve vacío, pero el de la cuenta queda guardado y vuelve al entrar de nuevo.

## Búsqueda y filtros

El Catálogo envía la búsqueda y los filtros a `GET /libros`, que filtra, ordena y pagina en una sola petición.

| Filtro | Parámetro de la API |
| --- | --- |
| Búsqueda | `q` (título, autor o ISBN, mínimo 2 caracteres) |
| Género | `genero` |
| Subgéneros (varios) | `subgeneros`, repitiendo el parámetro |
| Autores (varios) | `autores`, repitiendo el parámetro |
| Editoriales (varias) | `editoriales`, repitiendo el parámetro |
| Ofertas, formato y stock | `enOferta`, `formato`, `enStock` |
| Precio | `precioMin`, `precioMax` |
| Orden | `orden` |

Decisiones:

- **No usamos `GET /libros/filtros`:** entrega las opciones de todo el catálogo y mostraría valores sin resultados. Las opciones del panel se calculan con los libros de la búsqueda y el género actuales.

## Errores

`src/servicios/api.ts` convierte cada error de la API (`ErrorRespuestaDto`) en un `ErrorApi`. Su mensaje es un texto claro según el código (`src/utils/mensajesError.ts`), por ejemplo `STOCK_INSUFICIENTE` o `CUPON_VENCIDO`.

- Sin conexión, el error es `SIN_CONEXION`.
- Las vistas muestran estados de carga, de error con "Reintentar" y de contenido vacío.

## Otras decisiones

- **Pantalla de espera de la compra:** no tiene ruta propia; la muestra el checkout mientras se crea el pedido.
  - Si el pago falla, el formulario vuelve con los datos escritos y el error a la vista.
  - Recargar no crea un pedido duplicado.
  - Dura al menos 1,5 segundos para que no parpadee.
- **Perfil del librero como plantilla:** UX diseñó el perfil de Gregorio Samsa en alta, como caso representativo. Hay una sola vista que se llena con los datos de `GET /libreros/{slug}`, así que todos los libreros comparten el diseño.
  - Las fotos que faltan se reemplazan por iniciales o por una franja oscura.
- **Estrellas de los libreros en la ficha:** se combinan las recomendaciones (`/recomendaciones-libreros`) con las reseñas de tipo LIBRERO. La API no entrega un id común entre ambas, así que se cruzan por el nombre de pila.
- **Campos del diseño en el checkout:** están todos, porque UX los mantiene como patrón de diseño, y desde la API v0.4.0 se envían en el pedido. Ver [Formularios](Formularios).

## UI Kit

- **Tokens:** los de color, tipografía, radios, bordes y sombras están en `src/estilos/tokens.css` y coinciden con las variables del UI Kit de Figma.
- **Colores fuera del UI Kit:** cuando el diseño usa uno, tomamos el token más cercano y lo anotamos para UX.
- **Tipografía:** Lexend para la interfaz y Bree Serif para los títulos de marca.
- **Íconos:** salen de Bootstrap Icons (`src/componentes/Icono.tsx`) o se descargan de Figma cuando no hay equivalente.
