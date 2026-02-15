# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

<img width="1061" height="592" alt="diagrama de classes" src="https://github.com/user-attachments/assets/93b1c8df-d2c5-4d73-b6f2-9108addd1654" />



# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Usuario|Superclasse que representa qualquer pessoa que utiliza o sistema (autoridades escolares).|id, nome, email, telefone|
|Cargo|Define o papel do usuário no sistema (Professor, Coordenador, Direção, etc.).|id, nomeCargo, permissoes|
|Aluno|Representa o estudante que cometeu a infração disciplinar.|id, nome, matricula, email|
|Responsavel|Representa o responsável legal vinculado ao aluno.|id, nome, email, relacao|
|Infracao|Representa a ocorrência disciplinar registrada contra um aluno.|id, descricao, dataInfracao, horaInfracao, status|
|TipoInfracao|Classifica a infração conforme sua natureza.|id, nomeTipo|
|Penalidade|Representa a penalidade aplicada a uma infração.|id, descricao, tipo, prazo|
|Notificacao|Representa a comunicação enviada referente à infração.|id, mensagem, dataHora, status|
|Assinatura|Registra a assinatura digital realizada pelas autoridades escolares.|id, dataHora, status|
|Evidencia|Representa arquivos ou registros anexados à infração.|id, descricao, tipo, dataRegistro, arquivo|

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Usuario|nome|String|Nome completo do usuário.|Obrigatório|
||id|String|Identificador do usuário.|Chave primária|
||telefone|String [0..*]|Telefone(s) do usuário.|Opcional, múltiplos Telefones|
||email|String|Email do usuário.|Obrigatório|
||tipo|String|Tipo de usuário no sistema.|Obrigatório|
|Responsavel|nome_dependente|String|Nome do dependente.|Obrigatório|
||relacao|String|Relação com o aluno.|Obrigatório|
|Aluno|matricula|String|Matrícula única do aluno.|Obrigatório, Único|
|Servidor|siape|String|Registro funcional do servidor.|Obrigatório, Único|
|Autoridade|codigo|Int|Código identificador da autoridade.|Obrigatório, Único|
|Cargo|nomeCargo|String|Nome do cargo.|Obrigatório|
||permissoes_cargo|String [1..*]|Permissões associadas ao cargo.|Obrigatório, mínimo uma|
|Curso|nome_curso|String|Nome do curso.|Obrigatório|
||coordenador|String|Nome do coordenador do curso.|Obrigatório|
|Infracao|id|Int|Identificador único da infração.|Chave primária|
||descricao|String|Descrição detalhada da ocorrência.|Obrigatório|
||data_infracao|Date|Data da infração.|Obrigatório|
||hora_infracao|Time|Horário da infração.|Obrigatório|
||status|String|Situação atual da infração.|Obrigatório|
|TipoInfracao|id|Int|Identificador do tipo.|Chave primária|
||nome|String|Nome do tipo de infração.|Obrigatório|
||suspensaoAutomatica|Boolean|Indica se gera suspensão automática.|Obrigatório|
||status|String|Status do tipo de infração.|Obrigatório|
|Evidencia|id|Int|Identificador da evidência.|Chave primária|
||descricao|String|Descrição da evidência.|Obrigatório|
||tipo|String|Tipo da evidência.|Obrigatório|
||dataEvidencia|DateTime|Data e hora do registro.|Obrigatório|
||arquivo|String|Caminho ou nome do arquivo.|Obrigatório|
|Penalidade|id|Int|Identificador da penalidade.|Chave primária|
||descricao|String|Descrição da penalidade.|Obrigatório|
||tipo|String|Tipo da penalidade.|Obrigatório|
||prazo|Date|Prazo de cumprimento.|Opcional|
|Notificacao|id|String|Identificador da notificação.|Chave primária|
||mensagem|String|Conteúdo da notificação.|Obrigatório|
||data|Date|Data de envio.|Obrigatório|
||status|String|Situação da notificação.|Obrigatório|
|Assinatura|id|String|Identificador da assinatura.|Chave primária|
||hash|String|Código hash da assinatura digital.|Obrigatório|
||dataHoraAssinatura|DateTime|Data e hora da assinatura.|Obrigatório|
||status|StatusAssinatura|Situação da assinatura.|Obrigatório|