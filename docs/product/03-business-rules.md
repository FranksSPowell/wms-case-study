# Reglas de negocio

## Producto y dueño del stock

El producto maestro no pertenece normalmente a un cliente. El dueño del stock se define al ingreso o en la línea de stock.

Ejemplo:

- Producto: Bidón detergente 1 litro.
- Ingreso: Proveedor X, dueño Cliente J, lote L123, cantidad 480.

## Proveedor

El proveedor tampoco debe ser un dato fijo único del producto. Un mismo producto puede ingresar desde distintos proveedores.

## Stock por movimientos

El stock no debe editarse directamente como número aislado.

Todo cambio debe registrar movimiento:

- Ingreso.
- Ubicación.
- Movimiento interno.
- Apertura de caja.
- Picking.
- Despacho.
- Ajuste.
- Bloqueo.
- Desbloqueo.

## Unidad base

Todo stock debe poder expresarse en unidad base.

Ejemplo:

- 1 caja x12 = 12 unidades.
- 1 pallet x40 cajas = 480 unidades.

## Pallets mixtos

Se permite mezclar en un pallet:

- Productos distintos.
- Cajas y productos sueltos.
- Lotes distintos.
- Vencimientos distintos.
- Stock de distintos clientes.

La mezcla se permite, pero el sistema debe alertar y controlar el uso posterior.

## Lote y vencimiento

Lote y vencimiento son configurables por producto.

Si un producto requiere lote o vencimiento pero el operario no lo puede ver, el sistema puede permitir continuar según configuración.

Debe generar estado:

- Pendiente de revisión.
- Disponible con datos incompletos.
- Bloqueado por falta de datos, si la regla lo exige.

## Stock de terceros

El sistema permite mezclar stock de distintos clientes, pero al usar stock debe validar el dueño.

Si se intenta usar stock de Cliente A para Cliente B:

- Mostrar alerta.
- Bloquear o pedir autorización.
- Auditar la excepción.

## Productos peligrosos

Un producto puede tener reglas especiales:

- Requiere zona especial.
- No puede mezclarse con determinados productos.
- Requiere autorización.
- Requiere documentación especial.
- Requiere condiciones de almacenamiento.

## Sustitutos

El sistema puede sugerir sustitutos por:

- Relación directa.
- Aprobación requerida.
- Mismo principio activo.
- Misma concentración.
- Misma familia.
- Regla por cliente.

No debe sustituir automáticamente sin regla.

## QR/RFID

Un pallet puede tener QR, RFID, ambos o no tener identificación individual.

Si no tiene identificación individual, debe estar asociado a una ubicación física con menor precisión de trazabilidad.

## Cajas

Las cajas no necesitan QR desde el inicio.

Pueden estar:

- Agrupadas sin identificación individual.
- Individualizadas con QR/RFID/código.
- Abiertas con saldo.

Si una caja se abre o se mueve sola, el sistema debe poder individualizarla.

## Remitos

El remito inicial debe mostrar artículos reales. El detalle de pallets debe poder aparecer como anexo configurable.

## Offline

El sistema puede operar offline parcialmente, pero las operaciones críticas deben requerir conexión o revisión posterior.
