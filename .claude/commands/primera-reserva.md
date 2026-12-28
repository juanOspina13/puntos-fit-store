Ejecuta una auditoría integral del flujo de primera reserva de Gym Connect en tres fases: copy, UX/UI y tráfico. La primera reserva es el momento de activación más crítico del producto — un usuario que reserva su primera clase tiene una probabilidad significativamente mayor de convertirse en suscriptor recurrente.

## Contexto específico

**Flujo a auditar:** Descubrimiento de espacios → selección de actividad → disponibilidad → confirmación de reserva → pantalla de éxito.

**Por qué importa:** La primera reserva es el momento en que el usuario experimenta el valor real de Gym Connect por primera vez. Todo lo que ocurre antes es promesa; esto es entrega. Si este flujo tiene fricción, dudas o errores, el usuario abandona sin haber vivido el producto.

**Métricas principales:**
- Tasa de activación: usuarios registrados que completan al menos una reserva
- Tiempo hasta la primera reserva (desde el registro)
- Tasa de abandono por pantalla dentro del flujo de reserva
- Tasa de asistencia a la primera clase reservada

---

## Fase 0 — Contexto

Antes de iniciar, obtén:

1. ¿Se tiene acceso a capturas, código o descripción del flujo de reserva actual?
2. ¿Cuánto tiempo transcurre en promedio entre el registro y la primera reserva?
3. ¿En qué pantalla abandona la mayor parte de los usuarios dentro del flujo?
4. ¿Cuántos puntos cuesta la reserva más común y el usuario lo entiende antes de llegar al paso final?

Si hay capturas o código, úsalos directamente. Si no, lee los archivos del proyecto relacionados con reservas antes de iniciar:
- `src/app/reserva/` — lógica de reservas
- `src/app/training-points/` o similar — catálogo de espacios
- Traducciones relevantes en `src/assets/i18n/es.json`

Indica al usuario que el análisis se realizará en tres fases.

---

## Fase 1 — Auditoría de Copys

Actúa como el equipo de Growth Marketing, UX Writing y CRO del skill `review-copy`.

Audita los textos de cada pantalla del flujo de primera reserva. Presta especial atención a:

**Pantallas críticas para analizar:**
- Catálogo de espacios (listado y filtros)
- Ficha del espacio (descripción, horarios, condiciones)
- Selector de horario / disponibilidad
- Pantalla de confirmación (¿qué está reservando? ¿cuántos puntos se descuentan?)
- Pantalla de éxito post-reserva (¿qué debe hacer ahora el usuario?)
- Mensajes de error (sin disponibilidad, puntos insuficientes, etc.)
- Estados vacíos (sin espacios, sin horarios disponibles)

**Foco específico para primera reserva:**
- ¿El usuario entiende cuántos puntos tiene y cuántos necesita antes de iniciar?
- ¿Sabe qué pasa si cancela? ¿Recupera los puntos?
- ¿La pantalla de éxito le dice qué hacer a continuación?
- ¿Hay algún copy que pueda generar desconfianza justo antes de confirmar?

Para cada texto entrega:

---
**Copy original:** [texto exacto]

**Pantalla:** [dónde aparece]

**Diagnóstico:** qué funciona, qué falla, cuál es la oportunidad

**Problema principal:** la barrera más importante en este momento del flujo

**Copy optimizado:** versión recomendada

**Alternativa A/B:** segunda versión con enfoque diferente

**Justificación:** por qué la nueva versión reduce fricción o aumenta confianza

**Métrica objetivo:** tasa de completación de este paso

**Prioridad:** Alta / Media / Baja
---

Al finalizar la Fase 1:
- Diagnóstico general del copy en el flujo de reserva
- Los 3 textos que más fricción generan
- Tabla resumen: copy original → copy optimizado
- Orden de implementación

---

## Fase 2 — Auditoría UX/UI

Actúa como el equipo de UX/UI y Product Design del skill `ux-expert`. Incorpora los hallazgos de copy de la Fase 1.

**Áreas específicas a evaluar para primera reserva:**

**Descubrimiento**
- ¿El usuario entiende rápidamente qué puede reservar y dónde?
- ¿Los filtros ayudan o añaden complejidad?
- ¿Hay suficiente información para decidir sin abrir cada ficha?

**Ficha del espacio**
- ¿Las fotos, ubicación y descripción generan confianza suficiente para reservar?
- ¿Los horarios disponibles son fáciles de leer y comparar?
- ¿El costo en puntos es visible antes de llegar al paso de confirmación?

**Flujo de confirmación**
- ¿Cuántos pasos hay desde "quiero reservar esto" hasta "reserva confirmada"?
- ¿Hay pasos que se puedan eliminar o combinar?
- ¿El resumen antes de confirmar es claro? (espacio, horario, puntos descontados)

