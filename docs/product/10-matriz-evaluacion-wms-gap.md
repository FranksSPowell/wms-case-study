# Matriz de Evaluación WMS — Re-evaluación honesta y plan "Rumbo a 5"

> Fuente: `WMS - Matriz de Evaluacion.docx` (secciones 4–12). **Re-análisis 2026-07-11**
> contra el código real post ola 5 (migraciones hasta 105, specs 025–033 implementadas).
> La evaluación anterior (2026-07-08, pre-gira) queda en el historial de git de este archivo.
>
> Escala: 1 = no existe · 2 = diseño/visión · 3 = parcial operable · 4 = cubierto con
> matices · 5 = cubierto completo. **Criterio de honestidad**: un 5 exige que un evaluador
> externo lo pueda comprobar en una demo sin explicaciones; "está el andamiaje" no es 5.

## Resumen ejecutivo

| Sección | 2026-07-08 | **2026-07-11** | Qué falta para el 5 (síntesis) |
|---|---|---|---|
| 4.1 Inputs para reporting | 3 | **4.3** | Cobertura de datos maestros (capacidades/dimensiones) + series históricas + doc publicada |
| 4.2 Gestión de inventario | 4 | **4.0** | Flujo "guarda vendida" nombrado + atributos custom por tenant |
| 4.3 Reglas logísticas | 3 | **4.8** | Ampliar el catálogo de políticas + simulación |
| 4.4 Planificación y despacho | 3 | **4.7** | Olas/batch de picking |
| 4.5 Medición y analítica | 2 | **3.7** | Series históricas, lead time por lote, sugerencias de ajuste |
| 4.6 Gestión de incidencias | 4 | **5.0** | — |
| 5.1 Arquitectura tecnológica | 3 | **4.3** | Publicar la documentación (decisión comercial) |
| 5.2 Integraciones específicas | 1 | **3.0** | Credenciales (bots) + primer partner ERP/CRM real |
| 6 Capacidades avanzadas | 2 | **3.8** | Forecast real + key de IA activa + hardware RFID |
| 7 Experiencia y usabilidad | 5 | **4.3** | Kit formal de capacitación + tenant de práctica |
| 8–12 Material comercial | — | **a producir** | Documentos, no código |

**Promedio evaluable: ~4.2** (era ~2.8 hace tres días). Los 5 que faltan se dividen en
tres familias: (a) **código** — ~25 días de desarrollo, especificados abajo; (b)
**insumos externos** — credenciales, partner, hardware: cero código, suben puntos solos;
(c) **documentos comerciales** (secciones 8–12).

---

## 4. Evaluación funcional detallada

### 4.1 Inputs para reporting y operación

| Requerimiento | Punt. | Por qué no es 5 | Qué falta |
|---|---|---|---|
| Datos de despacho, stock y capacidad | **4** | Despacho y stock: completos y transaccionales. Capacidad: implementada (posiciones + peso + snapshot diario en 2 unidades), pero el **%** de ocupación depende de que el tenant declare `capacity_positions`, y el m³ de que los productos tengan dimensiones (la bandera de completitud lo delata). El motor está; los **datos maestros** pueden no estar. | Pantalla de carga masiva de capacidades/dimensiones + indicador de cobertura ("X% de ubicaciones con capacidad declarada") que empuje a completar. |
| Tiempo real / near real-time | **5** | Stock 100% transaccional (nace de movimientos auditados), métricas on-demand, y webhooks salientes firmados con reintentos para consumidores externos. | — |
| Exportación / acceso BI | **4** | API `/v1` con keys+scopes (stock, movimientos, recepciones, despachos, catálogo, métricas ya calculadas con definición contractual), `updated_since` en todo, CSV de métricas (admin y /v1) y de trazabilidad. OpenAPI escrito. Pero la doc es **artefacto interno no publicado** y no hay **series históricas** de métricas (solo ocupación tiene snapshot). | S1 (historia de métricas) + S10 (portal de doc — la publicación es decisión comercial tuya). |

### 4.2 Gestión de inventario

