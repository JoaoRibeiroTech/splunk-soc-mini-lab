# Arquitetura do Laboratório SOC com Splunk

## 1. Visão geral

O laboratório foi desenvolvido com o objetivo de praticar atividades de Blue Team, utilizando o Splunk Enterprise para coleta, monitoramento e análise de eventos de segurança do Linux.

O ambiente permite investigar registros de autenticação, identificar falhas de acesso e desenvolver consultas para análise de eventos.

## 2. Ambiente utilizado

| Componente | Tecnologia |
|---|---|
| Sistema operacional | Ubuntu 26.04 LTS |
| Plataforma de virtualização | VirtualBox |
| SIEM | Splunk Enterprise |
| Fonte de dados | `/var/log/auth.log` |
| Índice do Splunk | `soc_lab` |
| Tipo de evento | `linux_secure` |

## 3. Arquitetura de funcionamento

O fluxo de funcionamento do laboratório é composto pelas seguintes etapas:

1. O Ubuntu gera registros de autenticação.
2. O Splunk monitora o arquivo `/var/log/auth.log`.
3. Os registros são enviados para o índice `soc_lab`.
4. As consultas SPL permitem pesquisar e analisar os eventos.
5. Os resultados são utilizados para investigar possíveis atividades suspeitas.

## 4. Configuração realizada

- Instalação do Splunk Enterprise no Ubuntu.
- Criação de um usuário dedicado para executar o Splunk.
- Configuração das permissões necessárias para leitura dos logs.
- Criação do índice `soc_lab`.
- Configuração da coleta do arquivo `/var/log/auth.log`.
- Definição do tipo de evento `linux_secure`.

## 5. Objetivo da arquitetura

Permitir a construção de um ambiente prático de monitoramento de segurança, simulando atividades realizadas por analistas SOC em processos de identificação e investigação de eventos.
