# Relatório de Investigação de Eventos de Segurança

## 1. Objetivo

Documentar a investigação de eventos de falha de autenticação registrados no sistema Ubuntu e coletados pelo Splunk Enterprise.

O objetivo é praticar a coleta, filtragem, interpretação e análise de eventos de segurança utilizando a linguagem SPL (Search Processing Language).

## 2. Ambiente analisado

| Componente | Configuração |
|---|---|
| Sistema operacional | Ubuntu 26.04 LTS |
| Ferramenta SIEM | Splunk Enterprise |
| Índice | `soc_lab` |
| Fonte de dados | `/var/log/auth.log` |
| Tipo de evento | `linux_secure` |

## 3. Atividade realizada

Foi configurada a coleta de registros de autenticação do Linux no Splunk.

Após a ingestão dos dados, foram realizadas consultas SPL para identificar eventos relacionados a falhas de autenticação.

Durante a investigação, foram identificados registros associados aos usuários:

- `socadmin`
- `rodolfo_n1`

Também foram identificados os seguintes processos nos registros:

- `gdm-password`
- `su-l`
- `su`
- `sudo`

## 4. Consultas utilizadas e explicação dos comandos

### 4.1 Pesquisa de eventos de autenticação

```spl
index=soc_lab sourcetype=linux_secure "authentication failure"
```

**Objetivo:** localizar registros relacionados a falhas de autenticação.

**Explicação:**

- `index=soc_lab`: seleciona o índice do laboratório.
- `sourcetype=linux_secure`: filtra os registros de segurança do Linux.
- `"authentication failure"`: procura eventos que contenham essa expressão.

### 4.2 Identificação de usuários

```spl
index=soc_lab sourcetype=linux_secure "authentication failure"
| rex "user=(?<user>\S+)"
| stats count by user
| sort - count
```

**Objetivo:** identificar os usuários envolvidos e contabilizar as ocorrências.

**Explicação:**

- `rex`: extrai informações utilizando expressões regulares.
- `user=(?<user>\S+)`: extrai o nome do usuário para o campo `user`.
- `stats count by user`: contabiliza os eventos agrupados por usuário.
- `sort - count`: organiza os resultados em ordem decrescente.

### 4.3 Análise temporal

```spl
index=soc_lab sourcetype=linux_secure "authentication failure"
| rex "user=(?<user>\S+)"
| timechart span=1m count by user
```

**Objetivo:** visualizar a distribuição das falhas de autenticação ao longo do tempo.

**Explicação:**

- `rex`: extrai o nome do usuário.
- `timechart`: cria uma série temporal.
- `span=1m`: agrupa os eventos em intervalos de um minuto.
- `count`: contabiliza os eventos.
- `by user`: separa os resultados por usuário.

### 4.4 Análise por processo

```spl
index=soc_lab sourcetype=linux_secure "authentication failure"
| rex "pam_unix\((?<process>[^:]+)"
| stats count by process
| sort - count
```

**Objetivo:** identificar os processos associados aos eventos de falha de autenticação.

**Explicação:**

- `rex`: extrai informações dos registros utilizando Regex.
- `pam_unix\((?<process>[^:]+)`: identifica o nome do processo após `pam_unix(` e armazena no campo `process`.
- `stats count by process`: contabiliza os eventos agrupados por processo.
- `sort - count`: ordena os resultados da maior para a menor quantidade.

## 5. Resultados observados

A investigação identificou eventos associados aos usuários `socadmin` e `rodolfo_n1`.

Na análise por processo, foram identificados:

- `gdm-password`
- `su-l`
- `su`
- `sudo`

Esses resultados demonstram a possibilidade de utilizar o Splunk para identificar usuários e processos relacionados a falhas de autenticação.

A presença desses registros, isoladamente, não comprova uma atividade maliciosa. É necessário analisar o contexto de cada evento.

## 6. Conclusão

A atividade permitiu desenvolver conhecimentos práticos em:

- Coleta e monitoramento de logs.
- Utilização do Splunk Enterprise.
- Consultas com SPL.
- Expressões regulares (Regex).
- Extração e agrupamento de campos.
- Análise temporal.
- Investigação de falhas de autenticação.

## 7. Próximas atividades

- Aprofundar a investigação dos eventos.
- Desenvolver consultas SPL adicionais.
- Construir um dashboard de monitoramento SOC.
- Documentar novas investigações.