| Requerimiento | Punt. | Por qué no es 5 | Qué falta |
|---|---|---|---|
| Clasificación de stock (consignación, propio, guarda vendida) | **4** | Propio, consignación, cuenta y orden y representación directa: de primera clase (`stock_owners` = entidad × régimen) con vista comercial desglosada por régimen. **"Guarda vendida"** se puede operar hoy (custodia + dueño cliente) pero **no existe como flujo nombrado**: no hay "vendí y queda en guarda" de un clic con cambio de titularidad auditado sin salida física. | S8 — flujo de guarda vendida (necesita tu definición de negocio primero). |
| Trazabilidad por lote | **5** | Lote en recepción → putaway → conteo → picking → despacho; timeline de trazabilidad filtrable por lote con export CSV; FEFO y alertas de vencimiento sobre lote. | — |
| Atributos extendidos en inventario | **3** | Atributos técnicos de producto (fijos de catálogo), sublíneas con lote/vencimiento, tags. No hay atributos **definibles por el tenant** ("SENASA", "N° de partida del cliente") visibles y filtrables en stock. | S4 — atributos custom por tenant. |

### 4.3 Reglas logísticas

| Requerimiento | Punt. | Por qué no es 5 | Qué falta |
|---|---|---|---|
| FIFO / FEFO | **5** | Política `stock_removal` (fefo/fifo + vida útil mínima) resuelta por especificidad; desvíos FEFO gobernados (allow/warn/block) y medidos (KPI de cumplimiento). | — |
| Configuración dinámica de reglas | **4** | Motor 027 operativo: 7 tipos de política (disponibilidad, salida, putaway, reposición, reserva, desvíos outbound, + duras de catálogo), instanciables por depósito/dueño/producto/cliente. El catálogo es **cerrado por diseño** (gobernanza: el admin parametriza, no programa) — pero hoy no cubre priorización de colas ni asignación de tareas, y no hay **simulación** ("¿qué pasaría si activo esto?"). | S12 — 2 tipos nuevos (priorización de pedidos, asignación) + modo simulación. |
| Modificación en runtime sin desarrollo | **5** | Todo por UI: crear/activar/suspender, vigencias, parámetros; cero deploy. Las reglas duras (dueño, vencido, bloqueado, reservado) son inmutables a propósito — eso es integridad, no limitación. | — |
| Múltiples reglas simultáneas | **5** | Precedencia por **especificidad** (producto+cliente > producto > dueño > depósito > default), nunca número de prioridad libre; toda decisión queda en `policy_decisions` (el "por qué hizo esto" siempre respondible); el último escalón es excepción gobernada del supervisor. | — |

**Respuesta a la pregunta del documento** (*limitaciones para modificar reglas una vez
configuradas*): las políticas del catálogo se modifican en runtime sin desarrollo, con
vigencia y auditoría. Las únicas reglas no modificables son las **duras estructurales**
(el stock de un dueño no se despacha para otro, no sale vencido/bloqueado/reservado-de-otro)
— y la de reservado admite excepción de supervisor auditada. Agregar un **tipo nuevo** de
política sí es desarrollo: decisión deliberada para que cada regla llegue testeada y
explicable, no un motor genérico donde el cliente se programa sus propios errores.

### 4.4 Planificación y ejecución de despacho

| Requerimiento | Punt. | Por qué no es 5 | Qué falta |
|---|---|---|---|
| Picking por ubicación (línea/nivel) | **5** | Órdenes multi-línea sobre el mapa real (zona/rack/columna/nivel/posición); sugerencia FEFO por ubicación; elegibilidad gobernada por política. | — |
| Optimización de recorridos | **4** | Serpentina generada sobre el mapa (901 ubicaciones reales), orden de recorrido aplicado en picking, putaway **y conteos** (fuente única), editor visual con trazado y reordenamiento manual. No es 5 porque **cada pedido recorre solo** — no hay olas/batch multi-pedido, que es donde el recorrido ahorra de verdad. | S5 — olas de picking. |
| Armado multi-ubicación | **5** | Multi-línea/multi-ubicación con verificación por escaneo, staging, despacho parcial con remanente auditado. | — |

### 4.5 Medición y analítica operativa

