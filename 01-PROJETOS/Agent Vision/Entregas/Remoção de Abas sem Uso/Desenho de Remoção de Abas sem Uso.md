---
tipo: desenho
projeto: agent-vision
status: confirmado
criado: 2026-12-29
atualizado: 2026-12-29
origem: remove-unused-tabs
commits: [80fe546, f27e434, b755359, 07dc45a]
tags: []
---

# Desenho de Remoção de Abas sem Uso

## Resumo

Apagar duas entradas do menu, duas rotas, o tratamento especial da rota de sessão e cinco textos; trocar um link.

Requisitos: [[Requisitos de Remoção de Abas sem Uso]]

Entregue conforme o desenho, sem divergência.

## Módulos afetados

- `src/ui/shell/layout/layout.tsx`
- `src/ui/shell/routes.tsx`
- `src/ui/screens/live/live.tsx`
- `src/ui/texts.ts`

## Contratos

- `#/p/:id/ao-vivo`, `/time` e `/resumo`: três abas, com a atual marcada.
- `#/p/:id/monitoramento`: três abas, nenhuma marcada.
- `historico` e `sessao/:sid`: caem na rota `*`, sem parâmetro `id` e por isso sem menu.
- O parâmetro `?sessao=` da Ao vivo permanece.

## Dados

Nenhuma mudança.

## Telas

- "Trocar de projeto" é link simples para `/`.
- Após navegar, o foco vai para o `main`.
- Sem redirecionamento dos endereços antigos.

Diferenças aceitas em relação às pranchas:

- Instalacao marca "Ao vivo"; aqui nenhuma aba é marcada.
- Estados desenha botão primário; aqui é link, até o restante do DS3.

## Dependências novas

Nenhuma.

## Riscos

- Favoritos antigos caem em "Página não encontrada".
- Reabrir o app leva a uma tela sem aba marcada.

## ADRs

Nenhum.
