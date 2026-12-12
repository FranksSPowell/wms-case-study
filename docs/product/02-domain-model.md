# Modelo de dominio

## Principio general

El sistema separa producto, presentación, stock, contenedor, ubicación e identificación.

Esta separación permite operar simple y mantener trazabilidad.

## Producto maestro

El producto maestro define el artículo de forma general.

Datos simples:

- Código interno.
- Nombre.
- Unidad base.
- Si requiere lote.
- Si requiere vencimiento.
- Si se puede fraccionar.
- Si es peligroso.
- Si tiene reglas especiales.
- Estado.

El producto no define, por defecto, el cliente dueño del stock.

## Stock

El stock se define cuando ingresa mercadería o se genera una línea de stock.

Una línea de stock puede tener:

- Producto.
- Presentación.
- Cantidad en unidad base.
- Proveedor.
- Dueño del stock.
- Lote.
- Vencimiento.
- Estado.
- Contenedor.
- Ubicación.

## Presentación

Define cómo se agrupa un producto.

Ejemplo:

- Producto: Bidón X 1L.
- Presentación: unidad = 1 unidad.
- Presentación: caja x12 = 12 unidades.
- Presentación: pallet x40 cajas = 480 unidades.

La presentación evita que el operario cargue estructuras repetitivas.

## Contenedor

Un contenedor puede contener productos u otros contenedores.

Ejemplos:

```text
Pallet PLT-0001
 ├── 40 cajas agrupadas Producto X x12
 └── 15 bidones sueltos Producto Y
```

```text
Carga CARGA-0001
 ├── Pallet PLT-0001
 └── Caja BOX-0009
```

El pallet funciona como depósito móvil.

## Identificación

Un objeto puede tener uno o más identificadores.

Tipos:

- QR.
- Código de barras.
- RFID.
- Manual autorizado.

La identificación no debe estar acoplada a QR solamente. Debe permitir RFID futuro.

## Ubicación

Una ubicación puede ser exacta o general.

Ejemplos exactos:

- Rack A, columna 02, nivel 03.

Ejemplos generales:

- Depósito central, zona recepción.
- Piso temporal.
- Zona sin ubicación precisa.

## Relaciones clave

- Producto tiene muchas presentaciones.
- Producto puede tener muchas homologaciones.
- Producto puede tener atributos técnicos.
- Producto puede tener relaciones con otros productos.
- Contenedor puede tener productos o contenedores.
- Stock pertenece a un dueño.
- Stock puede estar dentro de un contenedor.
- Contenedor puede estar en una ubicación.
- Ubicación existe dentro de un mapa visual.
