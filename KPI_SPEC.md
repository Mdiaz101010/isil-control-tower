# KPI_SPEC.md — Especificación de KPIs

Cada KPI tiene: definición, fórmula exacta, edge cases, formato visual y filtros aplicables.

## Filtro global del dashboard

Todos los KPIs respetan los filtros del header (cuando se implementen):
- Empresa (multi-select)
- Gerencia (multi-select)
- Período (últimos 7/30/90 días o todo)

**Por defecto:** sin filtros, muestra todo.

## Universo de cálculo

A menos que se especifique lo contrario, los KPIs operan sobre **TODOS los items del tablero**. Cada KPI define internamente si solo cuenta activos, solo cerrados, o ambos.

---

## KPI 1 — Tasa de cumplimiento de Fecha Tentativa

### Pregunta gerencial
"¿Estamos cumpliendo nuestros compromisos de fecha?"

### Universo
Items **terminados** (estado = `Terminado`) que tenían `fechaTentativa` definida.

### Fórmula
```
A = items terminados con fechaTentativa Y fechaFinal definidos
B = items de A donde fechaFinal <= fechaTentativa
tasa = B / A * 100
```

### Edge cases
- Si `A === 0` → mostrar `"—"` con tooltip "No hay items terminados con fecha tentativa"
- Si `fechaFinal` es null pero `Estado === 'Terminado'` (mal data) → excluir del cálculo y log warning
- Si `fechaTentativa` es null → excluir del denominador (no podemos saber si cumplió)

### Formato visual
- **Tarjeta KPI grande** con porcentaje
- Color del número:
  - `>= 70%` → verde (`tremor.success`)
  - `50% - 69%` → amarillo (`tremor.warning`)
  - `< 50%` → rojo (`tremor.danger`)
- Subtítulo: `"X de Y terminados a tiempo"`
- Variación vs semana anterior: flecha + delta (Etapa 2)

---

## KPI 2 — Items vencidos abiertos

### Pregunta gerencial
"¿Cuántos compromisos están en rojo HOY?"

### Universo
Items **activos** (estado en `Por iniciar`, `En proceso`, `Stand By`, `Por Estimar`) con `fechaTentativa` < hoy.

### Fórmula
```
hoy = fecha actual (00:00:00 hora Lima)
vencidos = items donde:
  estado IN ('Por iniciar', 'En proceso', 'Stand By', 'Por Estimar')
  AND fechaTentativa IS NOT NULL
  AND fechaTentativa < hoy
count = vencidos.length
```

### Edge cases
- Items con `fechaTentativa = hoy` exacto → NO son vencidos (todavía hay tiempo)
- Items sin `fechaTentativa` → no aparecen en este KPI (pero se pueden mostrar aparte)

### Formato visual
- **Tarjeta KPI grande** con número absoluto
- Color del número:
  - `0` → verde
  - `1-3` → amarillo
  - `>= 4` → rojo
- Si número > 0, mostrar mini-lista de los 3 más antiguos (clickeable a la tabla detallada abajo)

### Tabla detallada complementaria
Sección "Vencidos abiertos" en la parte inferior del dashboard:
- Columnas: Código RQ, Nombre, Gerencia, Responsable, Días vencido, Fecha Tentativa
- Ordenado por días vencidos DESC
- Color de fila escalonado por gravedad (>30d más rojo que 5d)
- Top 10, link "ver todos" si hay más

---

## KPI 3 — Tiempo promedio de resolución por prioridad

### Pregunta gerencial
"¿Cuánto tarda TI en cerrar según la prioridad?"

### Universo
Items **terminados** en los últimos 90 días con `fechaInicio` y `fechaFinal` definidas.

### Fórmula
Para cada prioridad (Critical, High, Medium, Low):
```
items_priori = items donde:
  estado === 'Terminado'
  AND prioridad === <esa prioridad>
  AND fechaFinal >= (hoy - 90 días)
  AND fechaInicio IS NOT NULL
  AND fechaFinal IS NOT NULL

duraciones = items_priori.map(i => (i.fechaFinal - i.fechaInicio) / (1000*60*60*24))
promedio_dias = avg(duraciones)
```

### Edge cases
- Si no hay items para esa prioridad → mostrar "Sin datos" en esa fila
- Items con `prioridad === null` → categoría aparte "Sin prioridad" (mostrar al final)
- `duracion < 0` (mal data) → log warning y excluir

### Formato visual
- **Gráfico de barras horizontal** (`<BarList>` o `<BarChart>` de Tremor)
- Una barra por prioridad
- Orden visual: Critical → High → Medium → Low (de mayor a menor severidad)
- Mostrar el número en la barra: "5.2 días"
- Color de cada barra según prioridad:
  - Critical: rojo intenso
  - High: naranja
  - Medium: amarillo
  - Low: azul claro
- Mediana opcional como línea de referencia

### Métrica complementaria sugerida
Junto al promedio, mostrar **mediana** y **p90**. El promedio puede engañar si hay un outlier.

---

## KPI 4 — Distribución de tiempo por etapa

