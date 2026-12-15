# Relatório de Investigação de Eventos de Segurança

## 1. Objetivo

Documentar a investigação de eventos de falha de autenticação registrados no sistema Ubuntu e coletados pelo Splunk Enterprise.

O objetivo é praticar a coleta, filtragem, interpretação e análise de eventos de segurança utilizando a linguagem SPL (Search Processing Language).

## 2. Atividade realizada

Foi configurada a coleta de registros de autenticação do Linux no Splunk.

Após a ingestão dos dados, foram realizadas consultas SPL para identificar eventos relacionados a falhas de autenticação.

Durante a investigação, foram identificados registros associados aos seguintes usuários:

- `socadmin`
- `rodolfo_n1`

## 3. Consultas utilizadas e explicação dos comandos

### 3.1 Pesquisa de eventos de autenticação

```spl
index=soc_lab sourcetype=linux_secure "authentication failure"
```

**Objetivo:** localizar registros relacionados a falhas de autenticação.

**Explicação dos filtros:**

- `index=soc_lab`: limita a pesquisa aos eventos armazenados no índice `soc_lab`.
- `sourcetype=linux_secure`: filtra os eventos classificados com esse tipo de fonte, relacionado a registros de segurança do Linux.
- `"authentication failure"`: procura essa expressão exata no conteúdo dos eventos.

### 3.2 Identificação de usuários

```spl
index=soc_lab sourcetype=linux_secure "authentication failure"
| rex "user=(?<user>\S+)"
| stats count by user
| sort - count
```

**Objetivo:** identificar os usuários presentes nos registros e contabilizar as ocorrências.

**Explicação dos comandos:**

- `index=soc_lab`: seleciona o índice do laboratório.
- `sourcetype=linux_secure`: seleciona os registros de segurança do Linux.
- `"authentication failure"`: filtra os eventos que contêm a expressão indicada.
- `|`: encaminha os resultados para o próximo comando.
- `rex`: utiliza expressões regulares (Regex) para extrair informações dos eventos.
- `user=(?<user>\S+)`: procura o campo `user=` e extrai seu conteúdo para um novo campo chamado `user`.
- `stats count by user`: contabiliza a quantidade de eventos agrupados por usuário.
- `sort - count`: organiza os resultados em ordem decrescente de quantidade.

### 3.3 Análise temporal dos eventos

```spl
index=soc_lab sourcetype=linux_secure "authentication failure"
| rex "user=(?<user>\S+)"
| timechart span=1m count by user
```

**Objetivo:** visualizar a distribuição das falhas de autenticação ao longo do tempo.

**Explicação dos comandos:**

- `index=soc_lab`: seleciona os eventos do índice do laboratório.
- `sourcetype=linux_secure`: filtra os registros de segurança do Linux.
- `"authentication failure"`: procura eventos relacionados a falhas de autenticação.
- `rex`: extrai informações utilizando expressões regulares.
- `user=(?<user>\S+)`: identifica o nome do usuário no registro.
- `timechart`: gera uma análise dos eventos ao longo do tempo.
- `span=1m`: agrupa os eventos em intervalos de um minuto.
- `count`: contabiliza a quantidade de eventos.
- `by user`: separa os resultados de acordo com cada usuário.

## 4. Resultados observados

Durante a investigação inicial, foram identificados registros de falhas de autenticação associados aos usuários:

- `socadmin`
- `rodolfo_n1`

Também foi realizada uma análise temporal para observar a distribuição desses eventos.

Os registros demonstram a possibilidade de utilizar o Splunk para centralizar, filtrar e investigar eventos de autenticação do Linux.

## 5. Conclusão

A atividade permitiu desenvolver conhecimentos práticos em:

- Coleta e monitoramento de logs.
- Utilização do Splunk Enterprise.
- Consultas com SPL.
- Expressões regulares (Regex).
- Extração e agrupamento de campos.
- Análise temporal de eventos.
- Investigação de falhas de autenticação.

Essa atividade faz parte do desenvolvimento de um laboratório prático de Blue Team, com foco em monitoramento e análise de eventos de segurança.

## 6. Próximas atividades

- Investigar a origem dos eventos de autenticação.
- Analisar a frequência das falhas.
- Desenvolver consultas SPL adicionais.
- Construir um dashboard de monitoramento SOC.
- Documentar novas investigações.
