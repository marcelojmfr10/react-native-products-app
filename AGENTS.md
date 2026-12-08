# Expo HAS CHANGED

Read the exact versioned docs at https://docs.expo.dev/versions/v54.0.0/ before writing any code.

<!-- docs:arquitectura -->

# AGENTS.md — 11-products-app

App de productos con autenticación, cámara y edición contra API Teslo.

## Stack

- React 19.1.0
- React Native 0.81.5
- Expo 54.0.36
- TypeScript 5.9.2
- Zustand 5.0.15
- TanStack Query 5.104.0
- Expo Router 6.0.24
- Axios 1.20.0
- Formik 2.4.9

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `expo start` |
| `pnpm run reset-project` | `node ./scripts/reset-project.js` |
| `pnpm run android` | `expo start --android` |
| `pnpm run ios` | `expo start --ios` |
| `pnpm run web` | `expo start --web` |
| `pnpm run lint` | `expo lint` |

## Estructura

| Ruta | Contenido |
|---|---|
| `app/` | auth, (products-app), camera |
| `core/` | api, actions, interfaces |
| `presentation/` | auth, products, theme, store |
| `helpers/adapters/` | SecureStore |

## Arquitectura

- pantalla → hook (React Query) → action → axios; sesión en Zustand con token en SecureStore.

## Convenciones

- Expo Router: rutas por archivos en `app/`, layouts en `_layout.tsx`.
- TypeScript; componentes funcionales.
- Formularios con Formik.

## Precauciones

- URLs distintas para iOS y Android en `.env`.
- Backend `Nest/04-teslo-shop`.
- Variables de entorno: `EXPO_PUBLIC_STAGE`, `EXPO_PUBLIC_API_URL`, `EXPO_PUBLIC_API_URL_IOS`, `EXPO_PUBLIC_API_URL_ANDROID`. No versionar valores reales.

Más detalle en [README.md](./README.md).