### Pregunta gerencial
"¿Dónde se atascan los requerimientos? ¿En arrancar o en ejecutar?"

### Universo
Items **terminados** en últimos 90 días con todas las fechas relevantes definidas.

### Fórmula
Calcular dos métricas:

**Tiempo en "Por iniciar" (espera para arrancar):**
```
items_validos = items donde:
  estado === 'Terminado'
  AND fechaInicio IS NOT NULL
  AND fechaEnProceso IS NOT NULL
  AND fechaFinal >= (hoy - 90 días)

espera = items_validos.map(i => (i.fechaEnProceso - i.fechaInicio) / dias)
promedio_espera = avg(espera)
```

**Tiempo en "En proceso" (ejecución):**
```
ejecucion = items_validos.map(i => (i.fechaFinal - i.fechaEnProceso) / dias)
promedio_ejecucion = avg(ejecucion)
```

### Edge cases CRÍTICO
**Este KPI depende mucho de calidad de datos.** Si los responsables no llenan `Fecha En Proceso` puntualmente:
- Items sin `fechaEnProceso` → excluir del cálculo
- Si `<50%` de los items terminados tiene fechas válidas → mostrar warning visual: "⚠️ Datos parciales (X de Y items)"

### Formato visual
- Dos barras horizontales apiladas o un gauge dual
- Etiquetas: "Espera para arrancar: X días" y "Ejecución: Y días"
- Total: "Promedio total: X+Y días"
- Si la espera es >25% del total → highlight en rojo (señal de cuello de botella en triaje)

---

## KPI 5 — Top 5 gerencias por volumen

### Pregunta gerencial
"¿Qué áreas demandan más recursos de TI?"

### Universo
Items **activos + cerrados últimos 90 días**.

### Fórmula
```
items_relevantes = items donde:
  estado IN (activos) OR (estado IN ('Terminado','Cancelado') AND fechaFinal >= hoy - 90)

agrupado = items_relevantes agrupados por gerencia (multi: si tiene varias, cuenta en cada una)
top5 = agrupado ordenado DESC tomar primeros 5
```

### Edge cases
- Items con multi-gerencia (ej: "académico, TI") → contar en AMBAS (no es duplicación, es realidad: ese item afecta a 2 áreas)
- Items sin gerencia → categoría "(sin gerencia)" — útil para detectar mala calidad de data
- Si <5 gerencias con items → mostrar las que haya, no rellenar

### Formato visual
- **Componente `<BarList>` de Tremor** (lista horizontal con barras de progreso)
- 5 barras horizontales, valor numérico al final
- Ordenado DESC
- Color uniforme (no mezclar prioridad con volumen)
- Subtítulo: "Activos + cerrados 90d"

---

## KPI 6 — Heatmap Gerencia × Prioridad

### Pregunta gerencial
"¿Hay gerencias que abusan de Critical/High? ¿Dónde está la presión real?"

### Universo
Items **activos** únicamente.

### Fórmula
Matriz 2D:
```
filas = top 8 gerencias por volumen activo (o todas si <8)
columnas = [Critical, High, Medium, Low, (sin prioridad)]

celda[gerencia][prioridad] = count(items donde
  gerencia incluye <gerencia>
  AND prioridad === <prioridad>
  AND estado en activos
)
```

### Edge cases
- Multi-gerencia: cuenta en cada gerencia
- Sin prioridad: columna aparte (no asumir Medium)
- Celdas con 0 → mostrar vacío o gris muy claro

### Formato visual
- **Tabla con formato condicional** (heatmap visual)
- Background de cada celda escalado por valor:
  - 0 → transparente
  - 1-2 → verde claro
  - 3-5 → amarillo
  - >5 → rojo
- Totales en fila final y columna final
- Hover en celda → tooltip con detalle
- Si hay drill-down (Etapa 2): click en celda → filtra tabla detallada

---

## Sección complementaria: Tabla de items vencidos

(Ya descrita en KPI 2)

Detalle de implementación:
- Componente `<Table>` de Shadcn o Tremor
- Sortable por cualquier columna
- Búsqueda inline
- Paginación si >20 items

---

## Cálculos auxiliares (utilitarios)

Implementar en `lib/kpi-calculations.ts` como funciones puras:

```typescript
// Días entre dos fechas, redondeado
export function diasEntre(desde: Date, hasta: Date): number

// ¿Está vencido hoy?
export function estaVencido(req: Requerimiento, hoy: Date): boolean

// ¿Está activo?
export function esActivo(req: Requerimiento): boolean

// ¿Está cerrado?
export function esCerrado(req: Requerimiento): boolean

// Promedio robusto (ignora null/NaN)
export function promedio(nums: number[]): number | null

// Mediana
export function mediana(nums: number[]): number | null

// Percentil
export function percentil(nums: number[], p: number): number | null
```

## Prioridades futuras

Para Etapa 2, implementar también:
- **Variación semana actual vs anterior** en cada KPI (delta + flecha)
- **Sparklines** en cada tarjeta KPI mostrando últimas 8 semanas
- **Drill-down**: click en una gerencia/prioridad → filtra todo el dashboard
