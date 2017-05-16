### DESCRIÇÃO
Efetuar o cadastro de turmas no sistema

### ATORES
1. Administrador

### PRÉ-CONDIÇÕES
1. Cadastro de professores

### FLUXO PRINCIPAL
1. O administrador acessa o cadastro de professores
2. Sistema exibe os professores já cadastradas (exibir todos os campos do cadastro)
3. O administrador seleciona opção "INCLUIR"
4. Sistema exibe a tela de cadastro de professores, com os seguintes campos: NOME, CPF,RG ,ANO ,DATA DE NASCIMENTO
5. O administrador preenche todos os campos e clica em "SALVAR"
6. Sistema valida as informações de acordo com as regras: RN1, RN2
7. Sistema exibe mensagem de sucesso "O cadastro de professores foi salvo com sucesso"

### FLUXOS ALTERNATIVOS
**Nome da turma duplicado**
1. Sistema valida regra de negócio RN1
2. Sistema exibe mensagem "Já existe um cadastro com o mesmo Nome"
3. Sistema exibe mensagem "Já existe um cadastro com o mesmo CPF"

### ESTRUTURA DE DADOS
**PROFESSORES**
1. NOME
2. CPF
3. RG
4. DATA DE NASCIMENTO
5. [CURSO](link_cadastro_de_curso)
6. ENDEREÇO
7. GRADUAÇÃO
7. ANO LETIVO

### REGRAS DE NEGÓCIO
**(RN1)** Validar o nome do professor
- O sistema não deve permitir o cadastro de professor com um nome já existente

**(RN2)** Validar a duplicidade de CPF/RG/NOME
O sistema não deve permitir o cadastro de professor com CPF/RG/NOME já existente

