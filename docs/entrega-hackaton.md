# Entrega del hackatón (borrador)

Revisa y ajusta con tus propias palabras antes de enviar. Cada respuesta tiene máximo 800 caracteres.

## 1. Impacto en pedidos realmente entregados (609 caracteres)

Ataca las tres fugas que cuestan entregas: producto que se agota con la campaña encendida, clientes que se devuelven y vender por debajo del punto de equilibrio. En mi cuenta, 18 de 89 pedidos cerrados no se entregaron y 9 de esos 18 fueron perfumes de feromonas (67 % contra 86 % del resto). Hoy NO tengo medido que el sistema suba las entregas: es apoyo para decidir. Funciona hoy: las cuentas y la lectura de mi cuenta con el MCP. Simulado: el efecto en entregas. Plan: aplicar la regla de confirmar por WhatsApp los pedidos amarillos y rojos durante unas semanas y comparar la efectividad antes y después.

## 2. Resuelve un problema operativo real (574 caracteres)

Un dropshipper contra entrega pierde plata sin darse cuenta: no sabe a qué efectividad empieza a perder, se queda sin stock a media campaña y despacha pedidos que se devuelven (cada devolución cuesta flete de ida y de regreso). El sistema junta en una página la calculadora de efectividad mínima, el aviso de stock con proveedores de igual o menor costo y el semáforo de pedidos pendientes. Real: el problema sale de mi propia operación (110 pedidos, 21 cancelados, 18 sin entregar). Simulado: nada de lo anterior; sí falta validar el semáforo con pedidos pendientes nuevos.

## 3. Innovación y creatividad (579 caracteres)

Une en un solo sistema tres decisiones que normalmente se toman por separado y comparten los mismos números: cambiar el costo en la calculadora cambia la efectividad mínima del panel, la alerta de proveedores y el costo de una devolución en el semáforo. Cada regla muestra su evidencia y sus pesos se editan en modo Avanzado; hay modo Principiante. El perfil del comprador de Dropi entra como una señal más, tratando 0 y 0 como falta de datos y no como riesgo. Funciona hoy: calculadora, radar y panel. Simulado: el panel se probó con respuestas de ejemplo en el formato del MCP.

## 4. Uso efectivo de la IA y el MCP (599 caracteres)

Claude, con el MCP de Dropi, leyó mis 110 pedidos y el producto de 89 con get_order para encontrar los hallazgos, y probó list_products (stock y costo por proveedor) y get_customer_fingerprint_profile. El panel usa esas cuatro herramientas, todas de solo lectura: list_orders, get_order, list_products y el perfil del comprador. No muestra nombres, teléfonos ni direcciones, y no crea ni cancela pedidos. Funciona hoy: lectura real de mi cuenta el 10 de diciembre de 2026. Simulado: el panel completo dentro de claude.ai con el conector no lo he visto de punta a punta; sí con respuestas de ejemplo.

## 5. Viabilidad, claridad y demostración (565 caracteres)

Es HTML, CSS y JavaScript sin dependencias: se abre en el navegador o como Artifact de Claude con el conector de Dropi. Hay modo Principiante y Avanzado, README que explica cada módulo y cuenta, y un repositorio con prompts y hallazgos. Funciona hoy: calculadora, stock y semáforo con números escritos a mano; panel en vivo con el MCP conectado. Limitaciones: una sola cuenta de referencia, reglas con pesos de partida y no un modelo entrenado, y el panel mira como máximo 40 pedidos, 6 productos y 25 pendientes por carga. No usa pedidos de prueba ni crea pedidos.

## Guion del video (máximo 60 segundos, en español, sin datos de compradores)

1. **0-8 s.** "Vendo por Dropi con pago contra entrega. Pierdo plata por tres cosas: vender por debajo del punto de equilibrio, quedarme sin stock y despachar pedidos que se devuelven." Pantalla: el sistema con los números compartidos.
2. **8-22 s.** Calculadora: cambia el costo y muestra cómo sube o baja la efectividad mínima y la gráfica. "Con mis números necesito 72 %. Mi cuenta real va en 79,8 %."
3. **22-38 s.** Pulsa Conectar y actualizar. Muestra efectividad por transportadora y por rango de precio, con la línea de la mínima. Di en voz alta que solo lee mi cuenta y no muestra datos de compradores.
4. **38-50 s.** Stock: un producto en rojo y las alternativas de igual o menor costo. Pendientes: semáforo con número de pedido y motivos.
5. **50-60 s.** Cierre honesto: "Funciona hoy la lectura de mi cuenta y las cuentas. Está por demostrar que suba las entregas: voy a medirlo con la regla de confirmar los amarillos y rojos."

Antes de grabar: oculta nombres, teléfonos, direcciones, llaves y credenciales. Exporta en MP4 o MOV, máximo 200 MB y 1080p.
