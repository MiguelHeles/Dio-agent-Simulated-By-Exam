# Relatório de Atividade — Especialização de Agente em AppSec

## 1. Objetivo

A atividade teve como objetivo personalizar e especializar o agente Hermes para atuar na área de Application Security (AppSec), com foco na identificação, análise, prevenção e correção de vulnerabilidades em aplicações.

O desenvolvimento foi realizado a partir do projeto DIO Agent, utilizando instruções, arquivos de conhecimento e uma nova skill para orientar o comportamento do agente em atividades relacionadas à segurança de aplicações.

## 2. Análise da vulnerabilidade

Inicialmente, foi analisado um código Python responsável por realizar a autenticação de usuários por meio de consultas a um banco de dados SQLite.

Durante a análise, foi identificada uma vulnerabilidade de SQL Injection, causada pela construção de consultas SQL utilizando concatenação de informações fornecidas pelo usuário.

Essa prática permite que entradas externas interfiram na estrutura da consulta SQL, podendo comprometer a autenticação e a segurança das informações armazenadas.

A vulnerabilidade foi relacionada ao CWE-89 (Improper Neutralization of Special Elements used in an SQL Command) e ao OWASP Top 10, categoria A03:2021 — Injection.

Também foi utilizada a referência MITRE ATT&CK T1190 — Exploit Public-Facing Application, considerando sua relação contextual com a exploração de aplicações expostas.

## 3. Correção implementada

Após a identificação da vulnerabilidade, o código foi corrigido utilizando consultas parametrizadas (*prepared statements*), por meio dos parâmetros separados da instrução SQL.

Essa abordagem impede que os dados fornecidos pelo usuário sejam interpretados diretamente como parte do comando SQL, reduzindo o risco de injeção de comandos.

Também foi realizada uma nova análise do código corrigido para verificar se a falha identificada havia sido mitigada.

## 4. Especialização do agente

Para especializar o agente em AppSec, foram realizadas as seguintes alterações no projeto:

- **AGENTS.md:** atualização das instruções e inclusão da nova especialização na estrutura de skills do agente.
- **agent/persona.md:** adaptação da personalidade e do comportamento do agente para atuar como especialista em segurança de aplicações.
- **agent/app.py:** implementação do exemplo em Python com a correção da vulnerabilidade de SQL Injection.
- **agent/knowledge/security-basics.md:** criação de uma base de conhecimento com conceitos fundamentais de segurança, incluindo vulnerabilidade, ameaça, risco e os princípios de confidencialidade, integridade e disponibilidade.
- **skills/vulnerability-analysis/SKILL.md:** criação de uma skill com procedimentos para identificação, análise, classificação, correção e validação de vulnerabilidades.
- **skills/vulnerability-analysis/README.md:** documentação da nova skill e de sua finalidade.

## 5. Testes e validação do comportamento

Também foi realizado um teste de comportamento do agente utilizando um cenário hipotético de um servidor Ubuntu com serviços de rede e firewall.

O objetivo foi verificar se o agente buscaria compreender o ambiente, as permissões disponíveis e o escopo autorizado antes de recomendar comandos ou procedimentos técnicos.

O teste permitiu observar a importância da coleta de contexto, da confirmação de autorização e da adoção de medidas preventivas antes da realização de qualquer análise.

Foram registradas evidências do desenvolvimento, das alterações nos arquivos e das interações realizadas durante a atividade.

## 6. Ferramentas utilizadas

- **Python:** implementação e correção do código de autenticação.
- **SQLite:** banco de dados utilizado no exemplo de autenticação.
- **VS Code:** edição dos arquivos e organização do projeto.
- **Git e GitHub:** gerenciamento e publicação do projeto.
- **Hermes Agent:** interação e validação do comportamento do agente especializado.
- **OWASP, CWE e MITRE ATT&CK:** referências utilizadas para classificação e contextualização da vulnerabilidade.

## 7. Conclusão

A atividade possibilitou aplicar conceitos de segurança de aplicações, identificar uma vulnerabilidade de SQL Injection e implementar uma correção utilizando consultas parametrizadas.

Além da correção do código, foi possível compreender como personalizar um agente de inteligência artificial por meio de arquivos de instruções, documentação e skills especializadas.

O projeto resultou em uma estrutura de agente orientada à análise de vulnerabilidades, com foco em boas práticas de desenvolvimento seguro, prevenção de riscos e utilização responsável de ferramentas de cibersegurança.

A experiência contribuiu para o desenvolvimento de conhecimentos práticos em Python, AppSec, análise de vulnerabilidades e organização de projetos utilizando Git e GitHub.