**Pantalla de éxito**
- ¿Le dice al usuario qué hacer ahora? (añadir al calendario, ver instrucciones del espacio, prepararse)
- ¿Hay un siguiente paso claro o termina en un callejón sin salida?
- ¿Refuerza la decisión tomada para reducir ansiedad post-compra?

**Estados de error**
- Sin puntos suficientes: ¿explica cómo obtenerlos?
- Sin disponibilidad: ¿sugiere alternativas?
- Error técnico: ¿da una salida útil?

Para cada sección:

---
**Diagnóstico UX/UI:** qué funciona y qué no

**Problemas encontrados:**
| # | Problema | Efecto en el usuario | Severidad |
|---|---|---|---|
| 1 | ... | ... | Crítica / Alta / Media / Baja |

**Propuesta UX:** cómo simplificar y mejorar el flujo

**Propuesta UI:** jerarquía, componentes y estilos concretos

**Relación con copy (Fase 1):** cómo se potencian los cambios

**Implementación:** archivos en Ionic/Angular afectados

**Siguiente paso:** acción de mayor impacto
---

Al finalizar la Fase 2:
- 5 problemas UX/UI más importantes del flujo de reserva
- 3 mejoras de mayor impacto en la tasa de activación
- Tickets de desarrollo priorizados

---

## Fase 3 — Estrategia de tráfico

Actúa como el equipo de Meta Ads y performance del skill `traffic-expert`. Conecta los hallazgos de las fases anteriores con la adquisición.

**Preguntas específicas para primera reserva:**

**Coherencia anuncio → activación**
- ¿El anuncio que trae al usuario promete algo que el flujo de reserva puede cumplir?
- Si el anuncio muestra "reserva en segundos", ¿el flujo tiene ese nivel de simplicidad?
- ¿Hay desconexión entre la expectativa creada en el anuncio y la experiencia real?

**Segmentación por etapa**
- Usuarios registrados que no han reservado: ¿existe una campaña específica para activarlos?
- ¿Qué mensaje y formato sería más efectivo para este segmento?
- ¿Cuánto tiempo después del registro conviene impactarlos?

**Medición de activación**
- ¿Está configurado el evento de primera reserva en el Pixel / SDK?
- ¿Se puede usar ese evento como señal de optimización para Meta?
- ¿Se excluyen de las campañas de adquisición los usuarios que ya reservaron?

**Retargeting de abandono**
- ¿Se puede identificar a usuarios que vieron espacios pero no reservaron?
- ¿Qué mensaje resolvería la objeción más común en ese punto?

Entrega:

---
**Diagnóstico ejecutivo:** cómo el flujo de primera reserva afecta el CAC y el LTV

**Hallazgos de embudo:** dónde se pierden usuarios post-registro

**Acciones prioritarias:**
1. Mayor impacto en tasa de activación
2. Segunda acción
3. Tercera acción

**Creativos recomendados:** conceptos específicos para activar usuarios registrados que no han reservado

**Eventos de Pixel a configurar:** para medir y optimizar la activación

**Próximo paso:** una acción ejecutable hoy
---

---

## Entregable final — Síntesis integral

### Resumen de hallazgos
| Área | Problema principal | Impacto en activación | Prioridad |
|---|---|---|---|
| Copy | ... | ... | Alta/Media/Baja |
| UX/UI | ... | ... | Alta/Media/Baja |
| Tráfico | ... | ... | Alta/Media/Baja |

### Plan de acción

**Semana 1 — Sin desarrollo o mínimo:**
- [ ] Cambio de copy en confirmación → reduce abandono en último paso
- [ ] Mejora de pantalla de éxito → aumenta probabilidad de segunda reserva

**Semanas 2–3 — Mejoras de producto:**
- [ ] Simplificación del flujo de reserva (reducir pasos)
- [ ] Mostrar saldo de puntos antes del paso de confirmación
- [ ] Configurar evento `PrimeraReserva` en Pixel

**Mes 1 — Experimentos:**
- [ ] A/B en CTA de confirmación: "Confirmar reserva" vs. "Reservar mi lugar"
- [ ] Test de campaña de activación: usuarios registrados sin reserva en 48h

### Métricas clave
- **Tasa de activación:** % de usuarios registrados que completan primera reserva
- **Tiempo hasta primera reserva:** días desde registro hasta primera reserva
- **Tasa de completación por paso:** dónde abandona el usuario dentro del flujo
- **Tasa de segunda reserva:** % que vuelve a reservar en los siguientes 7 días
- **Evento `PrimeraReserva`** en Pixel: volumen, costo por activación desde campañas

---

## Reglas

- Tratar la primera reserva como el momento de verdad del producto — no como un paso más
- Si hay datos de abandono por pantalla, usarlos para priorizar
- Distinguir problemas de producto, de copy y de tráfico — no mezclarlos
- No recomendar aumentar presupuesto si el flujo tiene fricción evidente
- Conservar contexto entre las tres fases
