# Sistema Dropi

Un sistema para dropshippers de Dropi con pago contra entrega. Responde tres preguntas que se llevan la plata de una operación:

1. **¿A qué efectividad de entrega empiezo a perder?**
2. **¿Se me va a acabar el producto de mi campaña, y hay otro proveedor igual o más barato?**
3. **¿Qué pedido pendiente conviene confirmar antes de despachar porque puede devolverse o cancelarse?**

Hecho con Claude y el MCP de Dropi para el **Hackatón by Dropi** (4 al 14 de diciembre de 2026). Todo está en español, sirve para principiantes y avanzados (hay un selector de nivel) y no muestra datos de compradores.

> **Lo que funciona hoy y lo que no está demostrado** está al final de este archivo. Léelo antes de creerle al semáforo.

---

## Qué trae

| Módulo | Qué hace | Necesita el MCP |
|---|---|---|
| **Panel en vivo** | Lee tus pedidos de los últimos 90 días y muestra efectividad por transportadora y rango de precio, días de stock de tus productos más vendidos con alternativas de proveedor, y un semáforo para tus pedidos pendientes. | Sí |
| **Calculadora** | Con precio, costo, flete, flete de devolución y publicidad calcula la efectividad mínima para no perder y la ganancia por cada 100 pedidos. Trae referencias de una cuenta real. | No |
| **Stock y proveedores** | Días de stock = stock ÷ pedidos por día. Compara proveedores por costo y por efectividad mínima. | No (el panel lo llena solo) |
| **Clientes en riesgo** | Semáforo verde, amarillo y rojo por pedido, con reglas visibles y pesos editables. | No (el panel lo aplica a tus pendientes) |
| **Rutina del lunes** | Un prompt que le pide a Claude el resumen de la semana con el MCP. | Sí, vía Claude |

Los cinco módulos viven en una sola página (`index.html`) y **comparten los mismos números**: si cambias el precio de venta arriba, la calculadora, el radar y el panel se actualizan.

---

## Cómo funciona

```
                ┌──────────────────────────────────────────────┐
                │                 index.html                    │
                │  números compartidos: P, C, F, D, A, L        │
                │                                              │
  Tú escribes → │  Calculadora ─► efectividad mínima ──┐        │
                │  Stock/proveedores ─► días y mejor    │        │
                │  Clientes en riesgo ─► reglas y pesos │        │
                │                                      ▼        │
  MCP de Dropi ─►  Panel en vivo ◄──── usa la mínima y las reglas│
   (solo lectura)│   list_orders · get_order · list_products    │
                │   get_customer_fingerprint_profile            │
                └──────────────────────────────────────────────┘
```

### 1. La matemática (calculadora)

Por cada pedido despachado:

- Si se **entrega**: ganas `P − C − F`
- Si se **devuelve**: pierdes `F + Fd`
- Siempre pagas la publicidad `A`

Con `e` = efectividad:

```
resultado por 100 pedidos = 100 · ( e·(P − C − F) − (1 − e)·(F + Fd) − A )
efectividad mínima        = (F + Fd + A) / (P − C + Fd)
```

Con los valores de ejemplo (P 65.000, C 30.000, F 15.000, Fd 15.000, A 6.000) la efectividad mínima es **72 %**; a 80 % ganas $400.000 por cada 100 pedidos.

**Efectividad** = ENTREGADO ÷ (ENTREGADO + DEVOLUCION + RECHAZADO). Los CANCELADO y los pedidos en camino no cuentan.

### 2. Stock y proveedores

- `días de stock = stock ÷ pedidos por día`
- **Rojo** si quedan menos días que lo que tarda la reposición, **amarillo** si hay menos de reposición + 3 días, **verde** si hay más.
- Para cada alerta busca el mismo nombre en otros proveedores con **costo igual o menor** y stock para al menos reposición + 3 días, y calcula la efectividad mínima con ese costo.
- El costo para el dropshipper es el `sale_price` que devuelve `list_products`. Si un producto tiene variaciones, se usa el mayor entre el stock del producto y la suma de sus variaciones.
- Un nombre parecido **no prueba** que sea el mismo producto: el sistema lo dice y pide comparar fotos y descripción.

### 3. Semáforo de clientes

Cada señal suma puntos (los pesos se editan en modo Avanzado):

| Señal | Puntos |
|---|---|
| El cliente tuvo 1 devolución, rechazo o cancelación | +2 |
| Tuvo 2 o más | +4 |
| Cancelado repetido del mismo cliente y ciudad | +2 |
| Producto que entrega menos de 75 % en tu cuenta | +2 |
| Rango de precio donde tu efectividad es más baja | +1 |
| Dirección incompleta o sin referencia | +2 |
| Teléfono incompleto | +1 |
| Perfil de Dropi con 50 % o más de probabilidad de devolución | +3 |
| Perfil de Dropi con 20 % a 49 % | +1 |
| El cliente recoge en oficina de la transportadora | −1 |

**Verde** por debajo de 2 puntos (despacha), **amarillo** desde 2 (confirma por WhatsApp), **rojo** desde 5 (verifica antes de despachar). El panel en vivo aplica las señales que puede calcular solo: antecedentes del cliente en tu cuenta, teléfono incompleto y el perfil de Dropi.

El perfil viene de `get_customer_fingerprint_profile`. Si devuelve 0 y 0 se trata como **falta de datos**, no como cliente riesgoso, y nunca se infiere devolución como `100 − entrega`.

