# Prompts para usar el sistema desde una conversación de Claude

Úsalos con el MCP de Dropi conectado. Cambia los valores entre corchetes por los tuyos. Ninguno crea, cancela ni modifica pedidos.

## 1. Medir tu efectividad real

```
Usa el MCP de Dropi. Trae mis pedidos de los últimos 90 días con list_orders.
Calcula mi efectividad = ENTREGADO / (ENTREGADO + DEVOLUCION + RECHAZADO). No cuentes los CANCELADO ni los pedidos que siguen en camino.
Mi efectividad mínima para no perder plata es [X %]. Dime si estoy por encima o por debajo y por cuántos puntos.
Muéstrame la efectividad por transportadora, por producto (usa get_order para ver el producto de cada pedido), por ciudad y por rango de precio (hasta 50 mil, 50 a 80 mil, más de 80 mil). Marca en rojo lo que esté por debajo de mi mínima y tenga al menos 8 pedidos cerrados.
Avísame si hay pedidos cancelados que se repiten con el mismo cliente y ciudad.
Para cada alerta, dime en una frase qué cambiar. No muestres nombres, teléfonos ni direcciones de compradores. No crees ni canceles pedidos.
```

## 2. Stock y proveedores

```
Usa el MCP de Dropi.
1. Con list_orders trae mis pedidos de los últimos 30 días y usa get_order para ver el producto de cada uno. Cuenta cuántos pedidos por día tuve de cada producto.
2. Con list_products (get_stock en true y search con una palabra exacta del nombre) revisa el stock actual de esos productos. Si un producto tiene variaciones, suma el stock de sus variaciones.
3. Calcula días de stock = stock ÷ pedidos por día. Marca como alerta los que tengan menos de [reposición + 3] días (mi proveedor tarda [reposición] días en reponer).
4. Para cada alerta, busca productos con el mismo nombre en otros proveedores (list_products con get_stock en true y search con una palabra exacta del nombre; el sale_price es mi costo) con costo igual o menor al actual y stock para al menos [reposición + 7] días. Muéstrame proveedor, costo, stock, diferencia de costo y la efectividad mínima para no perder con precio de venta [P], flete [F], flete extra por devolución [Fd] y publicidad [A] por pedido.
5. Un nombre parecido no prueba que sea el mismo producto: dime qué debo comparar (fotos, descripción) antes de cambiar. No cambies nada ni crees pedidos. No muestres datos de compradores.
```

## 3. Pedidos pendientes en riesgo

```
Usa el MCP de Dropi. Trae mis pedidos en estado PENDIENTE CONFIRMACION o PENDIENTE con list_orders.
Para cada uno revisa estas señales: (a) el mismo cliente tuvo devoluciones, rechazos o cancelaciones antes en mi cuenta; (b) hay un pedido cancelado del mismo cliente y ciudad en los últimos 15 días; (c) el producto tiene menos de 75 % de efectividad en mis últimos 90 días; (d) la dirección está incompleta o el teléfono no tiene 10 dígitos; (e) consulta get_customer_fingerprint_profile con el teléfono de cada pedido (customer_phone de list_orders) y usa solo delivery_probability y return_probability. Si ambas son 0, repórtalo como sin datos suficientes y no como cliente riesgoso. Nunca muestres el teléfono; (f) el cliente recoge en oficina de la transportadora.
Puntúa con los pesos de la tabla del README. Verde por debajo de 2 puntos, amarillo desde 2 (confirmar por WhatsApp antes de despachar), rojo desde 5 (verificar antes de despachar).
Muéstrame solo el número de pedido, el puntaje y los motivos. No muestres nombres, teléfonos ni direcciones. No crees, canceles ni modifiques pedidos.
```

## 4. Calibrar los pesos con tu historial

```
Usa el MCP de Dropi. Con mis pedidos cerrados de los últimos 6 meses (ENTREGADO, DEVOLUCION y RECHAZADO), calcula para cada señal (antecedentes del cliente, pedido cancelado repetido, producto, rango de precio, dirección incompleta, teléfono incompleto, recoge en oficina) el porcentaje de pedidos que no se entregaron cuando la señal estaba presente y cuando no. Muestra cuántos pedidos hay en cada grupo y marca los que tengan menos de 10.
Con eso, sugiere nuevos pesos para mi semáforo. No cambies nada. No muestres datos de compradores.
```

## 5. Rutina del lunes

```
Usa el MCP de Dropi y prepárame el resumen de la semana en una sola página.
A. Efectividad: con list_orders de los últimos 90 días calcula ENTREGADO ÷ (ENTREGADO + DEVOLUCION + RECHAZADO), sin contar CANCELADO ni pedidos en camino. Mi efectividad mínima es [X %]. Muéstrala por transportadora, por producto (usa get_order), por ciudad y por rango de precio, y marca lo que esté por debajo de mi mínima con al menos 8 pedidos cerrados.
B. Stock: revisa con list_products el stock de mis productos activos. Si no hay dato de stock, dilo. Alerta si quedan menos de [reposición + 3] días y busca el mismo producto con otro proveedor a costo igual o menor.
C. Pedidos por confirmar: de mis pedidos pendientes, dime cuáles tienen señales de devolución o cancelación (antecedentes del cliente, cancelado repetido, producto flojo, dirección o teléfono incompletos).
Cierra con las 3 acciones que más entregas me pueden recuperar esta semana. No muestres datos de compradores. No crees, canceles ni modifiques pedidos.
```
