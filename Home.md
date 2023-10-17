###  DICIONÁRIO DE DADOS 

 Bem vindo(a) ao nosso Dicionário de Dados. Abaixo temos os dados das tabelas do nosso Banco de Dados que está localizado na Nuvem da Oracle.



###  1) TABELA CLIENTE
- Armazena dados do cliente.

| COLUNA | TIPO | CHAVE PRIMÁRIA | CHAVE ESTRANGEIRA | DESCRIÇÃO|
| --- | --- | --- | --- | --- |
| ID_CLI | number(4)| Sim | Não | Chave primária da tabela |
| EMAIL_CLI| varchar(100)| Não | Não | Armazena o email do cliente |
| NOME_CLI | varchar(100) | Não | Não | Armazena o nome do cliente |
| CNPJ_CLI | number(14) | Não | Não | Armazena o cnpj do cliente |
| SENHA_CLI | varchar(255) | Não | Não | Armazena a senha do cliente |
| TELEFONE_CLI | varchar(14) | Não | Não | Armazena o telefone do cliente |
| END_CLI | varchar(200) | Não | Não | Armazena o endereço do cliente |

<br>



### 2) TABELA DEPARTAMENTO
- Armazena dados do Departamento.

| COLUNA | TIPO | CHAVE PRIMÁRIA | CHAVE ESTRANGEIRA | DESCRIÇÃO|
| --- | --- | --- | --- | --- |
| ID_FUNC | number(2)| Sim | Não | Chave primária da tabela |
| NOME_CLI | varchar(100) | Não | Não | Armazena o nome do cliente |
<br>


### 3) TABELA FUNCIONARIO
- Armazena dados do Funcionário.

| COLUNA | TIPO | CHAVE PRIMÁRIA | CHAVE ESTRANGEIRA | DESCRIÇÃO|
| --- | --- | --- | --- | --- |
| ID_FUNC | number(2)| Sim | Não | Chave primária da tabela |
| CPF_FUNC | number(11) | Não | Não | Armazena o CPF do funcionário |
| NOME_FUNC | varchar(100) | Não | Não | Armazena o nome do funcionário |
| SENHA_FUNC |  varchar(200) | Não | Não | Armazena a senha do funcionário |
| EMAIL_FUNC |  varchar(100) | Não | Não | Armazena o e-mail do funcionário |
| ID_DEPARTAMENTO | number(2) | Não | Sim | Armazena o  departamento do funcionário |
| SUPERVISOR | number(2) | Não | Sim | Auto-relacionamento para indicar o supervisor |
<br>


### 4) TABELA SOLICITAÇAO
- Armazena dados de Solicitação.

| COLUNA | TIPO | CHAVE PRIMÁRIA | CHAVE ESTRANGEIRA | DESCRIÇÃO|
| --- | --- | --- | --- | --- |
| ID_CLI | number(4) | Sim | Sim | Chave primária composta e estrangeira da tabela Cliente |
| ID_REQ | number(4) | Sim | Sim | Chave primária composta e estrangeira da tabela Requisição |
<br>


### 5) TABELA CHECKLIST
- Armazena dados de Checklist.

| COLUNA | TIPO | CHAVE PRIMÁRIA | CHAVE ESTRANGEIRA | DESCRIÇÃO|
| --- | --- | --- | --- | --- |
| ID_CHECK| number(2)| Sim | Não | Chave primária da tabela |
| NOME_CHECK | number(2) | Não | Não | Armazena o nome do Checklist |
<br>


### 6) TABELA ITEM CHECKLIST
- Armazena dados de Item Checklist.

| COLUNA | TIPO | CHAVE PRIMÁRIA | CHAVE ESTRANGEIRA | DESCRIÇÃO|
| --- | --- | --- | --- | --- |
| ID_DEPART | number(2)| Sim | Sim | Chave primária composta estrangeira da tabela Departamento |
| ID_CHECK | number(2) | Sim | Sim | Chave primária composta e estrangeira da tabela Checklist |
| STATUS_CHECK | varchar(20) | Sim | Sim | Armazena o status da tabela |
<br>


