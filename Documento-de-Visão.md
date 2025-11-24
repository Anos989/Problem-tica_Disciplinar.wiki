# 1. Escopo do Projeto
Delimitar as características desse projeto. Descrever do que se trata, deixando claro o contexto abordado.

Nesse projeto tenta resolver o problema recorrente de advertências para alunos no qual ainda se usa o método antigo do papel e caneta, tenta-se criar um sistema no qual o aluno sempre recebe sua notificação de advertência sem falhas (acontecer um desencontro entre aluno e docente), poder não somente o controle disciplinar disciplinar atribuir essas notificações como também os professores do aluno (também ter acesso a nome, disciplina e dados do ofício), atribuir um meio para que o aluno saiba quantas propagandas tem e quantas faltam para ser suspenso ou algo pior, notificar o coordenador sempre que o professor atribuir alguma publicidade, os pais também devem ser notificados toda vez que o aluno sofrer uma punição e o também quando o aluno para suspenso ou expulso para não operar situações em que o aluno seja expulso e os pais fiquem revoltados pois não sabem da situação escolar do filho.     

# 2. Problema

## 2.1 Instrução do Problema
| | |
|---|---|
|**O Problema**|**Descrição**|
|Medida Disciplinar contra alunos que quebram as regras do instituto|Como resolver esse problema e como comunicar os pais dos responsáveis|
|**O que afeta**|Afeta tanto o aluno quanto a imagem do instituto|
|**O impacto do problema é**|O fato de somente a direção do instituto poder adicionar ou remover essas advertências torna o processo lento e demorado, causando problemas para os professores e coordenação sem citar o fato da desinformação para os pais que muitas vezes não sabem de nada até que se torne algo mais grave|
|**Uma solução seria**|Criação de um sistema que automatize essa função de notificar tanto a coordenação do instituto quanto os pais do alunos e a possibilidade de professores poderem atribuir também essas notificações|

## 2.2 Problemas a serem resolvidos
Criar um meio de gerenciar essas advertências dadas para os alunos, um meio no qual a coordenação tenha acesso a essas advertências (Professores também). Os pais também possam ter um meio de serem notificados quando isso acontecer, um meio para notificar tanto o aluno quanto o pai caso o aluno esteja já em uma zona de riso para ser suspenso ou ter uma matrícula cancelada e por fim um meio para que o professor ou a gestão de ensino possa ter acesso a todas as advertências que aquele aluno tem no geral de uma forma pratica e rápida.

# 3. Descrição da Parte Interessada e do Usuário

# Parte Interessada
| | |
|---|---|
|**Parte Interessada**|**Descrição**|
|Reitoria do Instituto|Ela funciona como a “sede central” que coordena, supervisiona e define as políticas gerais para todos os campu ligados ao instituto.|
|Direção do Campus|Administra o campus|
|Coordenador do Curso|Responsável pelo curso e pelas normas dos alunos no qual eles seguem orienta também os professores|
|Professor|Orienta os alunos e quem sabe o que lese fazem durante o período de aula, também sabem com mais facilidade se eles quebram alguma norma|
|MEC|Órgão regulador que define normas e padrões para a educação superior responsável pela administração de ensino|

|||
|---|---|
|**Usuário**|**Descrição**|
|Aluno|- Recebe notificações de advertência imediatamente após serem registradas. Tem acesso ao histórico de advertências, faltas e status disciplinar. Visualiza quantas advertências acumulou e quantas faltam para resultar em suspensão ou expulsão. Mantém transparência no acompanhamento de sua própria situação escolar. Garante que não haja desencontro de informações entre docente e discente.|
|Professor|- Pode registrar advertências diretamente no sistema para os alunos que leciona. Tem acesso à ficha do aluno (nome, turma, disciplina, dados do ofício). Integra o registro de ocorrências disciplinares sem depender exclusivamente da equipe de controle disciplinar. Aciona automaticamente notificações ao coordenador após registrar uma advertência.|
|Controle Disciplinar|- Responsável por validar, revisar e acompanhar todas as advertências inseridas pelos professores. Pode criar novas advertências, editar ou remover se necessário. Monitora alunos com alto número de ocorrências. Gerencia critérios de suspensão, expulsão e advertências gerais. Garante que notificações sejam entregues corretamente a alunos, professores, coordenadores e pais.|
|Coordenador|- Recebe notificações automáticas sempre que um professor registra uma advertência. Acompanha o comportamento dos alunos e o volume de advertências por turma e disciplina. Pode intervir em casos críticos antes que evoluam para suspensão/expulsão. Supervisiona a atuação dos professores e da equipe disciplinar.|
|Pais e Responsáveis|- São notificados automaticamente toda vez que o aluno receber qualquer punição (advertência, suspensão ou expulsão). Recebem informações detalhadas para evitar conflitos ou falta de conhecimento sobre a situação escolar do filho. Acompanham a evolução disciplinar do aluno e recebem alertas sobre riscos de suspensão. Garante que o responsável esteja sempre ciente, evitando situações de “surpresa” ou reclamações posteriores.|
|Direção|- Acesso global aos registros disciplinares. Pode gerar relatórios gerais para tomada de decisões administrativas. Supervisiona coordenadores e políticas de disciplina da escola.|

