# ADR 0004 — Capa abstracta de identificación QR/RFID

## Estado

Aceptada.

## Decisión

QR, código de barras, RFID y lectura manual serán tecnologías de identificación asociadas a objetos del sistema mediante una capa común.

## Motivo

El MVP usará QR, pero el sistema debe crecer a RFID sin reescribir el modelo.

## Consecuencias

- Crear entidad Identification.
- Crear ScanEvent.
- Permitir varios identificadores por objeto.
- Permitir QR hoy y RFID mañana.
