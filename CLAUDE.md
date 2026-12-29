# Conetza — reglas del proyecto

Conetza conecta personas con creadores de contenido: viewers que buscan qué ver o aprender (buscador público con IA) y creadores que se conectan entre sí (red de creadores). Este archivo dice cómo trabajar en este repo (specs) y en los tres repos de código que se clonan dentro de él.

## Antes de cada tarea

1. Leé `specs/PROJECT.md` (producto, arquitectura, decisiones y áreas) y, de la feature, `requirements.md` (qué y por qué),
   `design.md` (cómo) y `tasks.md` (orden, área y criterios). Cada feature vive en `specs/features/<ID>-<slug>/` (ej.: `conetza-mvp/`, `1-landing-demo/`).
2. Tomá la **primera tarea sin marcar** cuyas dependencias estén completas, salvo que el usuario indique otra.
3. Si la tarea contradice los requirements o `PROJECT.md`, mandan ellos. Si algo es ambiguo, **preguntá antes de implementar**.
4. Trabajá solo en lo que pide la tarea. No adelantes tareas futuras ni "mejores" decisiones registradas en "Decisiones (ADR)" de `PROJECT.md` sin consultar.

## Al terminar cada tarea

- Tests nuevos escritos y pasando; los existentes siguen en verde.
- Linters y tipos sin errores: `eslint` y `tsc` en `web/`; `ruff` y `mypy` en `pipeline/`.
- Marcá la tarea con `[x]` en `tasks.md`.
- Si cambiaste una decisión técnica, registrala en "Decisiones (ADR)" de `PROJECT.md`.
- Una tarea = un área = un branch y un PR **en el repo de esa área** (tabla "Áreas" de `PROJECT.md`), con
  `[ID] T-012: título` y `Closes #N`. El `[x]` de `tasks.md` va en un commit de este repo (Conetza).

## Estructura

Cuatro repos de GitHub. Este (Conetza) tiene las specs y la marca; cada carpeta de código es un repo
propio, clonado adentro e ignorado por el `.gitignore` de este repo. Cada git se maneja por separado
(`git -C web …`, `git -C pipeline …`).

```
conetza/        → Dieeid10/Conetza           specs, CLAUDE.md, docs/brand/
├── web/        → Dieeid10/conetza-web       Next.js (App Router, TypeScript, Tailwind)
├── pipeline/   → Dieeid10/conetza-search    Python: ingesta de Twitch, embeddings, retención 24 h, FastAPI /embed
└── supabase/   → Dieeid10/conetza-supabase  migraciones, seed.sql, tests pgTAP, config.jsonc
```

Para armarlo en otra máquina:

```bash
git clone git@github.com:Dieeid10/Conetza.git conetza && cd conetza
git clone git@github.com:Dieeid10/conetza-web.git web
git clone git@github.com:Dieeid10/conetza-search.git pipeline
git clone git@github.com:Dieeid10/conetza-supabase.git supabase   # la carpeta tiene que llamarse supabase/
```

## Comandos

```bash
cd supabase && npm install     # instala la CLI de Supabase (devDependency)
gh pr checks <N> -R Dieeid10/conetza-supabase --watch   # tests pgTAP: corren en el CI del PR
cd supabase && npx supabase db push --remote --dry-run   # después del merge, desde main: muestra qué aplicaría
cd supabase && npx supabase db push --remote    # la aplica al proyecto remoto (lo corre el usuario)
cd web && pnpm install        # dependencias (pnpm; una vez: npm install -g pnpm)
cd web && pnpm dev            # web en local
cd web && pnpm test           # vitest
cd web && pnpm lint && pnpm typecheck
cd pipeline && uv run pytest   # tests del pipeline
cd pipeline && uv run ruff check . && uv run mypy .
```

### Flujo de la base (sin Docker local)

La máquina de desarrollo tiene poca RAM: no se levanta Supabase local (`supabase start`, `db reset` y `test db` necesitan Docker).

1. Migración y tests pgTAP en un branch → PR en `conetza-supabase`.
2. El CI crea una base descartable, aplica las migraciones y corre pgTAP. Donde una tarea pide `db reset` o pgTAP, vale el CI en verde.
3. Merge → el usuario actualiza `main` y corre `npx supabase db push --remote`. El agente nunca aplica migraciones al proyecto remoto.
4. Una migración ya aplicada no se edita: se corrige con una migración nueva.

## Reglas no negociables

- **Esquema de base:** solo se cambia con una migración nueva en `supabase/migrations/`, nunca desde el dashboard, y con tests pgTAP de sus permisos.
- **Seguridad:** toda regla de negocio se hace cumplir en la base (RLS y funciones SQL), no solo en el frontend.
- **Secretos:** nunca en el código ni en commits. Van en `.env` (ignorado por git) y se documentan en el `.env.example` de cada repo de código. La service key de Supabase y las credenciales de Twitch nunca llegan al navegador.
- **Twitch:** nunca llamar a la API real en tests (usar respuestas grabadas). Los datos de canales no registrados se guardan como máximo 24 horas (RN-01). Respetar los límites de uso de la API.
- **Contenido adulto:** oculto por defecto en todo lo público.
- **Ranking:** el buscador nunca ordena por viewers de mayor a menor (RN-02).

## Estilo y lenguaje

- Interfaz en español rioplatense con voseo ("Buscá", "Descubrí", "Sumate").
- Nunca "chico", "pequeño" ni "bajo rendimiento" para referirse a un canal: decir "de nicho" o "recién empieza su camino" (RN-13).
- Colores, tipografía, espaciado y componentes salen de la guía de estilo de Conetza, en `docs/brand/` (tokens: `bg`, `surface`, `ink`, `coral`, `amber`, `teal`, etc.). Tema oscuro por defecto. No inventar colores nuevos.
- Código y nombres técnicos en inglés; textos de la interfaz en español.
