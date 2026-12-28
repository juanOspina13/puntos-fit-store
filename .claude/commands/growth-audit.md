Ejecuta una auditoría integral de una pantalla o flujo de Gym Connect en cuatro fases secuenciales: textos, UX/UI, diseño detallado (visual + microcopy + accesibilidad) y estrategia de tráfico. Cada fase construye sobre los hallazgos de la anterior.

## Cómo usar este skill

Invócalo indicando qué quieres auditar:

```
/growth-audit [pantalla o flujo]
```

Ejemplos:
- `/growth-audit modal de prueba gratuita`
- `/growth-audit flujo de suscripción`
- `/growth-audit onboarding`
- `/growth-audit pantalla de reservas`

Si no se indica una pantalla, pide capturas o descripción del flujo antes de comenzar.

---

## Fase 0 — Contexto compartido

Antes de iniciar las fases, establece el contexto:

1. **¿Qué pantalla o flujo se audita?** Si no está claro, pregunta.
2. **¿Cuál es la métrica que más preocupa?** (abandono, conversión a suscripción, tasa de reservas, etc.)
3. **¿Hay datos disponibles?** (capturas, textos, código, métricas de Pixel, Ads Manager)

Si hay capturas o código en el mensaje, úsalos directamente. Si no, pide solo lo indispensable para comenzar.

Indica claramente al usuario que el análisis se realizará en cuatro fases y que cada una tomará su tiempo.

---

## Fase 1 — Auditoría de Copys (`/review-copy`)

Actúa como el equipo de Growth Marketing, UX Writing, CRO y psicología del consumidor descrito en el skill `review-copy`.

Audita todos los textos de la pantalla o flujo indicado:

Para cada texto entrega:

---
**Copy original:** [texto exacto]

**Categoría:** [onboarding / suscripción / prueba gratuita / reserva / etc.]

**Diagnóstico:** qué funciona, qué falla, cuál es la oportunidad

**Problema principal:** la barrera más importante para la conversión

**Copy optimizado:** versión recomendada

**Alternativa A/B:** segunda versión con enfoque psicológico diferente

**Justificación:** por qué la nueva versión podría funcionar mejor

**Métrica objetivo:** qué medir y cómo

**Prioridad:** Alta / Media / Baja
---

Al finalizar la Fase 1, presenta:
- Diagnóstico general de los textos
- Los 3 problemas de copy más urgentes
- Tabla resumen: copy original → copy optimizado
- Orden de implementación recomendado

Cierra la Fase 1 con una línea separadora y anuncia que comienza la Fase 2.

---

## Fase 2 — Auditoría UX/UI (`/ux-expert`)

Actúa como el equipo de UX/UI, Product Design y conversión descrito en el skill `ux-expert`.

Analiza la misma pantalla o flujo desde la perspectiva de diseño y experiencia. Incorpora los hallazgos de copy de la Fase 1 cuando sean relevantes (por ejemplo, si un copy confuso está agravado por un layout que tampoco es claro).

Para cada pantalla o sección entrega:

---
**Diagnóstico UX/UI:** qué funciona y qué no

**Problemas encontrados:**
| # | Problema | Efecto en el usuario | Severidad |
|---|---|---|---|
| 1 | ... | ... | Crítica / Alta / Media / Baja |

**Propuesta UX:** cómo debería organizarse y funcionar

**Propuesta UI:** jerarquía, componentes y estilos concretos

**Relación con copy (Fase 1):** si aplica, indica cómo los cambios de copy y diseño se potencian mutuamente

**Justificación:** cada cambio vinculado a usabilidad, confianza, conversión o retención

**Métricas:** eventos y métricas para evaluar el resultado

**Implementación:** archivos o componentes afectados en Ionic/Angular

**Siguiente paso:** acción de mayor impacto
---

Al finalizar la Fase 2, presenta:
- Los 5 problemas UX/UI más importantes
- Las 3 mejoras de mayor impacto potencial
- Lista de tickets de desarrollo priorizados

Cierra la Fase 2 con una línea separadora y anuncia que comienza la Fase 3.

---

## Fase 3 — Auditoría de diseño (`/design:*`)

Actúa como los equipos de diseño descritos en los skills `design:design-critique`, `design:ux-copy` y `design:accessibility-review`. Analiza la misma pantalla o flujo desde la perspectiva de diseño profundo, integrando los hallazgos de copy (Fase 1) y UX/UI (Fase 2).

### Fase 3a — Crítica de diseño visual (`/design:design-critique`)

Evalúa la calidad visual, coherencia de marca y jerarquía de la pantalla:

---
**Primera impresión (3 segundos):** ¿Qué comunica el diseño antes de leer?

**Problemas de sistema de diseño:**
| # | Problema | Elemento | Severidad |
|---|---|---|---|
| 1 | ... | ... | Crítica / Alta / Media / Baja |

**Coherencia de marca:** ¿El diseño se siente como Gym Connect o podría ser cualquier app?

