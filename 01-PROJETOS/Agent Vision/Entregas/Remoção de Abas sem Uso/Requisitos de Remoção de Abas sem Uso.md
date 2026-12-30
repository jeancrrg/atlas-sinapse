---
tipo: requisitos
projeto: agent-vision
status: confirmado
criado: 2026-12-29
atualizado: 2026-12-29
origem: remove-unused-tabs
commits: [80fe546, f27e434, b755359, 07dc45a, bed96be, efabcbf]
tags: []
---

# Requisitos de Remoção de Abas sem Uso

## Problema

O menu tem cinco abas (Ao vivo, Time, Histórico, Resumo, Monitoramento), e o design system define três. Histórico e Sessão são telas vazias, sem prancha.

## Objetivo

Menu com as três abas do design, Histórico retirado por completo e Monitoramento acessível fora do menu.

## Dentro do escopo

- Remover as duas abas.
- Remover as rotas `/p/:id/historico` e `/p/:id/sessao/:sid`.
- Trocar "Ver histórico" por "Trocar de projeto" na Ao vivo sem sessão ativa.
- Remover textos sem uso.
- Ajustar testes e documentação.

## Fora do escopo

- Restante do DS3 e DS4.
- Aparência de "Luzes apagadas" além do link.
- Mudanças na tela e na rota de Monitoramento.
- Telas Time e Resumo.
- Dados de histórico de execuções.
- Destino ao reabrir ou reautorizar projeto (segue Monitoramento).

## Regras

- As seções do projeto são Ao vivo, Time e Resumo.
- Monitoramento sai só do menu.
- Histórico sai por completo, e o endereço antigo cai em "Página não encontrada".
- Sem sessão ativa, a ação é "Trocar de projeto" e leva à lista de projetos.

## Critérios de aceite

- **CA-01:** menu "Seções" com exatamente Ao vivo, Time e Resumo, nessa ordem, e só a tela aberta marcada como atual.
- **CA-02:** `#/p/:id/monitoramento` abre com as três abas e nenhuma marcada.
- **CA-03:** "Configurar monitoramento" no cartão abre o Monitoramento do projeto.
- **CA-04:** o mesmo link na Ao vivo com leitura indisponível abre o Monitoramento.
- **CA-05:** escolher projeto já salvo ou reautorizar abre o Monitoramento, como hoje.
- **CA-06:** `#/p/:id/historico` mostra "Página não encontrada" com "Voltar para Projetos" e sem o menu.
- **CA-07:** o mesmo para `#/p/:id/sessao/s1`.
- **CA-08:** em "Luzes apagadas" existe "Trocar de projeto", não existe "Ver histórico", e o link abre a lista de projetos por clique ou teclado.
- **CA-09:** `texts.ts` sem `screens.history`, `screens.session`, `nav.history`, `nav.monitoring` e `live.seeHistory`.
- **CA-10:** `docs/user-stories/e3-monitoring.md` não cita aba Monitoramento.
- **CA-11:** `implementation-plan.md` registra a remoção como feita e o restante do DS3 como pendente.

Acrescentados na reabertura da demanda:

- **CA-12:** a etiqueta do robô reserva 8 px por letra, com limite de 116 px, e o nome não aparece cortado até esse limite.
- **CA-13:** o teste de cancelar o diálogo de nome espera o diálogo aberto e o campo focado antes do Esc.

## Dúvidas resolvidas

Decisões do usuário:

- Tirar só a aba do Monitoramento.
- Remover tudo do Histórico.
- Branch base: master.

## Resultado da validação

Validação do qa-agent e conferência do tech lead: CA-01 a CA-11 PASS.

- **Ressalva:** CA-04 é verificado pelo endereço do link, sem clique em teste.
- **NÃO VALIDADO:** comparação visual com a prancha.

Reabertura da demanda:

- **CA-12:** PASS.
- **CA-13:** PASS (20 de 20 repetições no Windows e em Linux).
- **NÃO VALIDADO:** aparência das etiquetas mais largas; escritório cheio com nomes de 13 letras ou mais.