| Requerimiento | Punt. | Por qué no es 5 | Qué falta |
|---|---|---|---|
| Lead time recepción → despacho | **4** | Existen: ciclo de pedido (creación→despacho), dock-to-stock parcial (confirmación→putaway) y completo (llegada del camión→putaway), OTIF contra compromiso original. Falta el lead time **literal de la matriz**: recepción→despacho **del mismo lote/mercadería** (hoy son dos métricas separadas, no la vida completa), y las nuevas (OTIF/D2S-full) recién empiezan a juntar datos. | S2 — lead time por lote + "vida del lote" visible en trazabilidad. |
| Indicadores configurables | **4** | Catálogo de **14 métricas** con definición contractual, y por tenant: umbral, dirección, ventana, visibilidad y señal a torre. CSV para BI. No es 5 porque no hay **series históricas** (cada consulta recalcula la ventana; solo ocupación persiste) → no hay tendencias. | S1 — historia diaria de métricas + tendencia en tablero. |
| Ajustar reglas en base a métricas | **3** | El bucle existe pero es 100% manual: umbral superado → señal en torre → un humano decide tocar la política. No hay puente que diga "esta métrica viene mal por N semanas, **te sugiero este cambio concreto** en esta política". | S3 — sugerencias de ajuste de políticas generadas desde métricas (sobre el feedback loop de suggestions que ya mide acierto). |

### 4.6 Gestión de incidencias — **5 / 5 / 5**

Dos capas (señales automáticas + incidencias con decisión humana), catálogo cerrado de
tipos con severidad y **disposición obligatoria** al cerrar (estadística de causa raíz),
protocolos guiados para los críticos, adjuntos genéricos con captura offline marcada
(doble timestamp), reporte del operario en 2 taps, y asociación por `object_type/object_id`
a pedidos, contenedores, ubicaciones y despachos (incluidos los desvíos de picking, ya
unificados). No hay brecha contra lo que pide la matriz.

---

## 5. Integración y arquitectura

### 5.1 Arquitectura tecnológica

| Requerimiento | Punt. | Por qué no es 5 | Qué falta |
|---|---|---|---|
| Arquitectura abierta (APIs) | **4** | API pública `/v1` curada: keys por tenant con scopes mínimos y restricción por dueño de stock, rate limit distribuido, errores con códigos nombrados, contrato aditivo protegido por tests. No es 5 porque la superficie es deliberadamente **acotada** (lecturas + órdenes + ASN + external-refs) — un integrador exigente va a pedir más recursos. | Ampliar superficie a demanda del primer integrador real (el marco lo hace barato). |
| Documentación técnica | **4** | OpenAPI 3.1 completo (`docs/api/openapi.yaml`), manuales de conexión (LLM, WhatsApp, email, ERP, API, MCP), guía MCP, docs de arquitectura + ADRs. Es todo **interno**: no hay portal publicado ni ejemplos de código listos para copiar. | S10 — portal estático de doc (publicarlo es decisión comercial tuya). |
| Integración bidireccional | **5** | Entrante: órdenes y ASN idempotentes (Idempotency-Key obligatorio) con anti-eco. Saliente: webhooks firmados (HMAC), thin events, reintentos y log de entregas. `external_refs` + `updated_since` en todos los objetos = reconciliación posible sin rediseño. | — |

### 5.2 Integraciones específicas

| Sistema | Punt. | Por qué no es 5 | Qué falta |
|---|---|---|---|
| SAP / ERP | **3** | El **framework** está completo (conectores, ASN electrónico, OV entrante idempotente con fecha comprometida, external_refs, anti-eco). No hay ningún conector **específico probado contra un ERP real** — eso no se puede maquillar. | S11 (adaptador batch/archivo genérico → deja a SAP "a un mapeo de distancia") + un partner real para el conector definitivo. |
| CRM (Salesforce, etc.) | **2** | Integrable por API+webhooks (el CRM figura como restricción de diseño desde el día 1), pero no existe nada específico. | Caso de negocio + conector sobre 025; sin cliente que lo pida, no antes. |
| Bots / WhatsApp | **4** | Saliente **implementado de verdad**: driver Meta Cloud API + SMTP, suscripciones con opt-in, digest FEFO comercial ("vendelo primero"), enlaces firmados. No es 5 porque corre en modo `log` **hasta que cargues credenciales**, y no hay bot entrante (consultar por WhatsApp). | Credenciales Meta/SMTP (cero código). Entrante: futuro sobre MCP. |
| Otras plataformas | **3** | API genérica + keys con scoping por dueño de stock (el dueño consulta SU stock) cubren el caso genérico; no hay conectores hechos (ecommerce, TiendaNube). | Igual que CRM: primer caso real. |