### 4. El panel en vivo

Al pulsar **Conectar y actualizar**:

1. `list_orders` trae los últimos 90 días (paginado de a 100).
2. Calcula efectividad total, por transportadora y por rango de precio, contra tu efectividad mínima.
3. Toma los pedidos de los últimos 30 días, usa `get_order` para ver sus productos (máximo 40 pedidos) y se queda con los 6 más vendidos.
4. `list_products` con `get_stock` para ver stock y costo; si hay alerta, busca alternativas.
5. `list_orders` con estado `PENDIENTE CONFIRMACION` y `PENDIENTE` (máximo 25) y `get_customer_fingerprint_profile` para cada uno.

Cada bloque falla por separado: si uno no responde, el resto se muestra y el aviso dice el motivo.

---

## Cómo usarlo

### Con el MCP (todo el sistema)

El panel en vivo funciona como **Artifact de Claude** con el conector de Dropi activo:

1. En claude.ai, conecta el MCP de Dropi (Configuración → Conectores). El conector debe llamarse **Dropi MCP**; si tiene otro nombre, cambia la constante `SERVER` al inicio del script del panel.
2. Crea un Artifact con el contenido de `index.html` y, al publicarlo, declara la capacidad `mcp` con estas herramientas: `list_orders`, `get_order`, `list_products`, `get_customer_fingerprint_profile`.
3. Ábrelo, acepta el permiso del conector y pulsa **Conectar y actualizar**.

### Sin el MCP (calculadora, stock, clientes)

Abre `index.html` en cualquier navegador o publícalo en GitHub Pages. El panel en vivo mostrará que necesita el conector; todo lo demás funciona con los números que escribes. Los prompts de las pestañas sirven para pegarlos en una conversación de Claude que ya tenga el MCP conectado (están también en [`docs/prompts.md`](docs/prompts.md)).

---

## Seguridad y privacidad

Reglas del hackatón que el sistema cumple:

- **Solo datos de tu cuenta.** No hay base de prueba: todo se lee de la cuenta real del usuario.
- **Sin datos de compradores.** No se muestran nombres, teléfonos, direcciones, llaves ni credenciales. Los teléfonos se usan en memoria para consultar el perfil y se descartan. La pantalla solo muestra número de pedido, valor y motivos.
- **Sin pedidos de prueba.** El sistema es de solo lectura: no usa `create_order` ni ninguna herramienta que cree, cancele o modifique pedidos. Los prompts lo prohíben de forma explícita.
- **Honestidad.** Abajo está lo que funciona hoy y lo que no.

El sistema no guarda datos de la cuenta en ningún lado. La calculadora recuerda en el navegador solo los números que escribiste.

---

## Qué es real y qué falta verificar

**Real**

- Las cuentas (margen, efectividad mínima, días de stock) son matemática exacta con los números escritos.
- Las referencias salen de **110 pedidos** de la cuenta del autor (abril de 2025 a diciembre de 2026; 89 cerrados: 71 entregados, 16 devueltos, 2 rechazados; 21 cancelados), leídos con el MCP. Detalle en [`docs/hallazgos.md`](docs/hallazgos.md).
- Probé con esa cuenta `list_orders`, `get_order`, `list_products` y `get_customer_fingerprint_profile` el 10 de diciembre de 2026.
- El panel se probó con respuestas simuladas en el mismo formato que devuelve el MCP: pestañas, números compartidos, cálculos, semáforo y que no aparezcan nombres ni teléfonos.

**Falta verificar**

- El panel en vivo **no se ha visto funcionar de punta a punta con el conector dentro de claude.ai**. Si falla, revisa el nombre del conector.
- El semáforo son **reglas de partida con pesos propios**, no un modelo entrenado, y la muestra es de una sola cuenta. No había pedidos pendientes el 10 de diciembre para probarlo en vivo.
- El perfil de Dropi se probó con 6 pedidos ya cerrados (apuntó bien en 4); ese perfil ya incluye esos pedidos, así que no demuestra que acierte en pedidos nuevos.
- **No está demostrado que el sistema suba las entregas.** Es apoyo para decidir. La prueba real es aplicar la regla de confirmación durante unas semanas y comparar la efectividad antes y después.
- Una sola cuenta y muestras pequeñas: úsalo como referencia, no como promesa.

---

## Estructura del repositorio

```
index.html              El sistema completo (los cinco módulos en una página)
modulos/
  calculadora.html      Solo la calculadora de efectividad
  radar.html            Stock, proveedores y clientes en riesgo
  panel.html            Solo el panel en vivo (necesita el MCP)
  recorrido.html        Análisis de mi recorrido en Dropi (110 pedidos)
docs/
  hallazgos.md          Qué encontré en mi cuenta y qué tan firme es cada hallazgo
  prompts.md            Prompts para usar con el MCP en una conversación de Claude
  mcp-herramientas.md   Qué herramientas del MCP se usan y para qué
  entrega-hackaton.md   Borrador de las respuestas del cuestionario y guion del video
```

Todo es HTML, CSS y JavaScript sin dependencias ni paso de compilación. La única fuente externa es Google Fonts.

## Hackatón by Dropi

Criterios: impacto en pedidos realmente entregados (35 %), resuelve un problema operativo real (20 %), innovación y creatividad (20 %), uso efectivo de la IA y el MCP (15 %), viabilidad, claridad y demostración (10 %).