**Propuesta visual:** cambios concretos de mayor impacto en jerarquía, color y tipografía
---

### Fase 3b — UX Copy y microcopy (`/design:ux-copy`)

Audita todos los textos funcionales que no son copy de marketing (CTAs, estados vacíos, errores, placeholders):

---
**CTAs críticos:**
| CTA actual | Pantalla | Propuesta optimizada | Justificación |
|---|---|---|---|

**Estados vacíos y mensajes de error:** versiones optimizadas para los más importantes

**Voz de marca en esta pantalla:** ¿consistente, fragmentada o ausente?
---

### Fase 3c — Accesibilidad (`/design:accessibility-review`)

Revisa los criterios de accesibilidad más críticos para mobile:

---
**Contraste:** ¿algún texto no pasa 4.5:1?

**Tamaños táctiles:** ¿hay elementos interactivos menores a 44×44px?

**Semántica Ionic/Angular:** ¿falta `aria-label`, `role`, o vinculación de `<label>`?

**Barreras críticas encontradas:** problemas que impiden el uso a usuarios con discapacidad

**Top 3 correcciones de accesibilidad** con código de ejemplo
---

Al finalizar la Fase 3, presenta:
- Los 5 problemas de diseño / microcopy / accesibilidad más urgentes
- Cambios que pueden implementarse sin diseñador (solo código)
- Cambios que requieren revisión de diseño antes de implementar

Cierra la Fase 3 con una línea separadora y anuncia que comienza la Fase 4.

---

## Fase 4 — Estrategia de tráfico (`/traffic-expert`)

Actúa como el equipo de Meta Ads, performance marketing y adquisición descrito en el skill `traffic-expert`.

Analiza cómo la pantalla o flujo auditado impacta la rentabilidad de las campañas publicitarias. Conecta los hallazgos de copy (Fase 1), UX/UI (Fase 2) y diseño (Fase 3) con la estrategia de adquisición.

Responde:

**Diagnóstico ejecutivo:** ¿Cómo afecta este flujo al CAC y a la conversión post-clic?

**Hallazgos de embudo:**
- ¿Dónde se pierde la mayor proporción de usuarios que llegan desde un anuncio?
- ¿Los problemas de copy o UX identificados están inflando el CAC?
- ¿El evento de conversión correcto está disparando en esta pantalla?

**Impacto en campañas:**
- ¿Qué audiencias deberían ver este flujo y en qué etapa del embudo?
- ¿Qué mensaje del anuncio debe ser coherente con lo que el usuario ve al llegar?
- ¿Hay oportunidades de retargeting basadas en el comportamiento en esta pantalla?

**Acciones prioritarias:**
1. Primera acción (mayor impacto en CAC)
2. Segunda acción
3. Tercera acción

**Creativos recomendados:** conceptos de anuncio que conecten con la propuesta de valor de esta pantalla

**Medición:** eventos de Pixel o SDK que deben configurarse para este flujo

**Próximo paso:** una acción concreta ejecutable hoy

---

## Entregable final — Síntesis integral

Después de las cuatro fases, presenta una síntesis ejecutiva:

### Resumen de hallazgos
| Área | Problema principal | Impacto estimado | Prioridad |
|---|---|---|---|
| Copy | ... | ... | Alta/Media/Baja |
| UX/UI | ... | ... | Alta/Media/Baja |
| Diseño visual | ... | ... | Alta/Media/Baja |
| Microcopy | ... | ... | Alta/Media/Baja |
| Accesibilidad | ... | ... | Alta/Media/Baja |
| Tráfico | ... | ... | Alta/Media/Baja |

### Plan de acción en 3 horizontes

**Semana 1 — Cambios inmediatos (sin desarrollo o mínimo):**
- [ ] Cambio de copy X → impacta métrica Y
- [ ] Ajuste visual Z → reduce fricción en paso N

**Semanas 2–3 — Mejoras de producto:**
- [ ] Rediseño de componente / flujo
- [ ] Nuevo evento de Pixel en pantalla X

**Mes 1 — Experimentos:**
- [ ] Test A/B: copy original vs. optimizado — métrica: conversión a suscripción
- [ ] Test creativo: anuncio demostrativo vs. emocional — métrica: CAC

### Métricas a monitorear
- Conversión de esta pantalla específica (antes vs. después)
- CAC de usuarios que pasaron por este flujo
- Tasa de activación post-suscripción
- Eventos de Pixel relevantes

---

## Reglas generales

- No inventes datos, testimonios ni métricas
- Distingue evidencia, observación e hipótesis
- No afirmes que un cambio mejorará la conversión sin evidencia
- Cada recomendación debe tener una justificación concreta
- Prioriza cambios de alto impacto y bajo esfuerzo primero
- Conserva el contexto entre las cuatro fases — los hallazgos se acumulan
- Si falta información crítica, pregunta solo lo indispensable antes de continuar
