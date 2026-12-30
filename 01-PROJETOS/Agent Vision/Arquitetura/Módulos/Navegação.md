---
tipo: modulo
projeto: agent-vision
status: confirmado
criado: 2026-12-29
atualizado: 2026-12-29
origem: remove-unused-tabs
commits: [80fe546]
tags: []
---

# Navegação

## Responsabilidade

Cabeçalho e rotas em hash do app. Menu do projeto com Ao vivo, Time e Resumo, com `aria-current` só na tela aberta. Após navegar, o foco vai para o `main`.

Arquivos: `src/ui/shell/layout/layout.tsx` e `src/ui/shell/routes.tsx`.

## O que não faz

Não tem abas de Histórico nem de Monitoramento. Não redireciona endereços antigos.

## Dependências

- React Router 7 em hash.
- Textos de `src/ui/texts.ts`.
- Store de tema.

## Endpoints e eventos

Não há API.

Rotas:

- `#/` (lista de projetos)
- `#/p/:id/ao-vivo`
- `#/p/:id/time`
- `#/p/:id/resumo`
- `#/p/:id/monitoramento` (sem aba)

Qualquer outra, inclusive `historico` e `sessao/:sid`, mostra "Página não encontrada".

## Pontos de atenção

- A rota `*` não tem o parâmetro `id`, por isso aparece sem o menu.
- O parâmetro `?sessao=` da Ao vivo é o seletor de sessão e não tem relação com a rota removida.
- Time e Resumo ainda são telas vazias.
- O Monitoramento é acessível pelo cartão do projeto, pelo aviso de leitura indisponível, ao escolher projeto já salvo ou reautorizar e ao reabrir o app.
