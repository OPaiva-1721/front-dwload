# DWLoad — front-end

Interface web do DWLoad: cole o link de um vídeo (YouTube, Instagram, TikTok, Twitter/X), escolha formato e qualidade e baixe em **MP4** ou **MP3**. O progresso aparece em tempo real e os downloads ficam salvos num histórico local.

React 19 · TypeScript (strict) · Vite · TanStack Query · Zustand · React Router 7 · react-hook-form + Zod · Vitest

> O back-end (ASP.NET Core, Hangfire, yt-dlp + ffmpeg) está em [back-dwload](https://github.com/OPaiva-1721/back-dwload).

## Como funciona

```
URL colada ──► GET /api/metadata ──► preview (título, miniatura, qualidades)
                                          │
              escolhe formato/qualidade ──┘
                         │
         POST /api/downloads ──► jobId ──► EventSource (SSE) ──► barra de progresso
                                                     │
                                                     └──► done: link do arquivo + histórico
```

1. O link colado é normalizado (`extractUrl`) e validado com Zod.
2. Com debounce, o front busca os metadados e mostra o preview do vídeo.
3. O usuário escolhe MP4/MP3 e a qualidade; o download é criado na API.
4. O progresso chega por **Server-Sent Events** com `EventSource` nativo.
5. Ao terminar, o link fica disponível até expirar e o item vai para o histórico (persistido com Zustand).

## Estrutura

```
src/
  app/            layout, rotas e providers
  components/     peças visuais compartilhadas (cursor, canvas de fundo, barra de progresso)
  features/
    download/     fluxo principal: api, hooks, schemas, store e views (idle → baixando → pronto/erro)
    history/      histórico de downloads
    tweaks/       painel de ajustes visuais
  hooks/          hooks genéricos (useDebouncedValue)
  lib/            cliente HTTP, validação das variáveis de ambiente, mock da API
```

Organizado por **feature**: cada uma tem sua própria API, hooks, schemas e store.

## Rodando

Requisitos: Node 20+ e pnpm.

```bash
pnpm install
pnpm dev          # http://localhost:5173
```

### Variáveis de ambiente

| Variável | Descrição |
|---|---|
| `VITE_API_URL` | URL base da API |
| `VITE_USE_MOCK_SSE` | `true` simula o progresso sem precisar do back-end |

As variáveis são validadas com Zod na inicialização; se faltar alguma, o app avisa na hora.

## Scripts

| Comando | O que faz |
|---|---|
| `pnpm dev` | servidor de desenvolvimento |
| `pnpm build` | checa tipos e gera o build de produção |
| `pnpm test` | testes com Vitest |
| `pnpm typecheck` | só checagem de tipos |
| `pnpm lint` | ESLint |

## Testes e CI

Hooks (`useCreateDownload`, `useJobStream`, `useMetadata`), schemas, stores e utilitários têm testes com Vitest + Testing Library. O GitHub Actions roda typecheck e testes a cada push e pull request.
