# Calculadora Ingeniería Económica

Aplicación web para resolver cálculos de ingeniería económica: interés compuesto, conversión de tasas, anualidades, amortización y ecuaciones de valor. Construida con Nuxt 4, Vue 3 y PrimeVue.

## Integrantes

- Erick Enrique Chaparro Martinez 20262678062
- Cristian Albeiro Angarita Velasco 20262678065
- Fredy Stiven Angarita Velasco 20262678059

## Estructura del código

El código de la aplicación vive en `app/` y sigue las convenciones de Nuxt 4:

- **`app/pages/`** — Rutas de la aplicación. Cada archivo es una página: interés/conversión de tasas, anualidades, amortización y ecuaciones de valor.
- **`app/components/`** — Componentes de interfaz.
  - Raíz: calculadoras principales (`AmortizationCalculator.vue`, `AnnuityCalculator.vue`, `CompoundInterestCalculator.vue`, `RateConverter.vue`, `ValueEquationCalculator.vue`).
  - `ui/` — Componentes reutilizables (inputs, selects, tablas, avisos).
  - `layout/` — Componentes de estructura, como la barra lateral.
- **`app/composables/`** — La lógica de negocio y los cálculos financieros. Cada `use*.ts` encapsula las fórmulas de un tema (interés compuesto, anualidades, amortización, conversión de tasas, ecuaciones de valor) y el estado compartido de la tasa.
- **`app/schemas/`** — Esquemas de validación (Zod) para los formularios de cada calculadora.
- **`app/constants/`** — Textos y configuración de navegación.
- **`app/utils/`** — Funciones auxiliares, como formateo de números y fechas.
- **`app/layouts/`** — Plantillas de página de Nuxt.
- **`app/themes/`** — Tema de PrimeVue.
- **`app/assets/css/`** — Estilos globales.
- **`public/`** — Archivos estáticos servidos tal cual (favicon, robots.txt).

Archivos de configuración en la raíz: `nuxt.config.ts` (configuración de Nuxt), `package.json` (dependencias y scripts), `tsconfig.json` (TypeScript).

## Requisitos

- Node.js
- pnpm

## Instalación

```bash
pnpm install
```

## Desarrollo

Inicia el servidor de desarrollo en `http://localhost:3000`:

```bash
pnpm dev
```

## Producción

Compila la aplicación para producción:

```bash
pnpm build
```

Previsualiza la compilación de producción localmente:

```bash
pnpm preview
```
