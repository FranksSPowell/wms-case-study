# ADR 0001 — Stock por movimientos

## Estado

Aceptada.

## Decisión

El stock no se implementará como una cantidad editable sin historia. El stock actual debe calcularse desde movimientos auditados o desde una proyección derivada de movimientos.

## Motivo

El sistema requiere trazabilidad, auditoría, control por lote, vencimiento, dueño de stock, ubicaciones, QR y futura RFID.

## Consecuencias

- Todo cambio de stock requiere movimiento.
- Los ajustes son movimientos con motivo.
- No se borran movimientos.
- Las vistas de stock deben ser calculadas o proyectadas.
