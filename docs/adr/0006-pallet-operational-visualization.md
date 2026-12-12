# ADR 0006 — Visualización operacional 3D de pallets

## Estado

Aceptada (2026-06-10).

## Contexto

ADR 0005 estableció el mapa visual 2D para depósitos y la constitución (Principio VIII)
prohibía cualquier 3D en el MVP. El producto necesita ahora una forma de comprender la
composición física de un pallet (niveles, posiciones, contenido mixto) que el 2D plano
no comunica bien. Al mismo tiempo, no se quiere crear un gemelo digital del depósito ni
una segunda fuente de verdad del stock.

## Decisión

1. **El mapa general del depósito continúa siendo 2D.** ADR 0005 sigue vigente para
   depósitos, zonas, racks y ubicaciones.
2. **Se permite 3D únicamente para pallets y contenedores**, mediante una feature
   explícita del roadmap (014-pallet-composition-layout, 015-pallet-visual-model,
   016-interactive-pallet-3d-viewer).
3. **El modelo 3D es una proyección visual, no una fuente de stock.** El visor no
   calcula stock ni permite modificar cantidades directamente. Siempre representa
   información derivada de contenedores, contenidos, ubicaciones y movimientos
   auditados.
4. **Toda posición visual debe referenciar entidades reales del sistema**
   (`PalletLayoutTemplate`, `ContainerSlot`, `ContainerPlacement` → contenedores,
   líneas de stock y movimientos existentes).
5. **La vista 2D es obligatoria como fallback** para dispositivos con menor capacidad,
   accesibilidad o problemas de rendimiento. Ninguna operación puede requerir el 3D
   para completarse.
6. **Colores y estados deben provenir de reglas compartidas del backend o de un modelo
   de lectura canónico.** El color nunca es el único indicador: cada estado lleva texto,
   icono o patrón adicional.
7. **No se permite lógica de negocio exclusiva dentro del renderizador 3D.** El
   renderizador consume estados ya derivados; no deriva, valida ni decide.

## Nombres

- Nombre para el usuario: **Modelo visual del pallet**.
- Nombres funcionales internos: visualización 3D esquemática, vista isométrica del
  pallet, representación 3D del producto, visor 3D interactivo, visualización
  operacional 3D.

## Estados visuales canónicos

| Estado | Color funcional | Significado |
|---|---|---|
| Completo | Verde | Posición ocupada y datos válidos |
| Parcial | Amarillo/ámbar | Ocupación o información incompleta |
| Pendiente | Azul | Pendiente de revisión, confirmación o asignación |
| Bloqueado/alerta | Rojo | No disponible para operación normal |
| Vacío | Gris | Sin contenido asignado |
| Stock de tercero | Violeta complementario | Indicador de owner; no reemplaza el estado principal |

## Motivo

La visualización del pallet agrega comprensión operativa (qué hay, dónde está dentro
del pallet, qué falta, qué está bloqueado) sin reemplazar la operación ni duplicar el
stock. Limitar el 3D al pallet mantiene el costo de complejidad acotado y preserva las
decisiones de ADR 0001 (stock por movimientos), ADR 0003 (contenedor como ubicación
móvil) y ADR 0005 (mapa 2D).

## Consecuencias

- Modificar el Principio VIII de la constitución: la prohibición absoluta se reemplaza
  por la regla "mapa 2D; 3D solo para pallets/contenedores con feature explícita,
  fallback 2D y sin fuente de verdad del stock".
- Crear features 014 (composición/slots), 015 (vistas 2D + isométrica fija) y
  016 (visor interactivo) en ese orden estricto; 016 no comienza hasta cerrar 014 y 015.
- Un slot vacío no significa stock disponible; un contenido sin posición visual sigue
  siendo stock válido y se muestra como "sin posición asignada".
- Cambiar un producto de slot no cambia su ubicación warehouse ni su cantidad, salvo
  que una feature de movimiento explícita lo determine.
- El visor 3D se carga de forma diferida, detecta capacidad gráfica/preferencia de
  movimiento reducido y degrada automáticamente a las vistas de la feature 015.
