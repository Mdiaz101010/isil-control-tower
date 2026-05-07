# ISIL Dashboard — Requerimientos de TI

Dashboard gerencial de **Requerimientos de TI** de ISIL Global. Visualiza el estado del backlog, tiempos de resolución, demanda por gerencia y compromisos vencidos en una vista densa estilo Datadog/Grafana.

**Solo lectura.** La data se modifica en Monday.com, este dashboard la consume.

---

## Para Claude Code / desarrolladores

Antes de hacer cualquier cambio, lee:

1. **`CLAUDE.md`** — convenciones, anti-patterns, índice de contexto
2. **`docs/PROJECT.md`** — contexto de negocio
3. **`docs/DATA_MODEL.md`** — IDs de Monday, tipos, queries
4. **`docs/KPI_SPEC.md`** — qué calcula cada KPI y cómo
5. **`docs/DESIGN_SYSTEM.md`** — paleta, tipografía, componentes
6. **`docs/TECH_STACK.md`** — decisiones técnicas, arquitectura

---

## Stack

- Next.js 15 (App Router) + TypeScript
- Tailwind CSS + Tremor + Shadcn UI
- NextAuth v5 con Google OAuth (restringido a `@isil.pe`)
- Monday GraphQL API (cache server-side 60s)
- Deploy en Vercel

---

## Setup local

### 1. Clonar e instalar

```bash
git clone <este-repo>
cd isil-dashboard
npm install
```

### 2. Variables de entorno

```bash
cp .env.example .env.local
```

Editar `.env.local` con valores reales (ver sección de credenciales abajo).

### 3. Correr en desarrollo

```bash
npm run dev
```

Abrir [http://localhost:3000](http://localhost:3000). Te va a redirigir a login.

---

## Obtener credenciales

### Token Monday

1. Iniciar sesión en `isil-global.monday.com`
2. Avatar (esquina superior derecha) → **Developers**
3. **My access tokens** → **Show** → copiar
4. Pegarlo en `.env.local` como `MONDAY_TOKEN`

### Google OAuth (para auth)

1. Ir a [console.cloud.google.com](https://console.cloud.google.com)
2. Crear proyecto (ej: "ISIL Dashboard")
3. **APIs & Services** → **Credentials** → **Create Credentials** → **OAuth client ID**
4. Tipo: **Web application**
5. Authorized JavaScript origins:
   - `http://localhost:3000` (dev)
   - `https://<tu-app>.vercel.app` (prod)
6. Authorized redirect URIs:
   - `http://localhost:3000/api/auth/callback/google` (dev)
   - `https://<tu-app>.vercel.app/api/auth/callback/google` (prod)
7. Copiar Client ID y Client Secret a `.env.local`

### NextAuth secret

```bash
openssl rand -base64 32
```

Pegar el output en `NEXTAUTH_SECRET`.

---

## Variables de entorno completas

```env
# Monday
MONDAY_TOKEN=                                   # token API personal
MONDAY_BOARD_ID_REQUERIMIENTOS=18412010266      # tablero de requerimientos

# NextAuth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=                                # generar con openssl

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Restricción de dominio
ALLOWED_DOMAIN=isil.pe
```

---

## Comandos útiles

```bash
npm run dev          # desarrollo localhost:3000
npm run build        # build de producción
npm run start        # servir build
npm run lint         # ESLint
npm run typecheck    # TS sin emitir
```

---

## Deploy a Vercel

1. `git push` a un repo en GitHub
2. Importar el repo en [vercel.com](https://vercel.com)
3. Agregar todas las variables de `.env.local` en el dashboard de Vercel
4. **Importante:** cambiar `NEXTAUTH_URL` a la URL de producción
5. Actualizar Authorized redirect URIs en Google Cloud Console con la URL de producción
6. Deploy

Después de deploy:
- Cada `git push` a `main` despliega automático
- Los PRs generan preview deployments
- Logs en tiempo real en el dashboard Vercel

---

## Estructura del proyecto

Ver `docs/TECH_STACK.md` sección "Estructura de carpetas".

---

## Decisiones por las que pasamos (resumen)

| Decisión | Elegimos | Por qué |
|---|---|---|
| Plataforma | Next.js + Tremor | Look denso, server components, deploy fácil |
| Datos | Monday API directo | Real-time, una capa menos |
| Auth | Google OAuth `@isil.pe` | Estándar, sin gestión de usuarios |
| Cache | ISR 60s | Balance fresh / no saturar API |
| Móvil | Nice-to-have | Audiencia es gerencia desktop |
| Pantallas | 1 sola vista | Foco, no dispersión |

---

## Roadmap

- [x] Etapa 1: 6 KPIs en una vista
- [ ] Etapa 2: KPIs por gestor, drill-down, tendencias
- [ ] Etapa 3: Auto-fechas, alertas, PDF semanal por email

---

## Soporte

Si algo no funciona:
1. Revisar logs en consola (`npm run dev`) o en Vercel
2. Verificar que el token Monday no esté expirado
3. Verificar que el email del usuario termine en `@isil.pe`
4. Consultar `docs/` antes de cambiar nada estructural
