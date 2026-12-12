# Guía MCP — Consultas inteligentes sobre el WMS

> 033 (gira B10): el MCP **consulta la API /v1 y cita la fuente — jamás "recuerda" números**.
> Interno primero (comerciales/administración); producto para clientes después, heredando
> el corte por dueño de stock de la API key.

## Cómo conectar Claude al WMS

1. En **Admin → Integraciones → API Keys**, crear una key de **solo lectura** con los scopes
   que la persona puede consultar: `stock:read`, `movements:read`, `dispatches:read`,
   `analytics:read`, `catalog:read`. Para un dueño de stock, restringir además por
   `stockOwnerIds` (ve SOLO su stock).
2. Configurar un servidor MCP HTTP genérico (o un conector custom) apuntando a la API con
   el header `X-Api-Key`.

## Endpoints que responden las preguntas reales de los comerciales (B8)

| Pregunta | Endpoint |
|---|---|
| "¿El cliente tal tiene stock?" | `GET /api/v1/stock?limit=500` (key restringida a ese dueño) |
| "¿Qué productos tengo del proveedor X?" | `GET /api/v1/products` + `GET /api/v1/stock?product_id=` |
| "¿Cuál es el producto con mayor rotación?" | `GET /api/v1/metrics/inventory_turnover` + `GET /api/v1/metrics` |
| "¿Hay stock disponible que venza pronto?" | `GET /api/v1/stock` (expiryDate en el DTO) — y el digest FEFO comercial ya lo empuja solo (031) |
| "¿Salió mi pedido?" | `GET /api/v1/dispatches?status=dispatched` |

## Reglas para el prompt del sistema del MCP

- Responder SOLO con datos devueltos por la API en esta conversación; si la API no lo sabe,
  decir "no lo sé".
- Citar el endpoint consultado en cada respuesta.
- Los errores `{code,message}` de la API se explican en lenguaje comercial, sin inventar.

## Costos

Las consultas MCP consumen créditos de IA del tenant (Admin → IA): límite soft 80% (aviso)
y hard 100% (el MCP responde "límite alcanzado" — la operación del depósito no se afecta).
