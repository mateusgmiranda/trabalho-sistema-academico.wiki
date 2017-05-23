### DESCRIÇÃO
Efetuar o cadastro de disciplina.

### ATORES
1. Administrador.

### PRÉ-CONDIÇÕES
1. Cadastro de Turma.

### FLUXO PRINCIPAL
1. O Administrador acessa o cadastro de disciplina;
2. O sistema exibe as disciplinas já cadastradas (exibir todos os campos do cadastro);
3. O administrador seleciona a opção "INCLUIR";
4. O sistema exibe a tela de cadastro de disciplina, com os seguintes campos: NOME DA DISCIPLINA, CURSO, ANO;
5. O administrador preenche todos os campos e clica em "SALVAR";
6. O sistema valida as informações de acordo com as regras: RN1, RN2;
7. O sistema exibe mensagem de sucesso "Disciplina incluída com sucesso";

### FLUXOS ALTERNATIVOS
**Nome da disciplina duplicada**
1. Sistema valida regra de negócio RN1;
2. Sistema exibe mensagem "Já existe alguma disciplina com o mesmo nome";

### ESTRUTURA DE DADOS
**DISCIPLINA**
1. CÓDIGO DA DISCIPLINA;
2. NOME;
3. PERÍODO;
4. TIPO;
5. CURSO;
6. ANO;

### REGRAS DE NEGÓCIO
**(RN1)** Validar o nome da disciplina
- O sistema não deve permitir o cadastro de turma com um nome já existente.