**Respuesta a la pregunta del documento** (*cómo evitan la duplicación de datos*): cuatro
capas ya operativas — (1) `external_refs`: cada sistema externo registra su ID contra el
nuestro (upsert idempotente); (2) **Idempotency-Key obligatorio** en toda escritura pública
(reintentar = misma respuesta, jamás duplicado); (3) **anti-eco** en órdenes/ASN (lo que
entró por API no se re-emite como evento al sistema que lo mandó); (4) homologación de
productos + entidad comercial de tres niveles como maestro único de terceros. Más la
defensa interna anti-doble-submit (UNIQUE en BD + 23505→409 + dedupe de apiFetch).

---

## 6. Capacidades avanzadas (deseables)

| Requerimiento | Punt. | Por qué no es 5 | Qué falta |
|---|---|---|---|
| Modelos predictivos (IA) | **3** | Hay fundación real: slotting ABC con sugerencias medidas, importador de historia pre-WMS con procedencia, proyección de resumen histórico. Pero **no hay forecast**: nada predice demanda futura ni fecha de quiebre. Llamarlo "predictivo" hoy sería AI-washing — exactamente lo que este producto decidió no hacer. | S7 — forecast estadístico honesto (media móvil + estacionalidad) con fecha estimada de quiebre y sugerencia de reposición, medido en el tablero de acierto. |
| Recomendación inteligente de almacenamiento | **4** | Doble motor: cascada de putaway por políticas (cuarentena→consolidar→zona preferida→libre por recorrido, decisión auditada) + slotting ABC por rotación con tablero de acierto (anti AI-washing). No es 5 porque ignora **restricciones físicas**: peso máximo del nivel, Ti-Hi, compatibilidad química. | S6 — slotting/cascada con restricciones físicas. |
| Integración RFID / QR | **4** | QR omnipresente (todo el flujo operario). RFID: pool de tags con ciclo de vida, asociación masiva, puntos de lectura con triage (fantasmas), guardia de cuarentena, conciliación de armado, y apps de pistola (Geiger/barrido/puerta). No es 5 porque las **antenas fijas** esperan hardware — sin fierros no hay lectura automática real. | Hardware (tu decisión: comprar kit de prueba o esperar cliente con RFID). |
| Automatización de captura | **4** | Escanear→Verificar→Confirmar en todo el flujo; la foto del remito ES el hito de llegada; OCR de remitos con revisión humana integrado al alta de anuncios. No es 5 porque el OCR necesita la **key de IA activa** (hoy `AI_NOT_CONFIGURED`) y no hay captura por voz/peso/báscula. | Key de Anthropic en `/admin/platform-ai` (cero código). |

## 7. Experiencia operativa y usabilidad

| Requerimiento | Punt. | Por qué no es 5 | Qué falta |
|---|---|---|---|
| Facilidad de uso para operadores | **5** | Principio rector del producto: una tarea por pantalla, acciones al alcance del pulgar, el operario escanea/verifica/confirma (nunca escribe información compleja), advertencias en dos toques, motivos de catálogo. | — |
| Interfaz intuitiva | **5** | Design system unificado, componentes compartidos admin/operario (fuente única), mapa visual 2D, flujos guiados. | — |
| Capacidad de capacitación | **3** | La UX minimiza la curva y hay guía de pruebas + manuales técnicos, pero **no hay material de capacitación formal** (kit por rol, videos) ni un **entorno de práctica** donde un operario nuevo rompa cosas sin miedo. | S9 — kit de capacitación + tenant sandbox reseteable. |

## 8–12. Secciones documentales (no son código — a producir)

| Sección | Qué tenemos hoy | Qué falta producir |
|---|---|---|
| 8. Modelo de implementación | Metodología real y probada (Spec Kit, 33 specs, gates, diseño iterativo con el PO) | El **documento para clientes**: fases (relevamiento→maestros→piloto→go-live), tiempos tipo, recursos (1 admin del cliente + acompañamiento), riesgos (calidad de maestros, adopción) |
| 9. Costos | Modelo IA definido (créditos por tokens, tarifario, grants) | Pricing completo: licencia SaaS multi-tenant, implementación, soporte, integraciones, IA (el único ya resuelto) |
| 10. Referencias | — | Piloto documentado con métricas (la matriz acepta "casos similares" — un piloto propio con números reales es defendible) |
| 11. Roadmap y evolución | Roadmap interno completo + log de diseño + cadencia real demostrable en git | Versión pública de 2 páginas: hoy vs 6 meses, evolución IA, cadencia de releases |
| 12. Anexos | docs/architecture + ADRs + demo local completa | Diagrama de arquitectura presentable (1 lámina), video demo (guion: recepción con foto→OCR→putaway guiado→picking→despacho con reserva), ejemplo de integración (curl contra /v1 con el OpenAPI) |

