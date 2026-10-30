# Roadmap: Motor de Ventas — Meta, TikTok y Mayoreo

## Overview

Programa de crecimiento en cuatro fases para convertir en ventas reales y medibles los canales que hoy están desaprovechados: Meta Ads, TikTok Ads y la venta de mayoreo/proyectos. Arrancamos por lo más rápido: Meta Ads ya tiene datos, así que se poda lo que quema presupuesto y se escala la campaña de mayoreo que ya trajo una venta grande. Desde esa misma fase, cada venta queda registrada con su origen en el sistema de atribución que ya existe en la empresa, para que los resultados cuenten desde el día uno. Luego levantamos TikTok Ads desde cero como canal nuevo, después nos especializamos en atraer y cerrar clientes de volumen en ambos canales (incluido un guion de cierre para Sofía), y cerramos con un reporte mensual de ventas por canal listo para presentar. Reglas fijas en todo el programa: nunca se edita el flujo de Sofía en n8n (solo propuestas de mensajería), Amazon, Google Ads, la infraestructura de WhatsApp y Shopify general quedan fuera de alcance, y todo cambio de gasto en anuncios se propone a Martín antes de gastar.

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
  1. Las campañas de Meta que gastan sin traer conversaciones/ventas (como "New Interacción Campaign", ~$588/14d con 0 clics) están pausadas, y su presupuesto se reasignó según una propuesta que Martín aprobó antes de mover dinero
  2. La campaña "Mayoreo / Proyectos - WhatsApp Sofía" ya no está en modo PRUEBA, corre con más presupuesto aprobado y sigue trayendo conversaciones de volumen a Sofía
  3. Una venta que entra por Meta o por mayoreo aparece en el sistema de atribución de la empresa con su origen correcto (canal y campaña), y el mismo mecanismo queda listo para recibir TikTok cuando arranque
  4. Se puede responder con datos "¿cuánto vendió Meta este mes?" consultando el sistema de atribución, sin armar cuentas a mano
**Plans**: TBD

### Phase 2: Levantar TikTok Ads
**Goal**: TikTok Ads existe como canal de venta de Maxipiel: cuenta dada de alta con medición, y una primera campaña dirigida a tapiceros que manda conversaciones a WhatsApp/Sofía.
**Depends on**: Phase 1 (reusa el registro de origen en el sistema de atribución)
**Requirements**: TT-01, TT-02
**Success Criteria** (what must be TRUE):
  1. Maxipiel tiene cuenta de TikTok Ads activa, con píxel/evento de conversión funcionando y acceso por API para consultar y operar campañas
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
