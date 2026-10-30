# Motor de Ventas — Meta, TikTok y Mayoreo

## What This Is

Programa para que Sebastián sea dueño de los canales de venta digitales de paid-social y de la venta de volumen en Maxipiel: **Meta Ads, TikTok Ads y mayoreo/proyectos**, con sus ventas **visibles en el sistema de atribución de la empresa**. Maxipiel vende piel/cuero a tapiceros, con entregas locales en León, Gto. y envíos nacionales. Opera sobre las herramientas ya conectadas (Meta Ads por MCP, n8n/Chatwoot para Sofía) y levanta TikTok Ads como canal nuevo.

## Core Value

Convertir los canales que hoy están desaprovechados (Meta Ads abandonado, TikTok Ads inexistente) y la venta de mayoreo en ventas reales, medibles y atribuibles a Sebastián. Si una acción no genera venta en Meta, TikTok o mayoreo —o no la hace visible— no entra.

## Requirements

### Validated

(Ninguno aún — se valida al ejecutar y medir)

### Active

- [ ] Poseer Meta Ads como canal de venta: podar lo que quema presupuesto sin vender y escalar lo que sí trae conversaciones/ventas
- [ ] Escalar la campaña de mayoreo de Meta que ya probó venta grande (compra registrada de $6,380)
- [ ] Levantar TikTok Ads desde cero como canal nuevo de venta, enrutado a WhatsApp/Sofía
- [ ] Especializarse en atraer y cerrar clientes de mayoreo/volumen (cross-canal)
- [ ] Mejorar el cierre de venta grande en Sofía desde la óptica de ventas (guiones, calificación, manejo de objeciones) — SIN tocar el flujo de n8n
- [ ] Integrar las ventas de Meta/TikTok/mayoreo en el sistema de atribución existente, para ver claro de dónde viene cada venta
- [ ] Reporte periódico para la dirección de ingresos por canal (Meta, TikTok, mayoreo)

### Out of Scope

- **Amazon** — cubierto por otra persona del equipo; fuera de este foco
- **Google Ads** — lo lleva otra persona; es su canal
- **WhatsApp (infraestructura/flujos)** y **el flujo interno de Sofía en n8n** — los opera otra persona y el flujo se rompe si se edita; aquí solo mejoras de venta/mensajería, nunca el flujo
- **Shopify general** — su tráfico principal viene de Google Ads; no es territorio de este programa salvo lo que entre por mayoreo
- **Construir un sistema de atribución nuevo** — ya existe uno; aquí solo se suman los canales de Sebastián a ese sistema

## Context

- **Negocio:** venta de piel/cuero a tapiceros; entregas en León Gto + envíos nacionales.
- **Canales sin dueño activo:** Amazon, Google Ads y WhatsApp ya tienen responsable en el equipo. Meta Ads está sin gestión activa y TikTok Ads no existe — ese es el territorio de este programa.
- **Herramientas conectadas:** Meta Ads por MCP (act_10152548466947929), n8n/Chatwoot (Sofía), Shopify Admin API. TikTok Ads: pendiente de dar de alta.
- **Sistema de atribución:** ya existe uno en la empresa; el objetivo es que las ventas de Meta/TikTok/mayoreo se registren ahí, no crear otro.
- **Hallazgos previos (Meta, sep 2026):** existe una campaña "Mayoreo / Proyectos - WhatsApp Sofía" que ya trae venta grande (compra de $6,380) → escalar. Y una "New Interacción Campaign" que gasta ~$588/14d con 0 clics → podar. Ver la propuesta en `.planning/phases/01-*/SOFIA-01-propuesta-presupuesto.md`.

## Constraints

- **Restricción dura**: NO tocar el flujo de Sofía en n8n — se rompe. Solo mejoras del lado de ventas (mensajería/guiones/calificación).
- **No pisar canales de otros**: Amazon, Google Ads y WhatsApp los lleva otra persona; este programa no interviene ahí.
- **Presupuesto**: los cambios de gasto en anuncios los aprueba Martín. Diseñar y proponer antes de gastar.
- **Idioma/tono**: español, casual de colega en lo interno; amigable y vendedor en lo externo (tapiceros).

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Reenfocar el programa a Meta Ads + TikTok Ads + mayoreo | Son canales de venta desaprovechados que Sebastián puede poseer sin pisar a otros | — Pending |
| Sacar Amazon, Google Ads, WhatsApp y Shopify general del foco | Los cubre otra persona del equipo | — Pending |
| Sumar las ventas al sistema de atribución existente (no crear uno nuevo) | Ya existe; duplicarlo sería desperdicio y menos creíble | — Pending |
| El trabajo de Meta (reasignar presupuesto + escalar mayoreo) de la fase previa se conserva | Sigue siendo válido y ahora es territorio central | — Pending |
| MEAS-01 (clic-a-WhatsApp en Google Ads) sale de foco | Google Ads es de otra persona | — Pending |

## Evolution

Este documento evoluciona en transiciones de fase y fin de milestone (ver `/gsd:complete-milestone` y `/gsd-transition`).

---
*Last updated: 2026-10-30 tras reenfoque del objetivo a Meta/TikTok/Mayoreo*
