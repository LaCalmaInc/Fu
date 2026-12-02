# FU Movement

Landing informativa para FU Movement, construida con Astro. Presenta el movimiento, la edición FU V — Renacer y enlaces al contenido oficial de YouTube e Instagram.

## Desarrollo

Requisitos: Node.js `>=22.23.4` y pnpm.

```sh
pnpm install
pnpm dev
```

La aplicación queda disponible en `http://localhost:4321`. Para generar la versión de producción:

```sh
pnpm build
pnpm preview
```

## Estructura

- `src/pages/index.astro`: contenido y estructura de la landing.
- `src/styles/global.css`: reset, tokens y componentes responsive.
- `public/fu-monster.svg`: marca gráfica usada como isotipo.

## Sistema visual

El sitio usa una capa permanente de FU basada en carbón, blanco y verde, con una capa editorial que puede cambiar con cada edición. Los tokens están organizados en tres niveles en `global.css`:

1. **Primitivos:** escalas `--fu-green-*` y `--fu-ink-*`, además de estados.
2. **Semánticos:** roles como `--color-primary`, `--color-surface` y `--color-text`.
3. **De componente:** tokens de botones y tarjetas (`--button-*`, `--card-*`).

El tema oscuro es el predeterminado. Los roles semánticos se pueden cambiar con `data-theme="light"` en el elemento raíz. La hoja también define foco visible, movimiento reducido y puntos de quiebre responsive.

## Contenido audiovisual

Las miniaturas se sirven desde YouTube y enlazan a los videos oficiales. Para actualizar la selección, editar el arreglo `videos` en `src/pages/index.astro`. Si se incorpora reproducción embebida, cargar el iframe solo tras la interacción del visitante para evitar solicitudes innecesarias al abrir la página.
