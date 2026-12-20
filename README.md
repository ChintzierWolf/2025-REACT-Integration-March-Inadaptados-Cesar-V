# 🔗 2025 REACT Integration March — Inadaptados (César Vázquez)

¡Bienvenido al repositorio **2025-REACT-Integration-March-Inadaptados-Cesar-V**! 🚀

Este repositorio documenta la etapa de **integración Full-Stack (MERN)** del curso **Inadaptados**, conectando un frontend en **React 19** con una API REST en **Node.js / Express 5 / MongoDB**. Además de los retos semanales de React (consumo de APIs, Context, formularios, testing, mocks y deploy), muestra la evolución de **GamezVazStore** desde su primera integración hasta una versión madura con **Zustand**, **TanStack Query**, **Zod**, **Helmet**, **Swagger**, **Vitest**, **Cypress**, CI y documentación de gobernanza.

---

## 📂 Estructura del Repositorio

El repositorio está organizado en **5 secciones principales** que reflejan la evolución técnica del proyecto y sus retos complementarios:

### 1. 🧩 `01.Project/` (Primera Integración Full-Stack)

Base inicial del e-commerce conectando backend y frontend:

- **`ecommerce-api/`:** API REST en **Express 5 + Mongoose 8 (ESM)** con 10 modelos, 11 controladores, 8 middlewares (`authMiddleware`, `isAdminMiddleware`, `rateLimiter`, `validators`, etc.), seed de productos/categorías (`npm run seedProducts`) y pruebas en **Vitest + Supertest** (`src/controllers/__tests__/`). Incluye `.env.example`.
- **`ecommerce-app/`:** SPA en **React 19 (Create React App) + React Router v7 + Axios** con Context API (`AuthContext`, `CartContext`, `ThemeContext`), formularios de dirección, servicios HTTP y `.env.example`.

### 2. 🧪 `02.CodeChallenge/` (Retos Semanales `01` – `10`)

Retos progresivos creados con **Create React App** (`@testing-library/*`), acompañados de sus especificaciones por sprint/semana y notas de reflexión:

| # | Proyecto | Carpeta spec / archivo | Tema / Sprint |
| :--- | :--- | :--- | :--- |
| **`01/`** | `pokedex_minimalista/` | `sprint-1/semana-1-pokedex-minimalista.md` | Consumo de datos y efectos (`REFLEXIONES.md`) |
| **`02/`** | `navegador_de_usuarios/` | `sprint-2/semana-2-navegador-de-usuarios.md` | Consumo de datos + `react-router-dom` (`reflexion.md`, `REFLEXIONES.md`) |
| **`03/`** | `el_club_secreto/` | `sprint-3/semana-3-el-club-secreto.md` | Autenticación y contexto (`reflecion.md`) |
| **`04/`** | `theme_switcher_context/` | `sprint-4/semana-4-theme-switcher-context.md` | Theme Switcher con Context API (`reflexiones.md` vacío) |
| **`05/`** | `generador_de_pizzas/` | `semana_5/semana-5-generador-de-pizzas.md` | Formularios y lógica (`REFLEXIONES.md`) |
| **`06/`** | `el_presupuestador_reduce/` | `semana_6/semana-6-el-presupuestador-reduce.md` | Formularios y lógica con `reduce` (`REFLEXION.md`) |
| **`07/`** | `el_test_inquebrantable/` | `semana_7/semana-7-el-test-inquebrantable.md` | Testing con **Vitest + jsdom** (`REFLEXION.md` vacío) |
| **`08/`** | `simulador_de_fallos_mocks/` | `seamana_8/semana-8-simulador-de-fallos-mocks.md` | Testing de fallos y mocks (`Pokedex.test.jsx`) |
| **`09/`** | `la_app_camaleon/` | `semana_9/semana-9-la-app-camaleon.md` | Variables de entorno / Deploy |
| **`10/`** | *(solo especificación)* | `semana_10/semana-10-mi-portafolio-express.md` | Deploy / Mi portafolio express *(sin carpeta de app)* |

