### DESCRIÇÃO
Efetuar o cadastro de turmas no sistema.

### ATORES
1. Secretária.

### PRÉ-CONDIÇÕES
1. Cadastro de curso.
2. Cadastro de disciplina.

### FLUXO PRINCIPAL
1. A secretária acessa o cadastro de turmas;
2. Sistema exibe as turmas já cadastradas (exibir todos os campos do cadastro);
3. Usuário seleciona opção "INCLUIR";
4. Sistema exibe a tela de cadastro de turmas, com os seguintes campos: NOME,CPF, RG;
5. Usuário preenche todos os campos e clica em "SALVAR";
6. Sistema valida as informações de acordo com as regras: RN1, RN2;
7. Sistema exibe mensagem de sucesso "Turma salva com sucesso";

### FLUXOS ALTERNATIVOS
**Nome do Responsável duplicado**
1. Sistema valida regra de negócio RN1;
2. Sistema exibe mensagem "Já existe turma com o mesmo nome";

### ESTRUTURA DE DADOS
**RESPONSÁVEL**
1. CÓDIGO DO RESPONSÁVEL;
2. NOME;
3. CPF;
4. RG;
5. DATA DE NASCIMENTO;
6. CÓDIGO DO ALUNO;

### REGRAS DE NEGÓCIO
**(RN1)** Validar o nome da turma
- O sistema não deve permitir o cadastro de turma com um nome já existente.

**(RN2)** Validar a duplicidade de curso/ano/disciplina
- O sistema deve permitir cadastro de uma única turma por ano para disciplina e curso.

