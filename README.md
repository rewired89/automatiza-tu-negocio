# Automatiza Tu Negocio — Landing Page

Landing page en español para vender apps y sistemas de automatización a negocios hispanos en EE.UU.

Un solo archivo: **`index.html`** — sin build, sin dependencias. Ábrelo en VSCode, edita, y mira cambios abriéndolo en el navegador.

## Antes de publicar (obligatorio)

Busca `TODO-CONTACTO` en `index.html` y reemplaza:

1. `(407) 555-0123` → tu número real de Google Voice (en el texto visible **y** en los `href="tel:+1..."`)
2. `hola@automatizatunegocio.net` → tu correo real (texto **y** `href="mailto:"`)
3. El link del portafolio técnico en la sección "Casos" si cambia de URL

## Ajustes comunes

- **Precios**: busca `desde $` — hay 4 servicios + la tarjeta del hero. Cambia los números a los tuyos.
- **Servicios**: cada servicio es un `<div class="svc">` en `#servicios`. Copia/pega un bloque para añadir uno nuevo.
- **Testimonios reales**: cuando tengas clientes, añade una sección después de `#sobre` con sus citas (nombre + negocio, con permiso escrito).
- **Colores**: todo está en `:root` arriba del `<style>` (`--accent`, `--teal`, `--bg`).

## Publicar gratis en GitHub Pages

```bash
# En Settings > Pages de este repo: Source = Deploy from a branch, Branch = main, / (root)
# Luego con dominio propio (automatizatunegocio.net):
# 1. Crea un archivo llamado CNAME con solo esta línea:
automatizatunegocio.net
# 2. En tu registrador (Namecheap/Cloudflare), apunta el dominio a GitHub:
#    A records -> 185.199.108.153 / .109.153 / .110.153 / .111.153
#    CNAME www -> rewired89.github.io
```

Sin dominio todavía, la URL gratis será `https://rewired89.github.io/<nombre-del-repo>/`.

## Reglas de trabajo

- Commit y push directo a `main`, sin branches extra (igual que el portafolio).
- No inventar testimonios ni resultados: nada de números o clientes que no existen.