### 3. 📘 `03.Learn/ProjectLearn/` (Práctica Intermedia y Apuntes)

Versión paralela de práctica del e-commerce acompañada de dos guías de sesión:

- **`ecommerce-api/` y `ecommerce-app/`:** Iteración intermedia sobre formularios de checkout (`CheckOutForm.jsx`, `FormField.jsx`, `checkoutModel.js`, `checkoutValidate.js`).
- [`Patron_de_inputs_controlados.md`](./03.Learn/ProjectLearn/Patron_de_inputs_controlados.md): Patrón de inputs controlados con `useFormReducer`, modelo y validación por secciones.
- [`vibeCoding_para_testing.md`](./03.Learn/ProjectLearn/vibeCoding_para_testing.md): Flujo de apoyo con agentes de IA para generar documentación y pruebas unitarias con Vitest + React Testing Library.

### 4. 🔁 `04.Review/` (Repaso de `useReducer` con Vite)

Dos proyectos construidos con **Vite 7 + React 19 + ESLint 9** (a diferencia de CRA en el resto del repo) enfocados en un gestor de presupuesto y gastos (`expenseReducer.js` con acciones `SET_BUDGET`, `ADD_EXPENSE`, `RESET`):

- **`parte_2_reducer/`:** Implementación base en Vite.
- **`repaso_parte_2_reducer/`:** Misma estructura añadiendo apuntes de clase en [`notes.md`](./04.Review/repaso_parte_2_reducer/notes.md).

### 5. 🎮 `05.Project/` (Proyecto Evolucionado: *GamezVazStore* Full-Stack)

Versión madura del e-commerce de videojuegos, consolas y accesorios desplegada en **Render + MongoDB Atlas**, con separación clara de responsabilidades, seguridad, testing automatizado y flujo SSDLC:

- **`ecommerce-api/`:**
  - Separa `app.js` de `server.js` para facilitar las pruebas.
  - Suma **`helmet`**, validación con **`zod`** (`src/schemas/`), documentación **Swagger** (`swagger-jsdoc`, `swagger-ui-express`) y `mongodb-memory-server`.
  - Suite automatizada en **Vitest**: **10 pruebas de integración** (`tests/integration/`) y **6 unitarias** (`tests/unit/`).
  - Guías operativas para desarrollo y pruebas en [`AGENTS.md`](./05.Project/ecommerce-api/AGENTS.md) y [`AGENTS.testing.md`](./05.Project/ecommerce-api/AGENTS.testing.md).
- **`ecommerce-app/`:**
  - Evoluciona de Context API a **`zustand`** (`authStore.js`, `cartStore.js`) y **`@tanstack/react-query`** (`src/hooks/` para productos, categorías, órdenes, reseñas, wishlist y checkout).
  - Añade pruebas **E2E con Cypress** (`cypress/e2e/auth.cy.js`, `cypress/e2e/checkout.cy.js`).
  - Incluye su propio [`README.md`](./05.Project/ecommerce-app/README.md), [`AGENTS.md`](./05.Project/ecommerce-app/AGENTS.md) y [`AGENTS.testing.md`](./05.Project/ecommerce-app/AGENTS.testing.md).
- **Documentación, Gobernanza y CI:**
  - **`.agent/`:** Roles especializados, `skills/`, `checklists/` (DoD y PR), plantillas y workflows de desarrollo.
  - **`docs/`:** [`INDEX.md`](./05.Project/docs/INDEX.md), [`BACKLOG_CONSOLIDADO.md`](./05.Project/docs/BACKLOG_CONSOLIDADO.md), [`GOVERNANCE.md`](./05.Project/docs/GOVERNANCE.md), `specs/FE-ADV-SEARCH.md` y `archive/` con 10 documentos históricos.
  - [`GUIA_AUDITORIA_REFERENCIA.md`](./05.Project/GUIA_AUDITORIA_REFERENCIA.md) y [`REPORTE_ANALISIS.md`](./05.Project/REPORTE_ANALISIS.md).
  - **`.github/workflows/test.yml`:** Pipeline de CI para `ecommerce-api` (Node 18.x / 20.x, `npm run test:coverage`).

