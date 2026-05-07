# PROJECT.md — Contexto de negocio

## Quién es ISIL

ISIL Global es una institución educativa con varias unidades de negocio (ISIL, HARSON, Santa Catalina). El área de **TI** atiende requerimientos transversales de todas estas unidades y de las gerencias internas (académico, comercial, RRHH, administración y finanzas, I+D).

## El problema que resuelve este dashboard

El equipo de TI maneja decenas de requerimientos activos en paralelo, pero **gerencia no tiene visibilidad clara** de:

- Si los requerimientos se están cerrando a tiempo
- Cuánto demora TI en resolver según prioridad
- Qué áreas demandan más recursos del equipo
- Dónde están los cuellos de botella del proceso

Hoy esa información existe en un Sheets crudo (pestaña REQUERIMIENTOS) y un tablero Monday, pero ninguno está pensado para visualización ejecutiva.

**Este dashboard cierra esa brecha.** Es la vista única que la subgerencia y dirección de TI revisan cada lunes para entender el estado del backlog y tomar decisiones (priorizar, reasignar, escalar).

## Audiencia y casos de uso

### Audiencia primaria
- **Director de TI / Gerente de TI** — vista estratégica, decisiones de capacidad y prioridades
- **Subgerencias / Jefaturas de área** — entender qué piden ellos al equipo, cómo van sus pendientes

### Audiencia secundaria (no es el foco)
- Equipo operativo de TI — ellos siguen trabajando en Monday, no necesitan este dashboard

### Casos de uso típicos
1. **Lunes 9am, revisión semanal**: el director abre el dashboard, mira si hay items vencidos, qué áreas están saturadas, cuánto se cerró la semana anterior
2. **Reunión con subgerente de Académico**: "muéstrame mis requerimientos pendientes y cuánto llevan"
3. **Comité de TI mensual**: extraer un PDF para presentar el estado del backlog
4. **Decisión de capacidad**: "¿necesitamos contratar a alguien más en TI?" → mirar tendencia de tickets vs throughput

## Métricas de éxito del dashboard

El dashboard será considerado exitoso si:
- La revisión semanal toma <15 min
- Gerencia puede responder las 3 preguntas core sin pedir ayuda al equipo
- Se accede al menos 1 vez por semana
- Genera al menos 1 decisión accionable por mes (reasignación, recurso adicional, ajuste de prioridad)

## Roadmap

### Etapa 1 (esta entrega)
- 6 KPIs core (ver `KPI_SPEC.md`):
  1. Tasa de cumplimiento de Fecha Tentativa
  2. Items vencidos abiertos
  3. Tiempo promedio resolución por prioridad
  4. Distribución de tiempo por etapa
  5. Top 5 gerencias por volumen
  6. Heatmap Gerencia × Prioridad
- 1 sola vista (dashboard principal)
- Auth Google OAuth restringido `@isil.pe`

### Etapa 2 (siguiente)
- KPIs por gestor (throughput ponderado, cumplimiento individual, carga activa)
- Drill-down: click en una gerencia → ver detalle de sus requerimientos
- Tendencias históricas (gráfico de líneas últimas 8 semanas)

### Etapa 3 (futuro)
- Auto-llenado de fechas de etapa cuando cambia Estado en Monday
- Bitácora de cambios para tracking de reasignaciones
- Envío automático de PDF semanal por email
- Alertas: notificar a gerente cuando hay >N vencidos

## Restricciones del proyecto

- **Solo lectura.** Este dashboard NO modifica datos en Monday. Las modificaciones siguen pasando por Monday directamente.
- **Datos sensibles.** Aunque no son datos personales sensibles, son operaciones internas de ISIL. Por eso auth obligatorio.
- **Sin persistencia propia.** No hay BD detrás. Cada vez que se carga, lee Monday (con cache 60s).
- **Sin notificaciones push, sin emails, sin alertas reactivas.** Eso es para Etapa 3.

## Audiencia técnica del código

El código lo escribe **un desarrollador de TI con experiencia Next.js/React**, probablemente con apoyo de Claude Code. El sucesor del proyecto debe poder mantenerlo sin contexto previo, leyendo solo este repo. Por eso los docs son verbosos a propósito.

## Glosario

| Término | Significado |
|---|---|
| Requerimiento | Solicitud de un área de negocio al equipo de TI (creación de reporte, integración, ajuste, etc.) |
| Backlog | Conjunto de requerimientos no terminados |
| Gerencia | División interna que pide requerimientos (académico, comercial, RRHH, etc.) |
| Empresa | Unidad de negocio (ISIL, HARSON, Santa Catalina) |
| Gestor / Responsable | Miembro del equipo TI asignado a un requerimiento |
| Estado | Etapa del workflow: Por iniciar / En proceso / Stand By / Terminado / Cancelado / Por Estimar |
| Prioridad | Critical / High / Medium / Low — definida por TI al recibir el requerimiento |
| Fecha Tentativa Fin | Compromiso de cierre que da TI al área solicitante |
| SLA | Tiempo objetivo de resolución según prioridad (no formalizado, ver KPI_SPEC) |
