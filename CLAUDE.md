# Conetza — reglas del proyecto

Conetza conecta personas con creadores de contenido: viewers que buscan qué ver o aprender (buscador público con IA) y creadores que se conectan entre sí (red de creadores). Este archivo dice cómo trabajar en este repo.

## Antes de cada tarea

1. Leé `specs/001-collab-match/spec.md` (qué y por qué), `plan.md` (cómo) y `tasks.md` (orden y criterios).
2. Tomá la **primera tarea sin marcar** cuyas dependencias estén completas, salvo que el usuario indique otra.
3. Si la tarea contradice el spec, el spec manda. Si algo es ambiguo, **preguntá antes de implementar**.
4. Trabajá solo en lo que pide la tarea. No adelantes tareas futuras ni "mejores" decisiones registradas en `plan.md` §12 sin consultar.

## Al terminar cada tarea

- Tests nuevos escritos y pasando; los existentes siguen en verde.
- Linters y tipos sin errores: `eslint` y `tsc` en `web/`; `ruff` y `mypy` en `pipeline/`.
- Marcá la tarea con `[x]` en `tasks.md` en el mismo cambio.
- Si cambiaste una decisión técnica, registrala en `plan.md` §12.
- Una tarea = un branch y un PR, con un mensaje que diga qué tarea cierra (ej. `T-012: cliente de Twitch`).

## Estructura

```
web/        Next.js (App Router, TypeScript, Tailwind)
pipeline/   Python: ingesta de Twitch, embeddings, retención 24 h, FastAPI /embed
supabase/   migraciones, seed.sql, tests pgTAP, config.toml
specs/      spec, plan y tareas
```

## Comandos

```bash
supabase start                 # base local
supabase db reset              # recrea el esquema y corre seed.sql
supabase test db               # tests pgTAP
cd web && npm run dev          # web en local
cd web && npm test             # vitest
cd pipeline && uv run pytest   # tests del pipeline
cd pipeline && uv run ruff check . && uv run mypy .
```

## Reglas no negociables

- **Esquema de base:** solo se cambia con una migración nueva en `supabase/migrations/`, nunca desde el dashboard, y con tests pgTAP de sus permisos.
- **Seguridad:** toda regla de negocio se hace cumplir en la base (RLS y funciones SQL), no solo en el frontend.
- **Secretos:** nunca en el código ni en commits. Van en `.env` (ignorado por git) y se documentan en `.env.example`. La service key de Supabase y las credenciales de Twitch nunca llegan al navegador.
- **Twitch:** nunca llamar a la API real en tests (usar respuestas grabadas). Los datos de canales no registrados se guardan como máximo 24 horas (RN-01). Respetar los límites de uso de la API.
- **Contenido adulto:** oculto por defecto en todo lo público.
- **Ranking:** el buscador nunca ordena por viewers de mayor a menor (RN-02).

## Estilo y lenguaje

- Interfaz en español rioplatense con voseo ("Buscá", "Descubrí", "Sumate").
- Nunca "chico", "pequeño" ni "bajo rendimiento" para referirse a un canal: decir "de nicho" o "recién empieza su camino" (RN-13).
- Colores, tipografía, espaciado y componentes salen de la guía de estilo de Conetza (tokens: `bg`, `surface`, `ink`, `coral`, `amber`, `teal`, etc.). Tema oscuro por defecto. No inventar colores nuevos.
- Código y nombres técnicos en inglés; textos de la interfaz en español.
