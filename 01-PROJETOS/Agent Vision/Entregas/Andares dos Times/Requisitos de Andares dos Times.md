---
tipo: requisitos
projeto: agent-vision
status: substituido
criado: 2026-12-29
atualizado: 2026-12-29
origem: team-floors
commits: []
tags: []
---

# Requisitos de Andares dos Times

> Substituído antes da implementação. A definição aprovada em 2026-12-29 ("uma pasta `.claude` = um time") não vale mais; o conteúdo abaixo é histórico. Ver [[Decisões de Andares dos Times]], que lista o que é aproveitável.

## Problema

O app organiza a visualização por "projeto"; o seletor "Time" mostra texto fixo "principal"; a casca (DS3) não segue o design system nos estados vazios/erro nem na abertura da Instalação.

## Objetivo

Escolher e trocar de time pelo nome, sem "projeto" como entidade do app, e nenhum estado sem saída.

## Dentro do escopo

- Uma pasta `.claude` = um time = um andar; o nome digitado é o nome do time.
- Remover o seletor Projeto.
- O seletor Time troca de andar.
- "projeto" vira "time" só onde é o item do app.
- DS3: cabeçalho de 52, Instalação por navegação, estados Sem time, Sem sessão ativa, Permissão expirada, Erro de leitura e Carregando.

## Fora do escopo

- Cores dos agentes (DS4).
- Cena 5b.
- ADR-020.
- Edição de instruções (US-26) e estado "Instruções mudaram no disco".
- Mais de um time por pasta.
- Renomear time.
- Telas Time e Resumo.
- Redesenho da tela de times e dos passos da Instalação.
- Renomear código interno e rotas.

## Regras

- Acesso só à `.claude`.
- Times já salvos continuam valendo.
- Erro fica no lugar do conteúdo, nunca toast, e não some sozinho.

## Critérios de aceite

- **CA-01:** barra da Ao vivo só com Time e Sessão.
- **CA-02:** Time mostra o nome do time, nunca "principal".
- **CA-03:** as opções do Time são os times salvos, com o atual marcado.
- **CA-04:** trocar de time abre a Ao vivo do outro, sem filtro nem detalhe do anterior.
- **CA-05:** no teclado, as setas não trocam; Enter troca.
- **CA-06:** troca para time sem acesso ou sem pasta mostra o estado correspondente, sem dados do anterior.
- **CA-07:** diálogo "Adicionar time" com campo "Nome do time"; cria andar e opção.
- **CA-08:** times salvos antes aparecem com o mesmo nome e ordem.
- **CA-09:** tela inicial com título "Times · agent-vision" e textos de time.
- **CA-10:** demais telas e estados com textos de time.
- **CA-11:** "projeto" só quando é o repositório no disco.
- **CA-12:** demonstração com nome "time-demo".
- **CA-13:** cabeçalho de 52px com marca, abas Ao vivo, Time e Resumo, e tema.
- **CA-14:** tela inicial com marca e tema, sem abas.
- **CA-15:** time sem monitoramento abre a Instalação (andar, seletor, reabrir, pasta já salva).
- **CA-16:** time instalado abre a Ao vivo pelos mesmos caminhos; a demo abre a Ao vivo.
- **CA-17:** time desatualizado ou com problema abre a Instalação.
- **CA-18:** link "Configurar monitoramento" no andar.
- **CA-19:** estado Sem time (nenhum salvo): "Nenhum escritório aberto", "Escolha a pasta de um time para ver os agentes." e botão "Abrir escritório".
- **CA-20:** estado Sem sessão ativa com botão primário "Trocar de time".
- **CA-21:** "Trocar de time" abre a tela inicial.
- **CA-22:** sessão que começa aparece sem clique.
- **CA-23:** Carregando mostra skeleton anunciado como status, sem botão.
- **CA-24:** Permissão expirada mostra o selo "Permissão expirada" e o botão "Reautorizar".
- **CA-25:** reautorizar com sucesso abre o time.
- **CA-26:** acesso negado ou falha mantém o estado; a falha mostra "Algo deu errado. Tente de novo."
- **CA-27:** Erro de leitura no lugar do conteúdo, com "Tentar de novo", sem citar `events.jsonl`.
- **CA-28:** "Tentar de novo" reabre o time.
- **CA-29:** nome repetido é recusado ao adicionar (ignora maiúsculas e espaços nas pontas); repetidos antigos ficam.

## Dúvidas resolvidas

- Time é a pasta `.claude`.
- DS3 e times numa só demanda.
- Instalação: só a navegação.
- "projeto" permanece só onde é o repositório.
- O selo é "Permissão expirada".
- O tema fica na tela inicial.
- Nome repetido é recusado.
