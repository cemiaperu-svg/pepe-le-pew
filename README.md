# Pepe le Pew · Maison de Parfum

Tienda web de perfumes originales de diseñador (sin caja), con pedido directo por WhatsApp.

**Página pública:** https://cemiaperu-svg.github.io/pepe-le-pew/

## Cómo actualizar la tienda

Todo se edita en `index.html`, desde GitHub (botón del lápiz ✏️ → **Commit changes**). La página se actualiza sola en 1–2 minutos.

| Quiero cambiar… | Dónde está en `index.html` |
|---|---|
| Número de WhatsApp | `const WA='51999999999';` → tu número con 51 delante, sin espacios ni + |
| Precio de un perfume | En la lista `const P=[ ... ]`, el campo `price:` |
| Precio de tienda (tachado) | Campo `shop:` (pon `null` si no hay referencia) |
| Stock | Campo `stock:` (1, 2, …) |
| Quitar un perfume vendido | Borra su línea completa `{id:'...', ... },` |
| Notas o descripción | Campos `top`, `mid`, `base`, `fam`, `ideal` |

### Agregar un perfume nuevo
1. Sube la foto a la carpeta `img/` (formato .jpg, vertical 4:5, ej. 640×800).
2. Copia una línea de la lista `P`, cambia `id`, `img` (nombre del archivo sin .jpg), `g` (`'hombre'` o `'mujer'`), nombre, casa, notas y precios.