### 7) TABELA PERGUNTA
- Armazena dados de Pergunta.

| COLUNA | TIPO | CHAVE PRIMÁRIA | CHAVE ESTRANGEIRA | DESCRIÇÃO|
| --- | --- | --- | --- | --- |
| ID_PERGUNTA | number(2)| Sim | Não | Chave primária e estrangeira da tabela |
| PERGUNTA | varchar(200) | Não | Não | Armazena as perguntas |
| COMENTARIO_PERGUNTA | varchar(200) | Não | Não | Armazena o comentário da Pergunta |
| STATUS_PERGUNTA | varchar(50) | Não | Não | Armazena o status da pergunta|
<br>


### 8) TABELA CHECKLIST PERGUNTA
- Armazena dados das Perguntas do Checklist.

| COLUNA | TIPO | CHAVE PRIMÁRIA | CHAVE ESTRANGEIRA | DESCRIÇÃO|
| --- | --- | --- | --- | --- |
| ID_CHECK | number(2) | Sim | Sim | Chave primária composta e estrangeira da tabela Checklist |
| ID_PERGUNTA | number(2) | Sim  | Sim | Chave primária composta e estrangeira da tabela Pergunta |
| COMENTARIO_PERGUNTA | varchar(200) | Não | Não | Armazena o comentário da Pergunta |
| STATUS_PERGUNTA | varchar(50) | Não | Não | Armazena o status da pergunta|
<br>



### 9) TABELA ADMINISTRADOR
- Armazena dados do Administrador.

| COLUNA | TIPO | CHAVE PRIMÁRIA | CHAVE ESTRANGEIRA | DESCRIÇÃO|
| --- | --- | --- | --- | --- |
| ID_ADM | number(2)| Sim | Não | Chave primária da tabela |
| NOME_USUARIO | varchar(10) | Não | Não | Armazena o nome do Usuário Adm |
| NOME_ADM | varchar(50) | Não | Não | Armazena o nome do Adm |
| SENHA_ADM | varchar(200) | Não | Não | Armazena o senha do Adm |
<br>

### 10) TABELA REQUISICAO
- Armazena dados da Requisição.

| COLUNA | TIPO | CHAVE PRIMÁRIA | CHAVE ESTRANGEIRA | DESCRIÇÃO|
| --- | --- | --- | --- | --- |
| ID_REQ | number(4)| Sim | Não | Chave primária da tabela |
| NOME_REQ | varchar(50) | Não | Não | Armazena o nome da Requisição |
| INSPECAO_REQ | varchar(20) | Não | Não | Armazena o nome da Inspeção |
| DESCRICAO_REQ | varchar(200) | Não | Não | Armazena a descrição da Requisição |
| STATUS_REQ | varchar(20) | Não | Não | Armazena o status da Requisição |
| DATA_ABERTURA_REQ | date | Não | Não | Armazena o data da Requisição |
<br>



### 11) TABELA ORDEM SERVIÇO
- Armazena dados da Ordem de Serviço.

| COLUNA | TIPO | CHAVE PRIMÁRIA | CHAVE ESTRANGEIRA | DESCRIÇÃO|
| --- | --- | --- | --- | --- |
| ID_ORDEM | number(2)| Sim | Não | Chave primária da tabela |
| NOME_ORDEM | varchar(50) | Não | Não | Armazena o nome da Ordem de Serviço |
| TIPO_INSPECAO | varchar(50) | Não | Não | Armazena o nome da Inspeção |
| STATUS_ORDEM | varchar(10) | Não | Não | Armazena o nome da Inspeção |
| ID_SUPERVISOR | number(2) | Não | Sim | Armazena o ID do supervisor |
| ID_CLI | number(4) | Não | Sim | Armazena o ID do cliente |
| ID_CHECK | number(2) | Não | Sim | Armazena o ID do Checklist |
<br>
