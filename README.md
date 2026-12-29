# Automatiza Tu Negocio — Sitio Web

Live: https://rewired89.github.io/automatiza-tu-negocio/

Sitio blanco, ES primero con botón EN (arriba a la derecha). Un solo `index.html`,
sin build. Secciones:

- **Hero + demo** — la demo del restaurante vive en `demos/restaurante/`
- **Elige tu estilo** (`#estilos`) — 7 referencias visuales en `assets/style/`;
  el cliente toca una, el resumen se llena solo
- **Diseña tu estilo** (`#disenar`) — 9 paletas (5 comunes en gastronomía +
  4 diferentes), se editan en el array `PALETTES` del `<script>`
- **Experiencias** (`#experiencias`) — 2 referencias premium en `assets/experience/`
- **Solicitud** (`#pedido`) — formulario que arma un correo con todo lo elegido

## Editar

- Precios: busca `$495` en `index.html` (hero + mailto)
- Paletas: array `PALETTES` al final del archivo (nombre ES/EN + colores hex)
- Referencias de estilo: reemplaza archivos en `assets/style/` y el texto de
  cada `.style-card`
- Contacto real: busca `TODO-CONTACTO` — el correo aparece en mailto y footer.
  **El correo actual es marcador de posición.**

## Nota honesta

Las imágenes de `assets/` son referencias de estilo de Pinterest. El sitio lo
dice explícitamente al cliente; no las uses como si fueran trabajo propio.
