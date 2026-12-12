# ADR 0003 — Contenedor como depósito móvil

## Estado

Aceptada.

## Decisión

Pallets, cajas y cargas se modelan como contenedores que pueden contener productos u otros contenedores.

## Motivo

La operación real mueve pallets y cajas, pero los documentos y reportes requieren productos reales consolidados.

## Consecuencias

- Un contenedor puede contener productos o contenedores.
- Un pallet puede ser mixto.
- Una carga puede contener pallets y cajas.
- El sistema debe poder descomponer contenedores en productos reales.
