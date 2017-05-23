### DESCRIÇÃO
Efetuar o cadastro de alunos no sistema.

### ATORES
1. Secretária.
2. Aluno.

### PRÉ-CONDIÇÕES
1. Cadastro de turma.
2. Cadastro de disciplina.

### FLUXO PRINCIPAL
1. A secretária acessa o cadastro de turmas;
2. O Sistema exibe as turmas já cadastradas (exibir todos os campos do cadastro);
3. A secretária seleciona opção "INCLUIR";
4. O sistema exibe a tela de cadastro de turmas, com os seguintes campos: NOME, TURNO, CURSO, ANO, DISCIPLINA;
5. O aluno preenche todos os campos e clica em "SALVAR";
6. O sistema valida as informações de acordo com as regras: RN1, RN2;
7. O sistema exibe mensagem de sucesso "Turma salva com sucesso";

### FLUXOS ALTERNATIVOS
**Nome da turma duplicado**
1. O sistema valida regra de negócio RN1;
2. O sistema exibe mensagem "Já existe turma com o mesmo nome";

### ESTRUTURA DE DADOS
**TURMA**
1. CÓDIGO DO ALUNO;
2. NOME;
3. SOBRENOME;
4. RG;
5. CPF;
6. DATA DE NASCIMENTO;
7. TURNO;
8. [CURSO](Cadastro_de_curso);
9. DISCIPLINA;
10. ANO LETIVO;

### REGRAS DE NEGÓCIO
**(RN1)** Validar o nome da turma.
- O sistema não deve permitir o cadastro de turma com um nome já existente.

**(RN2)** Validar a duplicidade de curso/ano/disciplina.
- O sistema deve permitir cadastro de uma única turma por ano para disciplina e curso.

