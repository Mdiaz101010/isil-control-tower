# DATA_MODEL.md — Estructura de datos

## Fuente de datos

**Monday.com workspace:** `isil-global.monday.com`

**Tablero único de este dashboard:** Requerimientos de TI

```
Board ID: 18412010266
Board URL: https://isil-global.monday.com/boards/18412010266
Group ID: group_mm33ks0b   (único grupo: "Seguimiento de requerimientos")
```

## Columnas del tablero (IDs reales — usar exactamente estos)

| Columna visible | Column ID | Tipo Monday | Notas |
|---|---|---|---|
| Name | `name` | name | Título del requerimiento |
| Código RQ | `text_mm33c5n9` | text | Formato `RQ-XXX`, generado externamente |
| Empresa | `text_mm338e4z` | text | ISIL / HARSON / Santa Catalina |
| Detalle | `text_mm33v6mv` | text | Descripción del requerimiento |
| Fecha Inicio | `date_mm3368rg` | date | Cuándo se creó el requerimiento |
| Fecha En Proceso | `date_mm335hcc` | date | Cuándo pasó a En proceso (manual) |
| Fecha Tentativa Fin | `date_mm33ayz2` | date | Compromiso de cierre |
| Fecha Final | `date_mm33pxg5` | date | Cuándo se cerró efectivamente |
| Avance | `text_mm3380hf` | text | Notas de progreso |
| Estado | `color_mm33tt7f` | status | Ver opciones abajo |
| Gerencia | `dropdown_mm33ybwq` | dropdown | Multi-select. Ver opciones abajo |
| Responsable | `multiple_person_mm336k0d` | people | Gestor TI asignado |
| Gestión Problemas | `dropdown_mm33t6x8` | dropdown | SI / NO |
| Prioridad | `color_mm33jvad` | status | Ver opciones abajo |
| Horas estimadas | `numeric_mm3367vg` | numbers | No usado en KPIs etapa 1 |
| Link Correo | `link_mm33p7f2` | link | URL al hilo de Gmail original |
| Solución | `text_mm33ma8a` | text | Resolución cuando se cierra |

## Opciones válidas de los campos enumerados

### Estado (`color_mm33tt7f`)
```
Por iniciar    (id: 17, color: gris)
En proceso     (id: 0,  color: naranja)
Terminado      (id: 1,  color: verde)
Stand By       (id: 2,  color: rojo)
Cancelado      (id: 5,  color: gris claro)
Por Estimar    (id: 3,  color: azul)
```

**Estados activos** (cuentan en backlog): `Por iniciar`, `En proceso`, `Stand By`, `Por Estimar`
**Estados cerrados:** `Terminado`, `Cancelado`

### Prioridad (`color_mm33jvad`)
```
Critical ⚠️️    (id: 10,  con emoji exacto)
High           (id: 110)
Medium         (id: 109)
Low            (id: 7)
```

**IMPORTANTE:** El label de Critical incluye el emoji `⚠️️` (con dos selectores de variación). En código, usar exactamente la string que Monday devuelve.

### Gerencia (`dropdown_mm33ybwq`) — multi-select
```
comercial
administración y finanzas
académico
RRHH
I+D
Santa Catalina
TI
HARSON
```

**Nota:** algunas comparten nombre con Empresa (Santa Catalina, HARSON). Eso es correcto — es la gerencia interna que solicita.

### Gestión Problemas (`dropdown_mm33t6x8`)
```
SI
NO
```

## Mapeo de Responsables (Monday user_ids del equipo TI)

```typescript
export const TEAM_MEMBERS = {
  29387876: { name: 'Marco Diaz Zavala',                   alias: 'mdiaz' },
  41783818: { name: 'Santiago Farfan',                     alias: 'sfarfan' },
  90278972: { name: 'Jhosep Acuña',                        alias: 'jacuna' },
  90278974: { name: 'Carlos Piero Junior Merino Carpio',  alias: 'pmerino' },
  98474350: { name: 'Estefano Vilela Zarate',              alias: 'evilela' },
  99929585: { name: 'Sebastian Antonio Saldaña Rodriguez', alias: 'ssaldana' },
  // Alex Silva (asilva) NO tiene cuenta Monday todavía
}
```

## Query GraphQL principal

Esta es la query base que consume todo el dashboard. Devuelve todos los items con sus column_values relevantes:

```graphql
query GetRequerimientos($boardId: ID!) {
  boards(ids: [$boardId]) {
    items_page(limit: 200) {
      cursor
      items {
        id
        name
        column_values {
          id
          text
          value
        }
      }
    }
  }
}
```

**Endpoint:** `https://api.monday.com/v2`

