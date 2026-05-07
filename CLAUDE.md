# CLAUDE.md

Archivo maestro de contexto para Claude CLI. Lee este archivo primero antes de cualquier tarea.

## Qué es este proyecto

Dashboard gerencial de **Requerimientos de TI** de ISIL Global. Lee datos de un tablero Monday.com vía API, calcula 6 KPIs estratégicos, y los presenta en una vista densa estilo Datadog/Grafana para revisión semanal por subgerencias y dirección de TI.

**No es un CRUD ni un sistema de gestión.** Es solo lectura — los datos se modifican en Monday, este dashboard los consume.

## Stack técnico

- **Next.js 15** (App Router) + **TypeScript estricto**
- **Tailwind CSS** + **Tremor** (componentes dashboard) + **Shadcn UI** (componentes generales)
- **NextAuth v5** con Google OAuth, restringido al dominio `@isil.pe`
- **Monday GraphQL API** como fuente de datos única, cache 60s vía `revalidate`
- **Recharts** solo si Tremor no alcanza para algún visual específico
- **Lucide React** para iconos
- Deploy en **Vercel**

## Convenciones de código

### Estructura de carpetas
```
app/
  api/
    auth/[...nextauth]/route.ts   # OAuth handlers
    monday/route.ts                # Endpoint server que llama Monday
  login/page.tsx                   # Pantalla de login si no autenticado
  page.tsx                         # Dashboard principal (única vista)
  layout.tsx                       # Layout global con providers
components/
  dashboard/                       # Todo lo específico del dashboard
  ui/                              # Componentes Shadcn (auto-generados)
lib/
  monday.ts                        # Cliente Monday API
  kpi-calculations.ts              # Lógica pura de cálculo de KPIs
  auth.ts                          # Configuración NextAuth
  types.ts                         # Tipos TypeScript del dominio
docs/                              # Documentación del proyecto
```

### Naming
- Componentes: `PascalCase` (KpiCard, HeatmapGerenciaPrioridad)
- Hooks/utils/funciones: `camelCase`
- Types/interfaces: `PascalCase` con sufijo descriptivo (`Requerimiento`, `KpiResult`)
- Files de componentes: `kebab-case.tsx` (kpi-card.tsx)
- Files de lib/utils: `kebab-case.ts`

### Patterns obligatorios

1. **Server Components por defecto.** Solo marca `"use client"` cuando necesites estado, eventos o hooks.
2. **Fetching en server**, nunca en client. Usa `fetch` con `next: { revalidate: 60 }`.
3. **Cálculos de KPI son funciones puras** en `lib/kpi-calculations.ts`. No mezclar con presentación.
4. **Los componentes de dashboard reciben datos ya calculados via props.** No hacen fetching ni cálculos pesados.
5. **TypeScript estricto.** No usar `any`. Si algo es desconocido, usa `unknown` y narrow.

### Anti-patterns que NO hacer
- ❌ NO uses `useState`/`useEffect` para fetching — Server Components lo hacen mejor
- ❌ NO inventes columnas o IDs de Monday — todos los IDs reales están en `docs/DATA_MODEL.md`
- ❌ NO uses Recharts para algo que Tremor ya hace
- ❌ NO instales librerías de UI extra (Material, Chakra, etc.) — solo Tremor + Shadcn
- ❌ NO crees páginas adicionales — diseño es 1 sola vista
- ❌ NO hardcodees el token de Monday — siempre `process.env.MONDAY_TOKEN`
- ❌ NO uses `dangerouslySetInnerHTML` para datos de Monday

## Cómo correr

```bash
npm install
cp .env.example .env.local        # llenar variables
npm run dev                        # localhost:3000
```

## Variables de entorno necesarias

Ver `.env.example`. Las claves son:
- `MONDAY_TOKEN` — token API Monday (NO commitear)
- `MONDAY_BOARD_ID_REQUERIMIENTOS` — `18412010266`
- `NEXTAUTH_URL` — http://localhost:3000 en dev
- `NEXTAUTH_SECRET` — generar con `openssl rand -base64 32`
- `GOOGLE_CLIENT_ID` y `GOOGLE_CLIENT_SECRET` — de Google Cloud Console
- `ALLOWED_DOMAIN` — `isil.pe`

## Documentación complementaria

Antes de trabajar en cada área, lee el doc correspondiente:

| Tarea | Lee primero |
|---|---|
| Trabajar con datos Monday | `docs/DATA_MODEL.md` |
| Implementar/modificar un KPI | `docs/KPI_SPEC.md` |
| Estilos / colores / componentes | `docs/DESIGN_SYSTEM.md` |
| Decisiones de arquitectura | `docs/TECH_STACK.md` |
| Contexto de negocio / usuarios | `docs/PROJECT.md` |

## Restricciones de comportamiento

- **No expongas el token Monday al cliente.** Todas las llamadas pasan por `app/api/monday/route.ts` (server-only).
- **Auth obligatorio.** Si el usuario no está autenticado o su email no es `@isil.pe`, redirige a `/login`.
- **No persistas datos.** Este dashboard no tiene base de datos propia. Si necesitas algo "persistente", revísalo conmigo antes.
- **No agregues telemetría/analytics** sin consultar (PostHog, GA, etc.).

## Estado actual del proyecto

Antes de generar código, asume que el proyecto **NO existe todavía**. Tu primera tarea probablemente sea bootstrappear el proyecto siguiendo este CLAUDE.md y los docs/.

Si el usuario te pide construir algo específico (un componente, una vista), primero verifica:
1. ¿Existe ya el setup base? Si no, crea el setup primero.
2. ¿Está documentado en `docs/`? Si sí, sigue la spec.
3. ¿Implica cambios estructurales (nuevas dependencias, nuevas rutas)? Confirma con el usuario antes.
