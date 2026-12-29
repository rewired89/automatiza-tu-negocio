# Demo Restaurante — Sistema de Pedidos (white-label)

Demo en vivo del producto "Pedidos en línea" (desde $495) de Automatiza Tu Negocio.

**Live:** https://rewired89.github.io/automatiza-tu-negocio/demos/restaurante/

Restaurant ficticio "La Sazón Latina": menú con fotos, carrito, checkout con
confirmación, toggle ES/EN, sección de info. Todo client-side, un solo
`index.html`, sin frameworks.

## Cómo re-usarlo para un cliente (5-10 min)

1. Abre `index.html` y edita SOLO el objeto `CONFIG` arriba del script:
   nombre, teléfono, platos (nombre/descripción ES+EN, precio, imagen o emoji).
2. Sube las fotos del cliente a `img/` (800px, <120KB cada una).
3. Ajusta textos del hero/horario/dirección en el HTML.
4. Push a `main` → GitHub Pages lo publica solo.

Eso es la venta: "esto es suyo con su menú y su logo, sin comisiones".

## Roadmap a producción (cuando haya cliente)

- Pedidos reales: envío del orden por SMS (Twilio) o email (Formspree/EmailJS)
- Pagos en línea: Stripe checkout
- Panel del dueño: ver pedidos del día, marcar "listo"
