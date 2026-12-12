# ADR 0002 — Producto separado del dueño de stock

## Estado

Aceptada.

## Decisión

El producto maestro no define normalmente el cliente dueño. El dueño se define en el ingreso, línea de stock, contenido de contenedor o movimiento.

## Motivo

Un mismo producto puede pertenecer a diferentes clientes o ser stock propio sin duplicar el maestro de producto.

## Consecuencias

- Crear entidad StockOwner.
- Validar dueño al usar stock.
- Permitir pallets con stock de varios dueños.
- Alertar si se usa stock de un cliente para otro.
