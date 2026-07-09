# nome-do-projeto

<!-- Uma frase: o que este sistema faz e pra quem. -->

## Stack

- Vite + React + TypeScript + Tailwind + shadcn/ui
- Supabase (Postgres + RLS + Edge Functions)
- Deploy: <!-- Vercel prebuilt | GitHub Pages | Lovable -->

## Rodando do zero

```bash
bun install
cp .env.example .env   # preencha as variáveis
bun run dev
```

## Scripts

| Comando | O que faz |
|---|---|
| `bun run dev` | servidor de desenvolvimento |
| `bun run build` | build de produção |
| `bun run test` | testes |
| `bunx tsc --noEmit` | typecheck |

## Deploy

<!-- Passo a passo objetivo. Se é Lovable gitsync: commit → push → aplicar no Lovable com project_id explícito. -->

## Banco

Migrations em `supabase/migrations/`. Toda tabela nova nasce com RLS ligada.

---

Padrões da casa: [ENGINEERING.md](https://github.com/vertexdevs-hq/.github/blob/main/ENGINEERING.md)
