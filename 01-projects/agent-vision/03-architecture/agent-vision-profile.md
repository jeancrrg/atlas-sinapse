---
tipo: perfil
projeto: agent-vision
status: rascunho
criado: 2026-12-29
atualizado: 2026-12-29
origem: remove-unused-tabs
commits: []
tags: []
---

# Perfil de agent-vision

## Situação

Rascunho: há comandos ainda não executados.

Pacote npm único, versão 0.0.0, licença MIT. SPA sem backend mais coletor Node embutido. Levantamento de 2026-12-29.

## Branch base

master (confirmada pelo usuário). PR com merge commit, Conventional Commits em inglês.

## Áreas ativas

- Tela Ao vivo: `src/ui/screens/live`, `src/ui/viz`, `src/ui/kit`, `src/ui/scene`, `src/domain`, `e2e`.
- Navegação: três abas ([[navigation]]).

## Padrões

- Prettier: tab, largura 4, 100 colunas, aspas simples, LF.
- TypeScript strict com `noUncheckedIndexedAccess`, `noUnusedLocals`, `noUnusedParameters` e `verbatimModuleSyntax`.
- Tipo explícito em variáveis, parâmetros e retornos.
- Lint sem avisos.
- Camadas impostas por `eslint-plugin-boundaries`:
    - `ui` importa `ui`, `application` e `domain`;
    - `application` importa `domain`, `ports` e `contract`;
    - `adapters` importa `ports`, `domain` e `contract`;
    - `domain` importa só `domain` e `contract`;
    - `collector` importa só `contract`;
    - `main.tsx` compõe.
- Componente em pasta própria kebab-case com `.tsx`, `.module.css` e `.test.tsx`.
- Exportação nomeada.
- Sem comentários no código.
- Textos pt-BR em `src/ui/texts.ts` com interface `Texts`.
- Identificadores em inglês e rotas em português, em hash.
- CSS Modules com tokens.
- Testes no formato "should ... when ...".

**Exceções às skills de padrões:** nenhuma, pois não há skills disponíveis.

## Restrições

- Sem backend e sem rede após o carregamento (CSP `connect-src 'none'`).
- Acesso só à `.claude` do projeto monitorado; escrita só em caminhos permitidos, com confirmação.
- Coletor sem dependências, saída sempre 0; mudança nele incrementa `COLLECTOR_VERSION`.
- `src/ui/tokens` e `src/ui/assets/pixel` são exportados e não se editam à mão.
- Chrome e Edge desktop, Windows 10+ e Linux, largura mínima 1280 px, WCAG 2.2 AA.
- Cobertura de `src/domain` com 90% ou mais de linhas; `project-session` com 100% de ramos.
- Sem deploy até o usuário aprovar o MVP, e quem publica é ele.

## Módulos

### agent-vision (módulo único)

- **Caminho:** `.`
- **Tipo:** web
- **Linguagens e versões:** TypeScript 6.0.3, CSS Modules, JavaScript ESM em `scripts/` e `sandbox/`; Node >= 22.13.0; React 19.3.1, React Router 7.18.6, Zustand 5.1.0, Zod 4.6.7, Vite 8.4.2, Vitest 5.1.2, Playwright 1.65.2
- **Skill da linguagem:** sem skill
- **Agente responsável:** frontend-agent (interface); demais áreas a definir quando houver demanda

| Comando | Valor | Situação |
|---|---|---|
| Instalar | `npm ci` | passou em 2026-12-29 (Linux, contêiner) |
| Rodar | `npm run dev` (sempre abre a demonstração) | NÃO VALIDADO |
| Testar | `npm run test` | passou em 2026-12-29 (Windows) |
| Lint | `npm run lint` | passou em 2026-12-29 (Windows) |
| Build | `npm run build` (não checa tipos) | passou em 2026-12-29 (Windows), dentro do e2e |

**Ambiente de teste**

- **Variáveis necessárias:** não usa (sem variáveis obrigatórias, sem `.env`)
- **Serviços necessários:** nenhum (sem serviços externos; IndexedDB no navegador e JSONL em pasta)
- **Testes que usam banco:** não
- **Banco de teste:** não se aplica
- **Confirmação do banco:** não se aplica

## Comandos globais

| Comando | Observação | Situação |
|---|---|---|
| `npm ci` | | passou em 2026-12-29 (Linux, contêiner) |
| `npm run dev` | sempre abre a demonstração | NÃO VALIDADO |
| `npm run build` | não checa tipos | passou em 2026-12-29, dentro do e2e |
| `npm run preview` | porta 4173 | passou em 2026-12-29, dentro do e2e |
| `npm run lint` | | passou em 2026-12-29 |
| `npm run typecheck` | | passou em 2026-12-29 |
| `npm run format:check` | | passou em 2026-12-29 |
| `npm run test` | 84 arquivos, 1869 testes | passou em 2026-12-29 |
| `npm run e2e` | gera build e usa a porta 4173; 208 testes | passou em 2026-12-29 (Windows e Linux) |
| `npm run design:check` | | passou em 2026-12-29 |
| `npm run audit` | | passou em 2026-12-29 |
| `npm run build:collector` | | passou em 2026-12-29, dentro do e2e |

No Windows: 1869 testes unitários e 208 E2E. Em Linux: `npm ci` e o E2E completo (208 testes) passaram em Ubuntu 24.04 com Node 22.13.0, no contêiner `mcr.microsoft.com/playwright:v1.65.2-noble`.

CI em `pull_request`, Ubuntu 24.04.
