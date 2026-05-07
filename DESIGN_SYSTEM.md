# DESIGN_SYSTEM.md — Sistema visual

## Inspiración

**Datadog, Grafana, Mixpanel.** Look denso, técnico, profesional. Mucha información en poco espacio sin verse caótico. Dark mode como default. Datos crudos visibles.

**NO inspirarse en:** Notion (demasiado playful), Material Design (demasiado genérico), Stripe (demasiado limpio/aireado).

## Filosofía visual

1. **Densidad informativa.** Cada pixel cuenta. Padding mínimo donde sea legible.
2. **Datos primero.** Los números se ven antes que la decoración.
3. **Color con propósito.** Si algo es rojo, es porque está mal. Si es verde, está bien. Sin colores decorativos.
4. **Monoespaciada para números clave.** Tabular numbers para que las cifras se alineen visualmente.
5. **Bordes sutiles, separación clara.** Líneas de 1px en gris medio para delimitar secciones.

## Paleta de colores

### Modo oscuro (default)

```css
--background:        #0a0a0a;          /* casi negro */
--surface:           #111111;          /* card background */
--surface-elevated:  #1a1a1a;          /* hover, modals */
--border:            #262626;          /* divisores */
--border-strong:     #404040;          /* énfasis */

--text-primary:      #fafafa;
--text-secondary:    #a3a3a3;          /* labels, captions */
--text-tertiary:     #525252;          /* metadata */

/* Estados / semánticos */
--success:           #10b981;          /* verde Datadog */
--warning:           #f59e0b;          /* ámbar */
--danger:            #ef4444;          /* rojo */
--info:              #3b82f6;          /* azul */

/* Prioridades */
--priority-critical: #dc2626;
--priority-high:     #f97316;
--priority-medium:   #eab308;
--priority-low:      #60a5fa;

/* Estados de requerimiento */
--state-iniciar:     #6b7280;          /* gris */
--state-proceso:     #f59e0b;          /* naranja */
--state-terminado:   #10b981;          /* verde */
--state-standby:     #ef4444;          /* rojo (porque está bloqueado) */
--state-cancelado:   #525252;          /* gris oscuro */
--state-estimar:     #3b82f6;          /* azul */
```

### Modo claro (toggle, no default)

```css
--background:        #fafafa;
--surface:           #ffffff;
--surface-elevated:  #f5f5f5;
--border:            #e5e5e5;
--border-strong:     #d4d4d4;

--text-primary:      #0a0a0a;
--text-secondary:    #525252;
--text-tertiary:     #a3a3a3;

/* mismos semánticos pero ligeramente más oscuros para contraste */
```

## Tipografía

```css
/* Stack */
font-family: 'Inter', system-ui, -apple-system, sans-serif;

/* Para números importantes (KPIs grandes, tablas de cifras) */
font-family-mono: 'JetBrains Mono', 'Fira Code', monospace;
font-feature-settings: 'tnum';   /* tabular numbers */
```

### Escala
```
text-xs:   11px / 16px lh   /* metadata, hints */
text-sm:   13px / 18px lh   /* texto secundario, labels */
text-base: 14px / 20px lh   /* texto principal */
text-lg:   16px / 24px lh   /* subtítulos */
text-xl:   20px / 28px lh   /* títulos sección */
text-2xl:  28px / 32px lh   /* títulos página */

text-kpi-sm: 28px           /* números KPI medianos */
text-kpi-lg: 40px / 44px    /* números KPI grandes (tarjetas resumen) */
text-kpi-xl: 56px           /* el "número del día" si lo hay */
```

### Pesos
- 400: texto regular
- 500: labels, énfasis sutil
- 600: títulos de sección, subtítulos KPI
- 700: títulos de página, números KPI grandes (mono)

## Espaciado

```
gap-1:  4px
gap-2:  8px
gap-3:  12px
gap-4:  16px
gap-6:  24px
gap-8:  32px
```

**Padding interno de cards:** `p-4` (16px). Para KPI cards grandes con números grandes, `p-6`.

**Gap entre cards:** `gap-3` (12px). Esto es DENSO, intencional.

**Gap entre secciones:** `gap-6` (24px).

## Layout del dashboard

### Header
- Altura: 56px
- Logo + nombre del dashboard a la izquierda
- Filtros globales en el centro (Empresa, Gerencia, Período) — implementar en Etapa 2
- Avatar usuario y toggle dark/light a la derecha
- Borde inferior 1px

### Body grid
- Grid responsive: en desktop 12 columnas, en tablet 6, en móvil 1
- En desktop:
  - Fila 1: 4 KPI cards principales (3 columnas cada una)
  - Fila 2: gráfico tiempo por prioridad (6 cols) + tiempo por etapa (6 cols)
  - Fila 3: top gerencias (6 cols) + heatmap (6 cols)
  - Fila 4: tabla de vencidos (12 cols)