---

## 🎯 Objetivos del Proyecto

1. Integrar un cliente **React 19** con una API REST **Express + MongoDB** manejando autenticación, carrito, checkout y estado global.
2. Adoptar prácticas modernas de calidad de software: validación con **Zod**, seguridad con **Helmet**, tests unitarios/integración (**Vitest**) y **E2E (Cypress)**.
3. Comparar el uso de **Context API + `useReducer`** frente a **Zustand + TanStack Query** en una aplicación real.
4. Estandarizar gobernanza, specs y checklists de entrega dentro de `05.Project/`.

---

## 🛠️ Requisitos y Uso del Repositorio

### Requisitos mínimos
- **Node.js** (v18+ / v20+ recomendado) y **npm**.
- **MongoDB** (local o Atlas) para ejecutar los backends de `01.Project` y `05.Project` *(los tests de `05.Project/ecommerce-api` usan `mongodb-memory-server`)*.

### Ejecución rápida (`05.Project`)

**Backend (`ecommerce-api`):**
```bash
cd 05.Project/ecommerce-api
npm install
# Configura tu archivo .env local (PORT, MONGODB_URI, JWT_SECRET, CORS_ORIGIN, etc.)
npm run dev
# Pruebas con cobertura:
npm run test:coverage
```

**Frontend (`ecommerce-app`):**
```bash
cd 05.Project/ecommerce-app
npm install
npm start
# Pruebas E2E con Cypress:
npm run cypress:open
```

*(Para `04.Review/*`, al ser proyectos Vite, usa `npm run dev`. Para `01.Project` y los retos `01`–`09`, usa `npm start` en CRA).*

---

## ⚠️ Notas y Pendientes Conocidos

- **Título anterior corregido:** El `README.md` previo tenía por error el nombre del repositorio `2025-React-March-Inadaptados-Cesar-V` (sin `Integration`).
- **Archivos `.env.example` faltantes en `05.Project/`:** A diferencia de `01.Project/` y `03.Learn/ProjectLearn/`, ni `05.Project/ecommerce-api/` ni `05.Project/ecommerce-app/` cuentan con `.env.example` (los `.env` locales sí están ignorados por Git).
- **Workflow de GitHub Actions:** `.github/workflows/test.yml` está ubicado dentro de `05.Project/` y no en la raíz del repositorio, por lo que GitHub Actions no lo disparará automáticamente desde este monorepo.
- **Inconsistencias y residuos por revisar:**
  - `05.Project/docs/INDEX.md` describe el frontend como **Vite**, aunque `package.json` usa **Create React App (`react-scripts 5.0.1`)** con React 19.
  - `03.Learn/ProjectLearn/ecommerce-api/src/` contiene archivos del frontend mezclados con los del backend.
  - `01.Project/ecommerce-api/` conserva `jest.config.js` y `babel.config.js` heredados aunque los scripts usan **Vitest**.
  - `02.CodeChallenge/10/` solo contiene la especificación `.md` (sin aplicación); `04` y `07` tienen archivos de reflexión vacíos (`0` bytes).
  - Typos y artefactos residuales: carpeta `02.CodeChallenge/08/seamana_8/`, `reflecion.md`, `Setttings.jsx`, duplicado `productService.js`/`productServices.js` en `01.Project`, carpeta vacía `05.Project/docs/-p/`, `05.Project/ecommerce-api/sync_log.txt`, `05.Project/ecommerce-app/fix-ids.cjs` y `server.lock.json` rastreados dentro de `.opencode/` en subcarpetas.
  - `05.Project/REPORTE_ANALISIS.md` contiene una URI de MongoDB Atlas con usuario visible (contraseña enmascarada con `***`).

---

_De la primera integración al despliegue full-stack con pruebas y arquitectura moderna._ 🚀