# 4. Visão Geral do Produto

Um produto com intuito de ajudar uma instituição de ensino a melhorar o sistema de advertências de uma forma que se tenha o máximo de eficiência nesse sistema de forma que ele seja intuitivo tanto para a gestão do instituto quanto para os pais e alunos.  

## 4.1 Perspectiva do Produto

O sistema de Advertências Escolares é uma aplicação web/mobile integrada ao ambiente acadêmico da instituição. Ele substitui completamente o processo tradicional de registros disciplinares feitos em papel e dependentes exclusivamente da equipe administrativa.

Funcionamento do Produto:

Um sistema centralizado de registros disciplinares, acessível por professores, coordenadores, controle disciplinar, direção, alunos e pais.

Uma plataforma de comunicação automática, garantindo que nenhuma advertência, suspensão ou expulsão passe despercebida.

Um painel de acompanhamento para cada perfil de usuário.

Um meio de prevenção de conflitos, permitindo que pais e alunos saibam claramente o que está acontecendo.

Uma ferramenta de apoio à gestão, gerando relatórios e gráficos para tomada de decisão institucional.

## 4.2 Resumo dos Recursos

|||
|---|---|
|Registro de Advertências|Professores e a gestão disciplinar conseguem registrar ocorrências de maneira rápida e intuitiva|
|Notificações Automáticas|Um sistema que envia assim que detecta qualquer inconsistência na ficha do aluno|
|Painel do Aluno|O aluno consegue acompanhar em tempo real as advertências e os riscos que ele corre de forma completa|
|Gestão Disciplinar|Controle disciplinar gerencia penalidades e casos também aplica suspensões|
|Acompanhamento dos Pais|Pais recebem notificações sempre que o aluno sofre punições e acompanham sua situação.|
|Sistema de Alerta|Notifica aluno, pais e coordenação quando o aluno está próximo de suspensão/expulsão.|
|Registro Integrado por Disciplina|Liga cada advertência ao professor, disciplina e motivo, garantindo rastreabilidade.|
# 5. Recursos do Produto (Funcionalidades)
|||
|---|---|
|**Funcionalidades**|**Descrição**|
|Registro de Advertências|Permite que professores e a equipe disciplinar registrem advertências no sistema de forma rápida e padronizada. Cada advertência contém: motivo, data, disciplina, professor responsável e nível de gravidade. O registro gera notificações automáticas ao aluno, pais e coordenador.|
|Notificações Automáticas|O sistema envia alertas instantâneos para todos os envolvidos: alunos, pais/responsáveis, coordenador e equipe disciplinar. Notificações são enviadas em casos de advertência, suspensão, expulsão ou quando o aluno atinge limites críticos de penalidades.|
|Painel do Aluno|O aluno pode visualizar quantas advertências possui, seus detalhes, quantas faltam para suspensão/expulsão, e o histórico completo das ocorrências. O painel impede desencontros de informações entre aluno e docente.|
|Gerenciamento Disciplinar|A equipe disciplinar pode administrar todas as punições: criar, revisar, editar e excluir advertências. Também acompanha alunos recorrentes, aplica suspensão quando necessário e controla relatórios de comportamento.|
|Monitoramento e Relatórios para coordenadores e Direção|A equipe disciplinar pode administrar todas as punições: criar, revisar, editar e excluir advertências. Também acompanha alunos recorrentes, aplica suspensão quando necessário e controla relatórios de comportamento.|
# 6. Restrições

## 6.1 Restrições de Design

## 6.2 Restrições de Segurança

## 6.3 Restrições de Metodologia (Processos e Ferramentas) 

# 7. Fluxo do Processo

# 8. Diagrama de Caso de Uso

![Diagrama_Mike](https://github.com/user-attachments/assets/8b94b3ba-e9d7-419d-b8df-5cf605fe52c0)
