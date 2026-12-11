# Herramientas del MCP de Dropi que usa el sistema

Todas son de **solo lectura**. El sistema no usa `create_order`, `quote_shipping` ni ninguna herramienta que cree o modifique pedidos.

| Herramienta | Para qué | Detalles que importan |
|---|---|---|
| `list_orders` | Pedidos del período y pedidos pendientes | Máximo 90 días por llamada (`from` y `until` en `YYYY-MM-DD`); páginas de hasta 100 con `start`. Trae `order_id`, `status`, `city`, `total`, `shipping_company`, `created_at` y datos del comprador que el sistema no muestra. |
| `get_order` | Productos de un pedido | `items` con `product_id`, `product_name`, `qty`, `unit_price`. |
| `list_products` | Stock y costo | Con `get_stock` en `true`. `sale_price` es el costo para el dropshipper. `search` busca literal dentro del nombre: se usa una palabra exacta. Un producto con variaciones puede traer `stock` 0 arriba y unidades en las variaciones. |
| `get_customer_fingerprint_profile` | Perfil del comprador a partir del teléfono | Devuelve `delivery_probability` y `return_probability`. Ambas en 0 significa **sin datos**, no riesgoso. No suman 100. No se ramifica sobre las etiquetas de texto. |

Las respuestas llegan en texto tabulado (`items[N]{columnas}:` y listas con guiones), no siempre en JSON. El panel lee primero `structuredContent` si existe y, si no, interpreta ese texto.

## Notas

- Los estados que se usan: `ENTREGADO`, `DEVOLUCION`, `RECHAZADO`, `CANCELADO`, `PENDIENTE CONFIRMACION`, `PENDIENTE`.
- Las transportadoras que vi en `list_carriers`: VELOCES, ENVIA, INTERRAPIDISIMO, COORDINADORA, 99MINUTOS, TCC, JAMV-DRIVE, DEROCHA-EXPRESS, WIILOG.
- El conector puede perder la autorización a mitad de sesión; se reconecta en claude.ai, Configuración, Conectores.
