### DESCRIÇÃO
Efetuar o cadastro de responsável no sistema.

### ATORES
1. Secretária.

### PRÉ-CONDIÇÕES
1. Cadastro de curso.
2. Cadastro de disciplina.

### FLUXO PRINCIPAL
1. A Secretária acessa o cadastro de turmas;
2. O Sistema exibe as turmas já cadastradas (exibir todos os campos do cadastro);
3. A Secretária seleciona opção "INCLUIR";
4. O Sistema exibe a tela de cadastro de turmas, com os seguintes campos: NOME,CPF, RG;
5. A Secretária preenche todos os campos e clica em "SALVAR";
6. O Sistema valida as informações de acordo com as regras: RN1, RN2;
7. O Sistema exibe mensagem de sucesso "Turma salva com sucesso";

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
**(RN1)** Validar o nome do responsável
- O sistema não deve permitir o cadastro do responsável com um nome já existente.
**(RN2)** Validar a duplicidade de CPF/RG/NOME
O sistema não deve permitir o cadastro do responsável com CPF/RG/NOME já existente.

