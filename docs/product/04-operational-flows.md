# Flujos operativos

## Flujo: alta inicial de producto

1. Administrador crea producto.
2. Define unidad base.
3. Define lote/vencimiento.
4. Define fraccionamiento.
5. Define si es peligroso.
6. Crea presentaciones.
7. Crea homologaciones si existen.
8. Define atributos técnicos y sustitutos si corresponde.

## Flujo: crear presentación

1. Abrir producto.
2. Crear presentación.
3. Definir tipo: unidad, caja, pallet, bulto.
4. Definir equivalencia en unidad base.
5. Definir si puede abrirse.
6. Definir si requiere identificación individual.
7. Guardar.

## Flujo: recepción con pallet físico ya armado

1. Llega mercadería palletizada.
2. Operario descarga pallet.
3. Sistema crea pallet lógico.
4. Se asigna QR/RFID.
5. Se registra proveedor.
6. Se registra dueño del stock.
7. Se registra producto, cantidad, lote y vencimiento si existen.
8. Se confirma contenido.
9. Se ubica en rack, piso o zona temporal.
10. Se registra movimiento.

## Flujo: recepción armando pallet interno

1. Operario toma QR/RFID disponible.
2. Escanea identificador.
3. Sistema muestra pallet vacío.
4. Agrega productos, cajas o contenedores.
5. Registra proveedor y dueño de stock por línea.
6. Carga lote/vencimiento si corresponde.
7. Finaliza pallet.
8. Ubica pallet.
9. Sistema registra movimientos.

## Flujo: mover pallet

1. Operario toca Mover.
2. Escanea pallet.
3. Sistema muestra contenido y alertas.
4. Escanea ubicación destino.
5. Sistema valida ubicación.
6. Operario confirma.
7. Sistema registra movimiento.
8. Mapa visual se actualiza.

## Flujo: abrir caja

1. Operario escanea pallet o caja.
2. Toca Abrir caja.
3. Si la caja no existe individualmente, el sistema la crea.
4. Sistema muestra cantidad original.
5. Operario retira unidades o confirma saldo.
6. Caja queda abierta/parcial.
7. Se registra movimiento.

## Flujo: picking básico

1. Pedido entra manualmente o desde integración.
2. Sistema sugiere stock.
3. Operario recibe tarea.
4. Escanea ubicación.
5. Escanea pallet/caja.
6. Retira cantidad.
7. Confirma.
8. Sistema actualiza estado.

## Flujo: despacho

1. Se crea carga.
2. Operario escanea pallets/cajas.
3. Sistema valida contra pedido.
4. Muestra faltantes/sobrantes.
5. Supervisor finaliza.
6. Sistema genera orden de carga y remito interno.

## Flujo: inventario guiado

1. Supervisor selecciona zona/rack/depósito.
2. Sistema genera recorrido.
3. Operario escanea QR/RFID o confirma visualmente.
4. Sistema marca confirmado, faltante, sobrante o diferencia.
5. Supervisor revisa diferencias.
6. Se generan ajustes si corresponde.