---

## Plan de desarrollo "Rumbo a 5" — especificaciones

> Familia (a): código. Cada spec con alcance, criterio de aceptación (AC) y estimación.
> Orden propuesto por (valor para la matriz ÷ esfuerzo). Total: **~25 días**.

### Ola 6.1 — Analítica completa (cierra 4.5 → 5) · ~5.5 días

**S1 · Series históricas de métricas** (~2 d)
- Tabla `metric_history (tenant_id, metric_code, date, value, numerator, denominator)` con
  UNIQUE por día; captura **lazy** al computar (primer cómputo del día persiste el valor,
  sin cron — mismo patrón que los grants) + backfill manual desde el tablero.
- Tablero: sparkline/tendencia (últimos 30/90 días) junto a cada métrica; flecha de
  tendencia vs período anterior. API: `GET /v1/metrics/{code}/history` + CSV.
- AC: computar en dos días distintos deja dos puntos; el tablero muestra la curva; el CSV
  histórico baja con encabezado contractual.

**S2 · Lead time end-to-end por lote** (~1.5 d)
- Métrica `lot_lead_time`: promedio de (primer despacho del lote − confirmación de la
  recepción que lo originó), ventana configurable. En la pantalla de trazabilidad, al
  filtrar por lote: línea de "vida del lote" (recepción → putaway → picking → despacho con
  duración de cada tramo).
- AC: un lote de prueba muestra los 4 tramos con horas; lote sin despachar = noData.

**S3 · Sugerencias de ajuste de reglas por métricas** (~2 d)
- Analizador (acción manual "analizar" + lazy semanal): métrica con umbral superado ≥N
  veces en M días → crea `suggestion` (kind `policy_adjustment`) con diagnóstico y
  propuesta concreta ("Cumplimiento FEFO 72% por 3 semanas — revisá la política de salida
  de X o el nivel de aplicación del desvío"). Aceptar deep-linkea a la política; el
  tablero de acierto ya mide si las sugerencias sirven.
- AC: forzar una métrica bajo umbral 3 ventanas → aparece la sugerencia; aceptarla la
  registra y linkea.

### Ola 6.2 — Inventario y almacenamiento inteligente (4.2/6 → 5) · ~9 días

**S4 · Atributos extendidos por tenant** (~3 d)
- `attribute_definitions (tenant, entity: product|lot, code, label, type: text|number|date|select, options[])`
  administrable en maestros; valores en JSONB (`custom_attrs`) sobre producto y sublínea
  de recepción; visibles en la vista de stock y **filtrables**; incluidos en /v1 products.
- AC: crear atributo "N° SENASA" → cargarlo en una recepción → filtrarlo en stock → verlo
  por API.

**S6 · Slotting y cascada con restricciones físicas** (~2.5 d)
- La cascada de putaway y el slotting ABC pasan a respetar: `max_weight_kg` del nivel
  (peso del pallet vs límite), Ti-Hi/capacidad de la ubicación, y **incompatibilidad
  química** (atributo técnico existente): no sugerir ubicación en la misma celda/columna
  que un incompatible. Todo queda en el log de decisión ("descarté X por peso").
- AC: producto pesado no recibe sugerencia de nivel con `max_weight_kg` menor; el log
  explica el descarte.

**S7 · Forecast estadístico de demanda y quiebre** (~3.5 d)
- Sobre movimientos reales + `imported_history` (siempre distinguidos): media móvil
  ponderada + factor estacional mensual por producto → demanda diaria proyectada,
  **fecha estimada de quiebre** = stock comercial ÷ demanda, proyección 30/60/90.
  Sale como `suggestions` (kind `replenishment_forecast`) medibles en el tablero de
  acierto; la IA (LLM) solo redacta el porqué — el número es estadístico y auditable.
- AC: producto con venta constante → fecha de quiebre razonable; producto sin historia →
  "sin datos suficientes", nunca un número inventado.

### Ola 6.3 — Operación avanzada (4.4 → 5) · ~4 días

**S5 · Olas de picking (batch)** (~4 d)
- `picking_waves`: agrupar N pedidos compatibles (mismo depósito) → ruta única en
  serpentina con cantidades sumadas por ubicación → separación por pedido en preparación
  (el sistema dicta el split: "de estas 12, 7 al pedido A y 5 al B"). Respeta reservas,
  FEFO y elegibilidad por pedido.
- AC: 2 pedidos que comparten producto → una sola pasada por la ubicación; la preparación
  termina con 2 pedidos separados verificables.
- **Nota**: conviene ejecutarla DENTRO de la reescritura de picking (019) para no
  construirla dos veces.

### Ola 6.4 — Integración lista para vender (5.1/5.2) · ~4 días

**S10 · Portal de documentación API** (~1 d)
- Sitio estático (Redoc/Scalar) sobre `openapi.yaml` + manuales de conexión + ejemplos
  curl/JS listos para copiar. Queda **listo para publicar**; publicarlo es decisión
  comercial tuya (la spec 025 lo mantiene interno hasta que digas).
- AC: abrir el portal y ejecutar el ejemplo de `GET /v1/stock` con una key de prueba.

**S11 · Adaptador batch/archivo genérico para ERP** (~3 d)
- Import/export por archivo (CSV/JSON, carpeta vigilada o endpoint de upload): maestros de
  productos (vía homologaciones), OV entrantes (→ pedidos idempotentes por external_id),
  stock y despachos salientes. Deja cualquier ERP legado (incluido SAP por interfaz de
  archivos) a un mapeo de columnas de distancia, sin esperar partner.
- AC: archivo con 100 OV → 100 pedidos; re-procesar el mismo archivo → 0 duplicados.

### Ola 6.5 — Requieren tu definición primero (diseño de 14 puntos)

**S8 · Flujo "guarda vendida"** (~3 d tras definición)
- Venta que permanece en depósito: cambio de titularidad **sin salida física** (movimiento
  `ownership_transfer` auditado), el stock pasa al dueño cliente con marca "guarda
  vendida", visible como nivel propio en la vista comercial, y el snapshot de ocupación
  lo capta para facturar la guarda desde ese día.
- **Preguntas para vos**: ¿nace de un pedido despachado "sin retiro" o de una acción
  directa? ¿el cliente dueño ve ese stock por la API? ¿tarifa de guarda distinta?

**S12 · Catálogo de políticas ampliado + simulación** (~3 d tras definición)
- Dos tipos nuevos: priorización de cola de pedidos (por compromiso/cliente/antigüedad) y
  asignación de tareas (por zona/operario). Modo **simulación**: "si activo esta política,
  estos 12 pedidos de la última semana habrían salido distinto" (re-evaluación en seco
  sobre datos reales, sin tocar nada).

