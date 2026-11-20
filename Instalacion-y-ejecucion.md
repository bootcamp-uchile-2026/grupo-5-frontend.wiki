# Instalación y ejecución

El paso a paso completo, con las cuentas y los cupones de prueba, está en el [README del repositorio](https://github.com/bootcamp-uchile-2026/grupo-5-frontend#cómo-ejecutar-el-proyecto). Aquí va el resumen.

## Requisitos

- Node.js 20.19 o 22.12 en adelante (lo pide Vite 8).
- pnpm.

## Pasos

Todos los comandos se ejecutan dentro de la carpeta `react-app`.

1. `pnpm install`
2. `pnpm run dev` y abrir <http://localhost:5173>.

No hace falta configurar nada: la URL de la API viene en `react-app/.env.development`, que está en el repositorio.

## Variables de entorno

| Variable | Para qué sirve | Valor del equipo |
| --- | --- | --- |
| `VITE_API_URL` | Dónde llama la app a la API | `/api` (el proxy de Vite) |
| `API_DESTINO` | URL de la API a la que el proxy reenvía las llamadas, sin "/" al final. No llega al navegador | `http://3.131.220.134:3000` |

| Archivo | Se sube | Para qué sirve |
| --- | --- | --- |
| `react-app/.env.development` | Sí | Las dos variables para `pnpm dev` |
| `react-app/.env.production` | Sí | Las dos variables para `pnpm build` y `pnpm preview` |
| `react-app/.env.development.local` | No | Cambiar la URL solo en tu equipo; tiene prioridad sobre `.env.development` |
| `react-app/.env.example` | Sí | Variables documentadas y ejemplo del modo dummy |

- **La URL va en el repositorio** porque es pública (Swagger está abierto). Así, quien clona el proyecto ve los datos reales sin configurar nada.
- **Modo dummy:** con `VITE_API_URL=` vacía en `.env.development.local`, la aplicación funciona completa con datos de prueba locales. Sirve cuando la API no está disponible y para probar sin crear datos en la base compartida. Ese archivo se crea desde VS Code: con PowerShell (`Set-Content`) puede quedar con BOM y Vite no lee la variable.
- **Proxy:** la app llama a `/api/...` y Vite reenvía esas llamadas a `API_DESTINO`, para que la sesión con cookies HttpOnly funcione (ver [Arquitectura](Arquitectura-y-decisiones-tecnicas#sesión)).
- **Un `.env` anterior:** `.env.development` tiene prioridad sobre él. Un `.env.development.local` con la URL completa de la API se salta el proxy y la sesión no funciona: hay que borrarlo o dejar `VITE_API_URL=/api`.
- Vite lee estos archivos solo al arrancar.

## Backend

La web no incluye el código de Backend: consume la API desplegada. Su código está en el repositorio [grupo-5-backend](https://github.com/bootcamp-uchile-2026/grupo-5-backend) y su documentación, en [Swagger](http://3.131.220.134:3000/docs). No hace falta clonarlo para usar la web.

## Comandos

| Comando | Para qué sirve |
| --- | --- |
| `pnpm run dev` | Servidor de desarrollo |
| `pnpm build` | Revisa los tipos y genera la versión de producción en `dist/` |
| `pnpm preview` | Muestra en local la versión generada |
| `pnpm lint` | Revisa el código con Oxlint |

## Antes de probar con la API

- Cada pedido descuenta stock real de la base compartida por todo el equipo.
- La API funciona con `http://`. Si la aplicación se publica con `https://`, el navegador bloquearía las llamadas.
