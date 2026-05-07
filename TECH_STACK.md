# TECH_STACK.md — Decisiones técnicas

## Stack final

### Framework
**Next.js 15+ con App Router**

Razones:
- Server Components → fetching directo de Monday API en server, sin exponer token
- ISR con `revalidate` → cache de 60s sin trabajo extra
- Optimización automática (image, fonts, code splitting)
- Deploy 1-click en Vercel
- TypeScript de primera clase

### Lenguaje
**TypeScript con `strict: true`**

Razones:
- Modelo de datos de Monday tiene mucha forma a tipear
- Auto-complete y validación al refactorizar
- `noImplicitAny`, `strictNullChecks` activos

### UI Components
**Tremor + Shadcn UI + Tailwind CSS**

Por qué Tremor:
- Hecho específicamente para dashboards
- Componentes como `<Metric>`, `<BarList>`, `<CategoryBar>` resuelven 70% de lo que necesitamos sin código custom
- Compatible con Tailwind, no impone su sistema de estilos
- Look denso/profesional alineado con la inspiración Datadog

Por qué Shadcn:
- Para todo lo que Tremor no tiene (Select, Dialog, DropdownMenu, etc.)
- Componentes copy-paste, no es una dependencia black-box
- Customización total

Por qué NO usar Material UI / Chakra / Mantine:
- Pesados, look genérico, override del diseño es pelear contra el framework
- No están pensados para dashboards densos

### Charts
**Tremor charts (que envuelven Recharts internamente)**

Si Tremor no alcanza para un chart específico (heatmap custom, sankey), usar **Recharts** directamente. Está incluido transitivamente.

**NO** usar D3 directamente para Etapa 1. Es overkill para 6 KPIs estándar.

### Auth
**NextAuth v5 (Auth.js) con Google Provider**

Razones:
- Integración nativa con Next.js App Router
- OAuth con Google es el flujo natural para `@isil.pe`
- Manejo de sesiones server-side
- Restricción por dominio en callback `signIn`

### Datos
**Monday GraphQL API** como fuente única.

Razones (por qué NO Sheets):
- Real-time vs delay de 5 min
- Una capa menos = menos puntos de falla
- Latencia similar
- Tu tablero ya es la fuente de verdad

### Caching
**Next.js ISR con `revalidate: 60`**

```typescript
const data = await fetch('https://api.monday.com/v2', {
  // ...
  next: { revalidate: 60 }
});
```

- Cache shared a nivel server
- Si 100 usuarios cargan el dashboard al mismo tiempo, solo 1 request a Monday cada 60s
- En desarrollo se ignora (refresh = nuevo fetch)

**NO** usar React Query / SWR en el cliente. Server Components son la respuesta correcta.

### Estilos
**Tailwind CSS v3+ con Tremor preset**

Configuración base en `tailwind.config.ts`:
```typescript
import type { Config } from 'tailwindcss';

const config: Config = {
  content: [
    "./app/**/*.{ts,tsx}",
    "./components/**/*.{ts,tsx}",
    "./node_modules/@tremor/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      // ver DESIGN_SYSTEM.md para tokens
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
      colors: {
        // tokens propios + override de Tremor
      },
    },
  },
  plugins: [
    require('@headlessui/tailwindcss'),
  ],
};
```

### Deploy
**Vercel**

- Push a `main` → deploy automático
- Preview deployments en PRs
- Variables de entorno en dashboard Vercel
- Edge runtime para `app/api/monday/route.ts` si necesitas latencia mínima (pero probablemente Node.js es suficiente)

## Estructura de carpetas (final)

```
isil-dashboard/
├── app/
│   ├── (authenticated)/         # route group con auth obligatoria
│   │   ├── layout.tsx           # verifica session, sino redirect a /login
│   │   └── page.tsx             # Dashboard principal — única vista
│   ├── api/
│   │   ├── auth/
│   │   │   └── [...nextauth]/
│   │   │       └── route.ts     # handlers NextAuth
│   │   └── monday/
│   │       └── route.ts         # endpoint server que llama Monday API
│   ├── login/
│   │   └── page.tsx             # pantalla de login
│   ├── layout.tsx               # layout root con ThemeProvider, fonts
│   └── globals.css              # tokens CSS, base styles
├── components/
│   ├── dashboard/
│   │   ├── kpi-cards.tsx        # 4 tarjetas resumen
│   │   ├── tiempo-prioridad.tsx # KPI 3
│   │   ├── tiempo-etapas.tsx    # KPI 4
│   │   ├── top-gerencias.tsx    # KPI 5
│   │   ├── heatmap-prioridad-gerencia.tsx  # KPI 6
│   │   ├── tabla-vencidos.tsx   # tabla detallada
│   │   ├── header.tsx           # header del dashboard
│   │   └── filtros-globales.tsx # (Etapa 2)
│   ├── ui/                      # generados por shadcn-ui
│   │   ├── button.tsx
│   │   ├── select.tsx
│   │   └── ...
│   └── theme-toggle.tsx         # switch dark/light
├── lib/
│   ├── monday.ts                # cliente Monday: fetch, parse, types
│   ├── kpi-calculations.ts      # funciones puras para los 6 KPIs
│   ├── auth.ts                  # configuración NextAuth
│   ├── types.ts                 # types compartidos del dominio
│   └── utils.ts                 # cn() helper, formatters de fecha, etc.
├── docs/
│   ├── PROJECT.md
│   ├── DATA_MODEL.md
│   ├── KPI_SPEC.md
│   ├── DESIGN_SYSTEM.md
│   └── TECH_STACK.md
├── .env.example
├── .env.local                   # NO commitear
├── .gitignore
├── CLAUDE.md
├── README.md
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── components.json              # config de shadcn-ui
└── package.json
```