### Sticky elements
- Header siempre visible (sticky top)
- Filtros si se implementan: sticky bajo el header

## Componentes Tremor a usar

| Componente | Uso |
|---|---|
| `<Card>` | Wrapper de cada KPI/gráfico |
| `<Metric>` | Número grande del KPI |
| `<BadgeDelta>` | Variación vs semana pasada |
| `<BarList>` | Top gerencias |
| `<BarChart>` | Tiempo por prioridad |
| `<Tracker>` | Status indicator si lo necesitas |
| `<CategoryBar>` | Tiempo por etapa (apilado) |
| `<Table>`, `<TableRow>`, etc. | Tabla de vencidos |
| `<Title>`, `<Text>`, `<Subtitle>` | Tipografía consistente |

Importar como:
```tsx
import { Card, Metric, BadgeDelta, BarList } from "@tremor/react";
```

**Customizar Tremor con tokens propios** vía `tailwind.config.ts` extendiendo el preset de Tremor.

## Componentes Shadcn UI

Para los componentes que Tremor no cubre:
- `Button` — botones de acción
- `Select` — filtros dropdown
- `Dialog` — modals si los hay
- `DropdownMenu` — menús contextuales
- `Tooltip` — para hovers en charts
- `Avatar` — usuario en header
- `Skeleton` — placeholders mientras carga

Instalar solo los que uses, on-demand con `npx shadcn-ui@latest add <component>`.

## Iconos

**Lucide React** para todo. Importar puntual:
```tsx
import { AlertCircle, TrendingUp, Calendar } from "lucide-react";
```

Tamaños estándar: 14px en línea con texto, 16px en botones, 20px en headers.

**No usar emojis** en la UI (excepto el ⚠️️ de Critical que ya viene de Monday).

## Comportamiento de estados

### Loading
- Skeleton placeholders con el shape del componente final (no spinners genéricos)
- Animación pulse muy sutil
- En tarjetas KPI: skeleton del número + skeleton del label

### Error
- Card con borde rojo sutil
- Mensaje claro: "No se pudo cargar — Reintentar"
- Si es error de auth: redirige a /login automáticamente

### Empty
- Mensaje contextual: "No hay items terminados con fecha tentativa en este período"
- Icon discreto centrado
- Si es porque todavía no hay datos en el sistema, mostrar onboarding hint

## Animaciones / transiciones

Mínimas y rápidas:
- `transition-colors duration-150` para hovers
- `transition-opacity duration-200` para mount/unmount
- **NO** animar números grandes (countup, etc.) — distrae y se ve "cute". Look profesional.
- **SI** animar entrada de cards en mount inicial: `fade in + translate-y-2 → 0` con stagger 50ms

## Comportamiento responsive

- **Desktop ≥1280px:** layout completo, 12 cols
- **Tablet 768-1279px:** 6 cols, KPI cards en 2x2, gráficos full-width
- **Móvil <768px:** 1 col, scroll vertical, todos los componentes apilados
  - **Importante:** funcional pero sin pulir. Es nice-to-have.
  - Cards más compactas en móvil
  - Tabla de vencidos: solo Código + Días vencido (resto en expand)

## Detalles que hacen la diferencia (estilo Datadog)

1. **Números con thousand separator** y unidades discretas: `1,234` no `1234`. Si son días, "5.2d" en metadata pequeña.
2. **Última actualización visible:** "Actualizado hace 23s" en el header. Refresh discreto en background.
3. **Tooltips ricos:** en barras de gráficos, mostrar conteo + porcentaje + lista corta de items
4. **Hover state notable** en filas de tabla: background sutilmente más claro
5. **Texto de captions en uppercase**, letter-spacing 0.05em, font-size 11px, color secondary. Para labels tipo "TIEMPO PROMEDIO".
6. **Línea de tendencia vertical** en gráficos cuando aplique
7. **Modo oscuro premium:** background NO es `#000` puro, es `#0a0a0a`. Eso evita el efecto OLED hueco.

## Lo que NO hacer

- ❌ Gradientes "modernos" en cards
- ❌ Sombras pronunciadas (Datadog usa sombras casi inexistentes)
- ❌ Bordes redondeados grandes (`rounded-2xl`). Máximo `rounded-md` (6px)
- ❌ Iconos con colores aleatorios decorativos
- ❌ Emojis en labels o títulos
- ❌ "Confetti" o celebraciones cuando algo se completa
- ❌ Charts 3D
- ❌ Animaciones largas (>300ms)

## Referencias

Cuando dudes, mira capturas reales de:
- Datadog dashboards
- Grafana paneles
- Linear analytics
- Vercel Analytics
- Mixpanel reports
