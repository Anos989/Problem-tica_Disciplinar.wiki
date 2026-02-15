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
Este projeto possui algumas restrições que precisam ser consideradas durante seu desenvolvimento e implantação. Essas restrições envolvem aspectos técnicos, de segurança, metodológicos e institucionais, que influenciam diretamente as decisões de projeto, implementação e manutenção do sistema de advertências escolares.

As restrições não impedem a execução do projeto, mas delimitam como ele deve ser desenvolvido para garantir viabilidade, confiabilidade, conformidade legal e aceitação por parte da instituição de ensino.
## 6.1 Restrições de Design
O design do sistema deve respeitar algumas limitações e diretrizes específicas:

Interface simples e intuitiva: O sistema deve ser fácil de usar para todos os perfis (alunos, pais, professores, coordenação e direção), incluindo usuários com pouca familiaridade com tecnologia.

Responsividade: O design deve se adaptar a diferentes dispositivos (computadores, tablets e smartphones), já que pais e alunos podem acessar o sistema por dispositivos móveis.

Padronização visual: O layout deve seguir a identidade visual da instituição de ensino, respeitando cores, logotipos e padrões institucionais.

Acessibilidade: O sistema deve atender princípios básicos de acessibilidade, como textos legíveis, contraste adequado e navegação clara, possibilitando o uso por pessoas com necessidades especiais.

Limitação de personalização: Usuários comuns (alunos e pais) não poderão alterar o layout ou estrutura do sistema, garantindo uniformidade e evitando erros de uso.
## 6.2 Restrições de Segurança
Por se tratar de um sistema que lida com dados sensíveis (informações pessoais, histórico disciplinar e dados de menores de idade), a segurança é uma restrição crítica:

Controle de acesso por perfil: Cada usuário terá permissões específicas (ex.: aluno não pode editar advertências, pais não podem registrar ocorrências).

Autenticação segura: Acesso ao sistema por meio de login e senha, com possibilidade de autenticação em dois fatores.

Proteção de dados pessoais: O sistema deve estar em conformidade com a LGPD (Lei Geral de Proteção de Dados), garantindo privacidade e confidencialidade.

Registro de atividades (logs): Todas as ações realizadas no sistema (criação, edição ou exclusão de advertências) devem ser registradas para auditoria.

Criptografia de dados sensíveis: Informações armazenadas e transmitidas devem ser protegidas contra acessos não autorizados.

Impossibilidade de exclusão não autorizada: Advertências não podem ser apagadas sem permissão do controle disciplinar ou da direção.
## 6.3 Restrições de Metodologia (Processos e Ferramentas) 
O desenvolvimento do sistema também está sujeito a restrições relacionadas aos métodos e ferramentas utilizados:

Uso de tecnologias compatíveis: As ferramentas escolhidas devem ser compatíveis com a infraestrutura tecnológica da instituição.

Metodologia de desenvolvimento organizada: O projeto deve seguir uma metodologia estruturada (ex.: incremental ou ágil), permitindo testes contínuos e validação com usuários reais.

Limitação de recursos humanos: O desenvolvimento pode ser feito por uma equipe reduzida, exigindo priorização das funcionalidades essenciais.

Testes obrigatórios: Antes da implantação, o sistema deve passar por testes funcionais, de segurança e de usabilidade.

Documentação clara: Todo o sistema deve ser documentado para facilitar manutenção futura e treinamento de novos usuários.

Dependência de aprovação institucional: Alterações significativas no sistema podem depender de autorização da direção ou da reitoria.
# 7. Fluxo do Processo
O fluxo do processo descreve como o sistema funciona desde o momento em que ocorre uma infração até a comunicação com todas as partes envolvidas:

1. Ocorrência da infração
O aluno comete uma infração durante a aula ou atividade acadêmica.

2. Registro da advertência
O professor acessa o sistema e registra a advertência, informando:

Nome do aluno

Disciplina

Motivo da advertência

Nível de gravidade

3. Validação do registro
A advertência fica disponível para o controle disciplinar, que pode validar, revisar ou complementar as informações, se necessário.

4. Notificações automáticas
Após o registro:

O aluno recebe a notificação imediatamente

Os pais ou responsáveis são notificados

O coordenador do curso recebe um alerta

A direção pode visualizar o registro no painel geral

5. Atualização do histórico disciplinar
O sistema atualiza automaticamente o histórico do aluno, contabilizando o número de advertências.

6. Sistema de alerta preventivo
Caso o aluno se aproxime do limite para suspensão ou expulsão, o sistema emite alertas automáticos para aluno, pais e coordenação.

7. Ações disciplinares
Se necessário, o controle disciplinar ou a direção aplica medidas como suspensão ou expulsão, que também geram notificações automáticas.

8. Consulta e relatórios
Coordenadores e direção podem gerar relatórios para acompanhamento, análise de comportamento e tomada de decisões institucionais.
# 8. Diagrama de Caso de Uso

<img width="888" height="502" alt="image" src="https://github.com/user-attachments/assets/bc4a1c1e-29ec-4ba0-8f1e-ac139ac5601b" />


# Documentação de Classes
[Document 3.pdf](https://github.com/user-attachments/files/24771210/Document.3.pdf)




<img width="1722" height="761" alt="ProvaD_FinalAno drawio" src="https://github.com/user-attachments/assets/4fdb616f-94e7-4ddb-9c92-bc4bc62f2ccf" />