**S9 · Kit de capacitación + tenant de práctica** (~3 d, mitad documental)
- Tenant "sandbox" reseteable con seed rico (1 comando) + guías por rol con capturas +
  checklist de certificación del operario (recibir→ubicar→pickear→despachar sin ayuda).

### Familia (b) — Cero código: suben puntos con insumos tuyos

| Insumo | Sube | Punto |
|---|---|---|
| Key Anthropic en `/admin/platform-ai` | 6.4 → 5, activa OCR/IA | 5 min |
| Credenciales Meta WhatsApp + SMTP (manuales 02/03) | 5.2 bots → 5 (saliente) | env vars |
| Primer partner ERP | 5.2 SAP → 5 (con S11 hecho, es un mapeo) | comercial |
| Hardware antenas RFID (o kit de prueba) | 6.3 → 5 | compra |

### Familia (c) — Documentos comerciales (secciones 8–12) · ~4–5 días de escritura

1. Metodología de implementación para clientes (fases, tiempos, recursos, riesgos).
2. Modelo de costos (licencia, implementación, soporte, integraciones; IA ya definida).
3. Piloto documentado con métricas como referencia.
4. Roadmap público (2 páginas) + evolución IA + cadencia.
5. Anexos: 1 lámina de arquitectura, video demo (guion sugerido: foto de remito → OCR →
   putaway guiado → picking → despacho bloqueado por reserva → excepción), ejemplo /v1.

### Orden recomendado y totales

```
S1→S2→S3 (analítica, 5.5d) → S4 (3d) → S6→S7 (6d) → S10→S11 (4d)
S5 con la reescritura 019 (4d) · S8/S12/S9 tras tus definiciones (9d)
Documental (c) en paralelo (no bloquea código)
```

Con Ola 6.1–6.4 ejecutadas + los insumos de la familia (b), la matriz queda con **un solo
punto estructuralmente <5**: integraciones específicas sin partner real (CRM/otras), que
por definición necesita un cliente del otro lado.
