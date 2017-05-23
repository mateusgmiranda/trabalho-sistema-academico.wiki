### DESCRIÇÃO
Efetuar o cadastro de professor no sistema.

### ATORES
1. Administrador.

### PRÉ-CONDIÇÕES
1. Cadastro de curso.

### FLUXO PRINCIPAL
1. O Administrador acessa o cadastro de professores;
2. O Sistema exibe os professores já cadastradas (exibir todos os campos do cadastro);
3. O Administrador seleciona opção "INCLUIR";
4. O Sistema exibe a tela de cadastro de professores, com os seguintes campos: NOME, CPF,RG ,ANO ,DATA DE NASCIMENTO;
5. O Administrador preenche todos os campos e clica em "SALVAR";
6. O Sistema valida as informações de acordo com as regras: RN1, RN2;
7. O Sistema exibe mensagem de sucesso "O cadastro de professores foi salvo com sucesso";

### FLUXOS ALTERNATIVOS
**Nome professor duplicado**
1. O Sistema valida regra de negócio RN1;
2. O Sistema exibe mensagem "Já existe um cadastro com o mesmo Nome";
3. O Sistema exibe mensagem "Já existe um cadastro com o mesmo CPF";

### ESTRUTURA DE DADOS
**PROFESSORES**
1. CÓDIGO DO PROFESSOR;
2. NOME;
3. CPF;
4. RG;
5. DATA DE NASCIMENTO;
6. [CURSO](link_cadastro_de_curso);
7. ENDEREÇO;
8. GRADUAÇÃO;
9. ANO LETIVO;

### REGRAS DE NEGÓCIO
**(RN1)** Validar o nome do professor.
- O sistema não deve permitir o cadastro de professor com um nome já existente.

**(RN2)** Validar a duplicidade de CPF/RG/NOME.
O sistema não deve permitir o cadastro de professor com CPF/RG/NOME já existente.

