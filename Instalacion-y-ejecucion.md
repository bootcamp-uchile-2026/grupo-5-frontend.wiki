# Instalación y ejecución

El paso a paso completo, con las cuentas y los cupones de prueba, está en el [README del repositorio](https://github.com/bootcamp-uchile-2026/grupo-5-frontend#cómo-ejecutar-el-proyecto). Aquí va el resumen.

## Requisitos

- Node.js 20.19 o 22.12 en adelante (lo pide Vite 8).
- pnpm.

## Pasos

Todos los comandos se ejecutan dentro de la carpeta `react-app`.

1. `pnpm install`
2. Copiar `.env.example` como `.env`.
3. `pnpm run dev` y abrir <http://localhost:5173>.

## Variables de entorno

| Variable | Para qué sirve | Valor del equipo |
| --- | --- | --- |
| `VITE_API_URL` | URL base de la API, sin "/" al final | `http://3.131.220.134:3000` |

Si `VITE_API_URL` queda vacía, la aplicación funciona completa con datos de prueba locales (modo dummy). Sirve para trabajar cuando la API no está disponible y para probar sin crear datos en la base compartida. Vite lee el `.env` solo al arrancar.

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
