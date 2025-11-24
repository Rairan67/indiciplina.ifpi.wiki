# 1. Escopo do Projeto
Desenvolver um sistema digital para registrar, gerenciar e comunicar medidas disciplinares aplicadas aos alunos, garantindo que os responsáveis sejam notificados de forma rápida, segura e comprovável, reduzindo atrasos e falhas no processo atual.

# 2. Problema

## 2.1 instrução do Problema

| **O problema é** | Falta de um sistema eficiente para registrar e comunicar medidas disciplinares, resultando em atrasos e falhas na entrega de avisos aos responsáveis. |
| --- | --- |
| **Oque afeta** | Afeta a comunicação entre escola e responsáveis, afeta o acompanhamento disciplinar do aluno, afeta o trabalho da coordenação, que perde tempo rastreando informações e afeta a segurança e credibilidade do processo.|
| **O impacto do Problema é** |Pais não recebem avisos importantes como suspensões e advertências que podem ser comunicadas com atraso, os alunos podem ocultar comunicados dos pais, oque aumenta o trabalho (ligações, reimpressões)isso pode gerar conflitos, falta de transparência e demora na tomada de decisões disciplinares. |
| **Uma solução seria** | Criar um sistema digital que registre ocorrências, envie notificações automáticas e imediatas aos responsáveis, gere avisos de suspensão automaticamente e permita acompanhar confirmações de leitura, eliminando o processo físico lento e falho |


## 2.2 Problemas a serem resolvidos
| **Problema** | **Descrição** |
| --- | --- |
| Falha na comunicação com os responsáveis | Pais não recebem avisos de advertência ou suspensão porque dependem do aluno entregar documentos físicos. |
| Processo lento e burocrático | Todo o fluxo é manual: imprimir aviso, entregar ao aluno, esperar retorno assinado, ligar para pais caso não recebam. |
| Falta de confirmação de recebimento | A escola não tem como saber se os pais viram ou não o comunicado, até o momento de entrarem em contato com os responsáveis. |
| Escalonamento de Punições | Não se tem um escalonamento de punições, por exemplo, no caso de duas advertência implicam em uma suspensão. |
| Falta de registro digital seguro | Documentos físicos podem ser perdidos com mais facilidade diferente de documentos que estão guardados de forma digital. |

# 3. Descrição da Parte Interessada e do usuário

## 3.1 Resumo das Partes Interessadas

Nome                 | Descrição                                         | Função
---------------------|---------------------------------------------------|-------------------------------------------------------------
Pedagogia            | Setor responsável pelo acompanhamento pedagógico | Agilizar registros, enviar notificações automáticas, gerar documentos oficiais e facilitar o acompanhamento de alunos reincidentes.
Professores          | Docentes que registram ocorrências               | Registrar ocorrências de forma simples e rápida, garantindo que a pedagogia receba e trate as informações sem atrasos.
Pais / Responsáveis  | Responsáveis legais dos alunos                   | Receber comunicação clara, imediata e transparente sobre qualquer medida disciplinar aplicada ao aluno.

## 3.2 Resumo dos Usuários

Nome                 | Descrição
---------------------|------------------------------------------------------------------------------------------------------------------------------------
Coordenador          | Registrar advertências e suspensões de forma rápida, enviar notificações automaticamente, verificar se os pais leram e acessar o histórico disciplinar completo.
Aluno                | Ter transparência sobre suas advertências, além de clareza nas orientações e comunicações recebidas.
Responsáveis / Pais  | Receber avisos imediatamente, ter acesso às informações disciplinares do aluno e acessar os documentos.
Professor            | Utilizar um meio simples para relatar incidentes e acompanhar de forma clara as medidas tomadas pela coordenação.

# 4. Visão Geral do Produto
O produto é um alternativa digital desenvolvido para automatizar o processo disciplinar escolar, substituindo os avisos físicos e tornando a comunicação com os responsáveis de forma imediata e confiável. Ele centraliza o registro de advertências e suspensões, realiza o escalonamento automático das medidas e envia notificações instantâneas. Com isso, oferece mais agilidade, transparência e controle para a escola, responsáveis e alunos.

## 4.1 Perspectiva do produto
O sistema será uma plataforma digital ou uma extensão do Suap que centraliza e automatiza todo o processo de comunicação e registro disciplinar. Ele substituirá o fluxo manual baseado no processo físico, oferecendo uma solução moderna que garante agilidade e transparência entre escola, Pedagogia, coordenação, alunos e responsáveis.

