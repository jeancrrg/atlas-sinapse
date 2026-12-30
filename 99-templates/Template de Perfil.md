---
tipo: perfil
projeto: <nome-do-projeto>
status: rascunho
criado: <AAAA-MM-DD>
atualizado: <AAAA-MM-DD>
origem: <descricao-da-branch ou mapeamento-inicial>
commits: []
tags: []
---

# Perfil do <Projeto>

## Situação

<rascunho: há comandos ainda não executados | confirmado: comandos executados com sucesso>

## Branch base

<nome da branch>

## Áreas ativas

<backend, frontend, mobile, dados, infra>

## Padrões

<convenções próprias deste projeto>

**Exceções às skills de padrões:** <exceção aprovada, motivo e demanda de origem>

## Restrições

<o que não pode mudar e por quê>

## Módulos

### <nome-do-módulo>

- **Caminho:** <pasta no projeto>
- **Tipo:** <web, mobile, API ou dados>
- **Linguagens e versões:** <linguagem e versão>
- **Skill da linguagem:** <squad-standards-linguagem ou "sem skill">
- **Agente responsável:** <nome do agente>

| Comando | Valor | Situação |
|---|---|---|
| Instalar | <comando> | NÃO VALIDADO |
| Rodar | <comando> | NÃO VALIDADO |
| Testar tudo | <comando> | NÃO VALIDADO |
| Testar arquivos específicos, sem cobertura | <comando ou "não há"> | NÃO VALIDADO |
| Compilar, sem testes | <comando> | NÃO VALIDADO |
| Formatar arquivos específicos | <comando ou "não há"> | NÃO VALIDADO |
| Lint | <comando> | NÃO VALIDADO |
| Build | <comando> | NÃO VALIDADO |

**Ambiente de teste**

- **Variáveis necessárias:** <nomes, sem valores, e caminho do .env.example; ou "não usa">
- **Serviços necessários:** <banco, fila ou outro, e como iniciar localmente; ou "nenhum">
- **Testes que usam banco:** <sim ou não, e comando para rodar os demais sem ele, se existir>
- **Banco de teste:** <local ou descartável, com servidor e nome, sem usuário nem senha>
- **Confirmação do banco:** <pendente | confirmado pelo usuário em AAAA-MM-DD | não se aplica>

## Comandos globais

<só em monorepo, se existirem>
