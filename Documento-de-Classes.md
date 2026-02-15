# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

<img width="1061" height="592" alt="diagrama_classes" src="https://github.com/user-attachments/assets/8ffb1f59-4de5-478f-aee6-a03d9f5d660c" />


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
|Pessoa|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||||||
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||||||