## 4.2 Resumo dos recursos
O sistema contará com recursos para registrar digitalmente advertências e suspensões, realizar o escalonamento automático das medidas disciplinares, enviar notificações imediatas aos responsáveis e emitir avisos de suspensão com antecedência. Também permitirá manter um histórico disciplinar centralizado e gerar documentos e relatórios de forma automática.

# 5. Recursos do produto (Funcionalidades)
• Escalonamento automático: Calcula e aplica automaticamente a medida correspondente.

• Envio de notificações aos responsáveis: Envia mensagens imediatas sempre que uma medida disciplinar é aplicada ou um aviso é enviado.

• Histórico disciplinar centralizado: Exibe todo o histórico do aluno para coordenação, responsáveis e direção.

# 6. Casos de Uso

## 6.1 Diagrama de Casos de Uso
<img width="1061" height="592" alt="casos de uso" src="https://github.com/user-attachments/assets/f8c1f1db-f5dd-4416-a466-4f0ebf665e03" />


## 6.2 Fluxo de Casos de Uso

## 1. Caso de Uso: Relatar Incidente (Professor)

O professor acessa o sistema.

Seleciona a opção Relatar Incidente.

Informa os dados do incidente (aluno, descrição, data).

O sistema registra o relato.

## 2. Caso de Uso: Registrar Indisciplina (Coordenador)

O coordenador acessa o sistema.

Seleciona Registrar Indisciplina.

Informa os dados do acontecimento.

O sistema salva a ocorrência.

## 3. Caso de Uso: Registrar Advertência (Coordenador/Direção)

O usuário autorizado (Coordenador ou Direção) seleciona Registrar Advertência.

O sistema solicita dados do aluno e motivo.

O usuário confirma a advertência.

inclusão: Registrar no Histórico é acionado.

inclusão: Enviar Notificação é acionado.

O sistema confirma a conclusão.

Extensão: Suspensão Automática

### 3.1 Se o aluno atingiu o número limite de advertências:

extensão: Suspensão Automática é acionado.

## 4. Caso de Uso: Registrar Suspensão (Direção)

A direção seleciona Registrar Suspensão.

Informa os detalhes do aluno e motivo.

O sistema registra a suspensão.

inclusão: Registrar no Histórico é acionado.

inclusão: Enviar Notificação é acionado.

## 5. Caso de Uso: Suspensão Automática


O sistema detecta que o número de advertências alcançou o limite.

O sistema gera uma suspensão automática.

inclusão: Registrar no Histórico é acionado.

inclusão: Enviar Notificação é acionado.

## 6. Caso de Uso: Registrar no Histórico (Incluído)

O caso principal chama Registrar no Histórico.

O sistema armazena o evento disciplinar.


## 7. Caso de Uso: Enviar Notificação (Incluído)

O caso principal solicita o envio da notificação.

O sistema prepara o conteúdo da mensagem.

O sistema envia a notificação para o ator externo API WhatsApp.

O ator externo confirma o recebimento.

## 8. Caso de Uso: Visualizar Histórico (Direção)

A direção acessa o sistema.

Seleciona Visualizar Histórico.

O sistema exibe o histórico disciplinar do aluno.

## 9. Caso de Uso: Visualizar Indisciplinas (Aluno)

O aluno acessa o sistema.

Seleciona Visualizar Indisciplinas.

O sistema apresenta suas advertências e suspensões.


# 7 Restrições

## 7.1 Restrições de Design
O sistema deve ser simples, claro e fácil de usar, com telas organizadas e padrão visual consistente. A interface precisa funcionar bem em diferentes dispositivos e manter boa legibilidade, garantindo que qualquer usuário consiga navegar sem dificuldades. Além disso, o design deve evitar complexidade desnecessária e seguir um estilo uniforme em todas as partes do sistema.

## 7.2 Restrições de Segurança
As restrições de segurança exigem que o sistema proteja todas as informações dos alunos, responsáveis e funcionários, garantindo que somente usuários autorizados possam acessar dados sensíveis. Todos os dados precisam ser transmitidos e armazenados de forma protegida. Além disso, o sistema não deve permitir que usuários modifiquem ou visualizem informações que não correspondam ao seu nível de acesso.

## 7.3  Restrições de Metodologia (Processos e Ferramentas)

O desenvolvimento deve seguir um processo organizado e padronizado, utilizando ferramentas e práticas que garantam clareza e controle do projeto. A equipe deve adotar uma metodologia simples como etapas básicas de análise, desenvolvimento, testes e entrega garantindo que todas as funcionalidades sejam validadas antes de entrar em uso.