**Headers:**
```
Authorization: <MONDAY_TOKEN>
API-Version: 2024-01
Content-Type: application/json
```

**Paginación:** si hay >200 items, el response trae `cursor`. Para la siguiente página:

```graphql
query NextPage($cursor: String!) {
  next_items_page(cursor: $cursor, limit: 200) {
    cursor
    items { id name column_values { id text value } }
  }
}
```

## Estructura de respuesta — entender los campos

Cada `column_value` trae:
- `id`: el column_id (ver tabla arriba)
- `text`: representación legible (ej: "En proceso", "High", "RRHH")
- `value`: JSON crudo, útil para fechas y people

### Ejemplos de `value` por tipo

**Date** (`date_mm3368rg`):
```json
{"date":"2026-04-15","time":"09:30:00","changed_at":"2026-04-15T14:30:00.000Z"}
```

**Status** (`color_mm33tt7f`):
```json
{"index":0,"post_id":null,"changed_at":"2026-05-01T10:15:00.000Z"}
```
El `index` mapea a la opción (0=En proceso, 1=Terminado, etc.). Mejor usar `text` para legibilidad.

**Dropdown** (`dropdown_mm33ybwq`):
```json
{"ids":[3,7]}
```
Ids son los de la opción. `text` te da los nombres separados por coma: `"académico, TI"`.

**People** (`multiple_person_mm336k0d`):
```json
{"personsAndTeams":[{"id":98474350,"kind":"person"}]}
```
**Importante:** `text` aquí trae el **nombre del usuario** (ej: "Estefano Vilela Zarate"), no el id. Para mapear a alias, cruzar con `TEAM_MEMBERS`.

**Numbers** (`numeric_mm3367vg`):
```json
"4.5"
```
Viene como string. Convertir con `Number()`.

**Link** (`link_mm33p7f2`):
```json
{"url":"https://mail.google.com/...","text":"Abrir en Gmail","changed_at":"..."}
```

**Text** (todos los `text_*`):
El `value` viene como string JSON-escaped: `"\"contenido\""`. Mejor usar siempre `text` directamente, que ya viene parseado.

## Tipos TypeScript del dominio

Crear en `lib/types.ts`:

```typescript
// Estados posibles en el tablero
export type Estado =
  | 'Por iniciar'
  | 'En proceso'
  | 'Terminado'
  | 'Stand By'
  | 'Cancelado'
  | 'Por Estimar';

export type Prioridad = 'Critical ⚠️️' | 'High' | 'Medium' | 'Low';

export type Gerencia =
  | 'comercial'
  | 'administración y finanzas'
  | 'académico'
  | 'RRHH'
  | 'I+D'
  | 'Santa Catalina'
  | 'TI'
  | 'HARSON';

export type Empresa = 'ISIL' | 'HARSON' | 'Santa Catalina';

// Item normalizado después de parsear Monday
export interface Requerimiento {
  id: string;                       // Monday item id
  codigoRQ: string;                 // RQ-XXX
  nombre: string;
  detalle: string;
  empresa: string;                  // text libre, no enum
  responsable: {
    id: number;
    name: string;
    alias?: string;                 // del TEAM_MEMBERS
  } | null;
  fechaInicio: Date | null;
  fechaEnProceso: Date | null;
  fechaTentativa: Date | null;
  fechaFinal: Date | null;
  avance: string;
  estado: Estado;
  gerencia: Gerencia[];             // multi
  gestionProblemas: 'SI' | 'NO' | null;
  prioridad: Prioridad | null;
  horasEstimadas: number | null;
  linkCorreo: string | null;
  solucion: string;
}

// Respuesta cruda de Monday (lo que devuelve la API)
export interface MondayItem {
  id: string;
  name: string;
  column_values: Array<{
    id: string;
    text: string | null;
    value: string | null;
  }>;
}
```

## Función de parseo

Crear en `lib/monday.ts` una función `parseRequerimiento(item: MondayItem): Requerimiento` que tome el item crudo y devuelva el objeto normalizado. Usar los column IDs de la tabla arriba.

## Caching

- **Server-side fetch con `revalidate: 60`** (Next.js ISR)
- Esto garantiza que cada request al dashboard hace MAX 1 query a Monday por minuto
- En desarrollo (`npm run dev`), el revalidate se ignora; vas a hacer queries cada refresh

## Notas adicionales

- **Volumen actual:** ~140 items en el board (19 activos + ~120 cerrados/cancelados históricos). Una sola página GraphQL los trae todos.
- **Sheets como fuente:** existe un Google Sheets sincronizado pero NO lo usamos en este dashboard. Es respaldo histórico.
- **Rate limit Monday:** 5M puntos/min. Cada query consume ~50 puntos. Imposible llegar al límite con polling de 60s.