## Flujo de datos

```
Usuario → Vercel → Server Component
                    ↓
              fetch Monday API (cache 60s)
                    ↓
              parseRequerimientos(rawItems)
                    ↓
              calcularKPIs(requerimientos)
                    ↓
              Pasa props a componentes
                    ↓
              HTML al cliente
```

**Cero fetching en cliente.** Si el usuario refresca, vuelve a ejecutar el server component (con cache).

## Auth flow

```
1. Usuario entra a /
2. middleware.ts verifica session
3. Si no hay session → redirect /login
4. /login muestra "Sign in with Google"
5. Usuario autentica con Google
6. NextAuth callback signIn:
   - Si email no termina en @isil.pe → throw "Acceso denegado"
   - Si OK → crea session
7. Usuario vuelve a /
8. Dashboard carga con datos
```

Implementar en `lib/auth.ts`:
```typescript
import GoogleProvider from "next-auth/providers/google";

export const authOptions = {
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
  ],
  callbacks: {
    async signIn({ profile }) {
      const allowed = process.env.ALLOWED_DOMAIN!;
      return profile?.email?.endsWith(`@${allowed}`) ?? false;
    },
  },
};
```

## Variables de entorno

`.env.example`:
```env
# Monday API
MONDAY_TOKEN=
MONDAY_BOARD_ID_REQUERIMIENTOS=18412010266

# NextAuth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=                    # openssl rand -base64 32

# Google OAuth (Google Cloud Console)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Restricción de dominio
ALLOWED_DOMAIN=isil.pe
```

## Setup Google OAuth (resumen)

1. Ir a [console.cloud.google.com](https://console.cloud.google.com)
2. Crear proyecto nuevo (o usar existente)
3. APIs & Services → Credentials → Create OAuth Client ID
4. Tipo: Web application
5. Authorized redirect URIs:
   - `http://localhost:3000/api/auth/callback/google` (dev)
   - `https://<tu-app>.vercel.app/api/auth/callback/google` (prod)
6. Copiar Client ID y Secret a `.env.local`

## Rendimiento esperado

| Métrica | Target |
|---|---|
| First Contentful Paint | <1.5s |
| Time to Interactive | <2s |
| Lighthouse Performance | >90 |
| Tamaño bundle JS | <200kb gzipped |

Trucos para llegar:
- Server Components por defecto = bundle JS mínimo
- `next/font` para Inter (sin FOIT)
- Tremor + Shadcn ya son tree-shakeable
- Imágenes vía `next/image` si las hubiera

## Testing (no obligatorio Etapa 1)

Si llegas a tener tiempo, recomendado:
- **Vitest** para `lib/kpi-calculations.ts` (cobertura crítica)
- **Playwright** para smoke test del dashboard renderizado

NO hacer tests de:
- Componentes con datos (Storybook es mejor opción si los necesitas)
- Llamadas a Monday (mock + integration en Etapa 2)

## Observabilidad (Etapa 2)

Cuando esté en producción:
- Vercel Analytics (free tier suficiente)
- Sentry para errores (opcional)
- Logs de Monday API requests para debug

## Decisiones que NO tomamos hoy

- **Base de datos:** no hay. Si en Etapa 2 necesitas histórico de KPIs, evaluar Vercel Postgres / Supabase
- **Cron jobs:** si quieres reportes semanales por email, usar Vercel Cron (gratis hasta cierto límite)
- **Multi-tenancy:** este dashboard es solo para ISIL Global. Si crece, repensar
- **Internacionalización:** todo en español, no se necesita i18n
- **Storybook:** no, salvo que el equipo crezca

## Mantenimiento esperado

- **IDs de Monday cambian si renombras columnas:** poco probable, pero documentado en `DATA_MODEL.md`
- **Tokens caducan:** revocar y regenerar el `MONDAY_TOKEN` cada cierto tiempo (buena práctica). Cambiar en Vercel env vars.
- **Dependencias:** actualizar Next.js cada major. Tremor y Shadcn son estables.
- **Onboarding nuevo dev:** este repo + estos docs deberían bastarle. Si algo no está claro, mejorar el doc.
