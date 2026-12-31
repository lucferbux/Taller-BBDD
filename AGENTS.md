# AGENTS.md · Taller-BBDD

Guía para agentes de código. `CLAUDE.md` solo importa este fichero: edita este.

## Qué es

Sesión 3 del Taller Proyecto Web: la API pasa a guardar los datos en MongoDB con Mongoose.

Documentación para alumnos: https://taller-threepoints-docs.netlify.app/docs/bbdd/intro

## Estructura

- `api/`: API en Express + TypeScript (`src/components`, `src/routes`, `src/config`; contrato en `swagger.json`)
- `ui/`: cliente en React + Vite + styled-components, con i18n (`src/locales`)
- `scripts/`: carga y volcado de datos en MongoDB (`mock*.json` son datos de ejemplo)

## Comandos

```bash
cd api
npm ci
npm run dev
npm run lint
npm run build
```

```bash
cd ui
npm ci
npm run dev
npm run lint
npm run build
```

Con Node 24 no pasa hoy: `npm run lint`. Ya fallaba antes de actualizar dependencias.

## Reglas

- Es material docente: prima que se entienda. No refactorices ni cambies de librería sin que se pida.
- `main` es el punto de partida de los alumnos y `final_version`, la solución. No mezcles la solución en `main`; los `TODO` son enunciados, no tareas pendientes.
- Los `.env` de este repo están versionados porque son parte del ejercicio: solo pueden llevar valores ficticios. Una credencial real (Atlas, Firebase, tokens) nunca se sube.
- Los tests y scripts de la API escriben en la base de datos configurada: comprueba que apunta a un MongoDB local antes de ejecutarlos.
- Dependencias: usa `npm ci` y sube siempre el `package-lock.json`. Dependabot agrupa las actualizaciones menores y las de seguridad; las mayores se revisan a mano.
- Antes de dar algo por hecho, ejecuta `lint` y `build` donde existan.
