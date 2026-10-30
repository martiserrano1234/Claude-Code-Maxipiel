# Roadmap: Motor de Ventas — Meta, TikTok y Mayoreo

## Overview

Programa de crecimiento en cuatro fases para convertir en ventas reales y medibles los canales que hoy están desaprovechados: Meta Ads, TikTok Ads y la venta de mayoreo/proyectos. Arrancamos por lo más rápido: Meta Ads ya tiene datos, así que se poda lo que quema presupuesto y se escala la campaña de mayoreo que ya trajo una venta grande. Desde esa misma fase, cada venta queda registrada con su origen en el sistema de atribución que ya existe en la empresa, para que los resultados cuenten desde el día uno. Luego activamos TikTok Ads sobre la cuenta que ya existe y reactivamos TikTok Shop (hoy sin quien lo maneje), después nos especializamos en atraer y cerrar clientes de volumen en ambos canales (incluido un guion de cierre para Sofía), y cerramos con un reporte mensual de ventas por canal listo para presentar. Reglas fijas en todo el programa: nunca se edita el flujo de Sofía en n8n (solo propuestas de mensajería), Amazon, Google Ads, la infraestructura de WhatsApp y Shopify general quedan fuera de alcance, y todo cambio de gasto en anuncios se propone a Martín antes de gastar.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Poseer Meta Ads y registrar cada venta** - Podar lo que quema, escalar la campaña de mayoreo y dejar cada venta registrada con su origen en el sistema de atribución
- [ ] **Phase 2: Levantar TikTok Ads** - Dar de alta la cuenta con medición y lanzar la primera campaña hacia WhatsApp/Sofía
- [ ] **Phase 3: Mayoreo y venta grande en todos los canales** - Replicar lo que vende volumen a nichos nuevos en Meta/TikTok y proponer el guion de cierre de venta grande para Sofía
- [ ] **Phase 4: Reporte de ventas por canal** - Reporte mensual de ventas Meta/TikTok/mayoreo listo para presentar a Martín

## Phase Details

### Phase 1: Poseer Meta Ads y registrar cada venta
**Goal**: Meta Ads deja de quemar dinero y empieza a traer más venta de mayoreo, y cada venta que entra por Meta (o por mayoreo) queda registrada con su origen en el sistema de atribución existente — así los resultados se ven desde el arranque.
**Depends on**: Nothing (first phase)
**Requirements**: META-01, META-02, VIS-01
**Success Criteria** (what must be TRUE):
  1. Las campañas de Meta que gastan sin traer conversaciones/ventas están pausadas o recortadas ("New Interacción" ya quedó pausada en oct 2026; hoy el foco son las de tráfico a la web, ~$95/día con casi 0 pláticas y 0 pedidos de tienda atribuidos a Meta), y su presupuesto se reasignó a lo que sí trae pláticas, con el OK de Martín
  2. La campaña "Mayoreo / Proyectos - WhatsApp Sofía" ya no está en modo PRUEBA, corre con más presupuesto aprobado y sigue trayendo conversaciones de volumen a Sofía
  3. Las campañas de Meta son de clic-a-WhatsApp (o llevan UTM de facebook/instagram si van a la tienda), de modo que el sistema de atribución existente las registra solo como META_WHATSAPP / META_TIENDA con su ID de anuncio — no se construye nada nuevo
  4. Se comprueba en la pantalla de atribución existente que las ventas de Meta del mes aparecen con su origen y anuncio, y se puede responder "¿cuánto vendió Meta este mes?" sin armar cuentas a mano
**Plans**: TBD

### Phase 2: Levantar TikTok Ads
**Goal**: TikTok Ads se convierte en canal de venta activo de Maxipiel: se toma la cuenta que ya existe (advertiser 7645429283556573191, ya conectada al sistema de atribución) y se reactiva TikTok Shop, que hoy no tiene quien lo maneje: en oct 2026 trajo 10 de 40 pedidos de Shopify pero solo $5,646 de $103,196 (5%), con ticket promedio ~$565 contra ~$3,000 de la tienda en línea. Campañas hacia TikTok Shop/tienda y hacia WhatsApp/Sofía.
**Depends on**: Phase 1 (mismo criterio de medición por origen)
**Requirements**: TT-01, TT-02
**Success Criteria** (what must be TRUE):
  1. Sebastián tiene acceso operativo a la cuenta de TikTok Ads existente (por API o Business Center), con el evento de conversión de la tienda funcionando, y se sabe quién maneja hoy TikTok Shop
  2. Hay una primera campaña de TikTok corriendo con creativos pensados para tapiceros y presupuesto aprobado por Martín antes de gastar
  3. Llegan conversaciones a Sofía que se pueden identificar como venidas de TikTok, sin ningún cambio en el flujo de n8n
  4. Las ventas que cierran desde TikTok quedan registradas con origen "TikTok" en el sistema de atribución
**Plans**: TBD

### Phase 3: Mayoreo y venta grande en todos los canales
**Goal**: Atraer y cerrar más clientes de volumen en Meta y TikTok: lo que ya vendió en mayoreo se replica a nichos nuevos, y Sofía tiene un guion propuesto para cerrar la venta grande.
**Depends on**: Phase 2 (necesita TikTok activo para replicar mayoreo en ambos canales)
**Requirements**: MAY-01, MAY-02
**Success Criteria** (what must be TRUE):
  1. Hay segmentos y creativos de mayoreo corriendo para nichos de volumen (náutica, hotelería/restaurantes, tapicería automotriz) en Meta y/o TikTok, con presupuesto aprobado por Martín
  2. Llegan conversaciones de clientes de volumen desde esos nichos, identificables por nicho y canal
  3. Existe un guion de cierre de venta grande para Sofía (calificación por volumen, manejo de objeciones, cotización de proyecto) entregado como propuesta de mensajería, sin editar el flujo de n8n
  4. Las ventas de mayoreo que salen de estos nichos se registran con su origen en el sistema de atribución
**Plans**: TBD

### Phase 4: Reporte de ventas por canal
**Goal**: Martín puede ver cada mes, en un solo reporte, cuánto vendieron Meta, TikTok y mayoreo, para decidir dónde meter o quitar presupuesto.
**Depends on**: Phase 3
**Requirements**: VIS-02
**Success Criteria** (what must be TRUE):
  1. Existe un reporte mensual con ventas, gasto y costo por venta de Meta, TikTok y mayoreo, alimentado por el sistema de atribución
  2. El primer reporte mensual se entregó a Martín y se entiende sin explicaciones extra
  3. El reporte deja claro qué campaña/nicho conviene subir y cuál bajar, como base para la siguiente propuesta de presupuesto
**Plans**: TBD

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Poseer Meta Ads y registrar cada venta | 0/TBD | Not started | - |
| 2. Levantar TikTok Ads | 0/TBD | Not started | - |
| 3. Mayoreo y venta grande en todos los canales | 0/TBD | Not started | - |
| 4. Reporte de ventas por canal | 0/TBD | Not started | - |
