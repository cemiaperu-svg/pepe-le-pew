# Pepe le Pew · Maison de Parfum

Tienda web de perfumes originales de diseñador (sin caja), con pedido directo por WhatsApp.

**Página pública:** https://cemiaperu-svg.github.io/pepe-le-pew/

## Cómo actualizar la tienda

Todo se edita en `index.html`, desde GitHub (botón del lápiz ✏️ → **Commit changes**). La página se actualiza sola en 1–2 minutos.

| Quiero cambiar… | Dónde está en `index.html` |
|---|---|
| Número de WhatsApp | `const WA='51941987041';` → número con 51 delante, sin espacios ni + |
| Precio de un perfume | En la lista `const P=[ ... ]`, el campo `price:` |
| Precio de tienda (tachado) | Campo `shop:` (pon `null` si no hay referencia) |
| Stock | Campo `stock:` (1, 2, …) |
| Quitar un perfume vendido | Borra su línea completa `{id:'...', ... },` |
| Notas o descripción | Campos `top`, `mid`, `base`, `fam`, `ideal` |

### Agregar un perfume nuevo
1. Sube la foto a la carpeta `img/` (formato .jpg, vertical 4:5, ej. 640×800).
2. Copia una línea de la lista `P`, cambia `id`, `img` (nombre del archivo sin .jpg), `g` (`'hombre'` o `'mujer'`), nombre, casa, notas y precios.

### Otros campos de cada perfume
- `ml`: tamaño del frasco · `caja`: `true` (con caja) o `false` (sin caja)
- `pers`: personalidad que transmite · `when`: cuándo usarlo
- `sold:true`: lo muestra como **Vendido** (sin botón de compra)

### Cambiar el video
Está en la sección `id="video"` de `index.html`. Reemplaza `img/anuncio-gentleman.mp4` (video vertical) y `img/anuncio-gentleman.jpg` (portada) por archivos con el mismo nombre.

El video de mujer está en la sección `id="video-ella"` y usa `img/anuncio-mujer.mp4` y `img/anuncio-mujer.jpg`. Muestra precios: si cambias alguno de esos seis perfumes, reemplaza el video.

### Logo animado y vista previa del link
- `img/logo-animado.webp`: animación al inicio de la página.
- `img/og-logo.jpg`: imagen que sale al compartir el link. Para volver a la de frascos y precios, cambia `og-logo.jpg` por `og.jpg` en las etiquetas `og:image` y `twitter:image` de `index.html`.

La lista de precios en PDF es `lista-de-precios.pdf`: reemplázala subiendo un archivo nuevo con el mismo nombre.
