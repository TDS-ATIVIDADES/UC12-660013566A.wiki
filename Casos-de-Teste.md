## 📌 Tela de Cadastro de Pacientes

### **CT01 – Cadastro válido com todos os campos obrigatórios preenchidos**

**Objetivo:**
Garantir que o sistema aceita o cadastro de um novo paciente quando todos os campos obrigatórios são preenchidos corretamente.

**Pré-condições:**

* Convênio válido previamente cadastrado no sistema.

**Passos:**

1. Abrir a tela de cadastro de paciente.
2. Preencher todos os campos obrigatórios com dados válidos.
3. Selecionar um convênio existente.
4. Clicar em **Salvar**.

**Resultado esperado:**

* Sistema valida os dados.
* Cadastro é salvo com sucesso.
* Mensagem de confirmação é exibida.

**Requisitos cobertos:**
`RF01`, `RF02`, `RF03`, `RN01–RN05`, `RN07`


### **CT02 – Tentativa de cadastro com campos obrigatórios em branco**

**Objetivo:**
Verificar se o sistema impede o cadastro de um paciente quando há um ou mais campos obrigatórios não preenchidos.

**Cenários testados:**

* Nome vazio
* CPF vazio
* Data de nascimento vazia
* Endereço vazio
* Telefone vazio
* Convênio não selecionado

**Passos:**

1. Abrir a tela de cadastro.
2. Preencher apenas alguns campos obrigatórios, deixando ao menos um vazio.
3. Clicar em **Salvar**.

**Resultado esperado:**

* Sistema bloqueia o cadastro.
* Mensagem exibida: **“Preencha todos os campos obrigatórios”**.

**Requisitos cobertos:**
`RF02`, `RN01–RN05`, `RN07`

### **CT03 – Validação de CPF inválido**

**Objetivo:**
Garantir que o sistema rejeita CPFs inválidos no momento do cadastro.

**Cenários testados:**
A) CPF com menos de 11 dígitos
B) CPF com mais de 11 dígitos
C) CPF com letras ou caracteres especiais
D) CPF com formatação incorreta

**Passos:**

1. Abrir a tela de cadastro.
2. Preencher todos os campos corretamente, exceto o CPF.
3. Inserir um CPF inválido.
4. Clicar em **Salvar**.

**Resultado esperado:**

* Sistema exibe: **“CPF inválido”**.
* Cadastro não é salvo.

**Requisitos cobertos:**
`RF02`, `RN02`

### **CT04 – Validação de CPF duplicado**

**Objetivo:**
Verificar se o sistema impede o cadastro de um novo paciente com CPF já existente.

**Pré-condições:**

* Já existe no banco um paciente com o CPF X.

**Passos:**

1. Abrir a tela de cadastro.
2. Preencher todos os campos corretamente.
3. Inserir um CPF já cadastrado.
4. Clicar em **Salvar**.

**Resultado esperado:**

* Sistema exibe: **“CPF já cadastrado no sistema”**.
* Cadastro é bloqueado.

**Requisitos cobertos:**
`RF02`, `RN02`

### **CT05 – Validação de limites máximos de caracteres**

**Objetivo:**
Garantir que o sistema rejeita entradas que ultrapassem os limites definidos.

**Cenários testados:**

* Nome > 55 caracteres (`RN01`)
* Endereço > 200 caracteres (`RN04`)
* Telefone > 15 caracteres (`RN05`)

**Passos:**

1. Abrir a tela de cadastro.
2. Inserir valores com comprimento acima do permitido.
3. Clicar em **Salvar**.

**Resultado esperado:**

* Sistema impede o cadastro.
* Mensagens exibidas:

  * “Nome deve conter no máximo 55 caracteres.”
  * “Endereço deve conter no máximo 200 caracteres.”
  * “Telefone inválido.”

**Requisitos cobertos:**
`RN01`, `RN04`, `RN05`, `RF02`

### **CT06 – Validação do formato de telefone**

**Objetivo:**
Garantir que o sistema valida corretamente o formato do telefone.

**Cenários inválidos:**

* Sem DDD
* Com letras
* Fora do formato `(xx)xxxx-xxxx`
* Muito curto ou muito longo

**Passos:**

1. Abrir a tela de cadastro.
2. Preencher os demais campos corretamente.
3. Digitar um telefone inválido.
4. Clicar em **Salvar**.

**Resultado esperado:**

* Sistema exibe: **“Telefone inválido”**.
* Cadastro não é concluído.

**Requisitos cobertos:**
`RN05`, `RF02`

### **CT07 – Seleção de convênio existente**

**Objetivo:**
Validar que o sistema permite selecionar um convênio válido e associá-lo ao paciente.

**Pré-condições:**

* Convênio válido existente no sistema.

**Passos:**

1. Abrir a tela de cadastro.
2. Preencher dados obrigatórios.
3. Selecionar convênio existente.
4. Clicar em **Salvar**.

**Resultado esperado:**

* Convênio é associado.
* Cadastro salvo com sucesso.
* Mensagem de sucesso exibida.

**Requisitos cobertos:**
`RF03`, `RN07`

## 📌 Tela de Busca / Visualização de Pacientes

### **CT01 – Carregamento automático da lista de pacientes**

**Objetivo:**
Validar que a lista é carregada automaticamente ao abrir a tela.

**Pré-condições:**

* Deve haver pacientes cadastrados.

**Passos:**

1. Abrir a tela **Visualização de Pacientes**.

**Resultado esperado:**

* A tabela é preenchida automaticamente com todos os pacientes.

**Requisitos relacionados:**
`RF01`, `RF02`, `RN01`

### **CT02 – Visualização completa dos pacientes**

**Objetivo:**
Confirmar que os dados são exibidos corretamente.

**Passos:**

1. Abrir a tela de visualização.
2. Conferir os dados da listagem.

**Resultado esperado:**

* Todos os pacientes aparecem com informações completas.

**Requisitos relacionados:**
`RF01`

### **CT03 – Filtragem por Código/ID válido**

**Objetivo:**
Validar filtragem ao selecionar **Código do Paciente** no combo e digitar um ID válido.

**Passos:**

1. Selecionar **Código do Paciente**.
2. Digitar um ID existente.

**Resultado esperado:**

* Apenas o paciente correspondente aparece.
* Filtragem ocorre automaticamente enquanto digita.

**Requisitos relacionados:**
`RF03`, `RN02`

### **CT04 – Filtragem por CPF válido**

**Objetivo:**
Validar filtragem correta pelo CPF.

**Passos:**

1. Selecionar **CPF**.
2. Digitar um CPF válido e existente.

**Resultado esperado:**

* Apenas o paciente do CPF informado aparece.

**Requisitos relacionados:**
`RF03`, `RN02`

### **CT05 – Filtragem por Nome válido**

**Objetivo:**
Validar busca dinâmica por nome.

**Passos:**

1. Selecionar **Nome do Paciente**.
2. Digitar nome completo ou parcial.

**Resultado esperado:**

* Lista exibe pacientes cujo nome corresponde ao texto digitado.

**Requisitos relacionados:**
`RF03`, `RN02`

### **CT06 – Limpeza do filtro**

**Objetivo:**
Verificar se apagar o texto remove automaticamente o filtro.

**Passos:**

1. Selecionar um tipo de filtro.
2. Digitar um valor válido.
3. Apagar o conteúdo do campo.

**Resultado esperado:**

* A lista completa é exibida novamente.
* Não é necessário clicar em botão.

**Requisitos cobertos:**
`RF04`

### **CT07 – Filtragem sem resultados**

**Objetivo:**
Verificar comportamento ao digitar valores inexistentes.

**Passos:**

1. Selecionar um filtro.
2. Digitar um valor que não corresponde a nenhum paciente.

**Resultado esperado:**

* Tabela vazia ou mensagem **“Nenhum paciente encontrado”**.

**Requisitos cobertos:**
`RF03`, `RN03`

### **CT08 – Atualização da tabela após novo cadastro**

**Objetivo:**
Validar atualização da listagem ao reabrir a tela.

**Passos:**

1. Cadastrar novo paciente na outra tela.
2. Reabrir a tela de visualização.

**Resultado esperado:**

* Novo paciente aparece na listagem completa.
* Filtro aparece limpo e sem seleção.

**Requisitos cobertos:**
`RF01`, `RF02`
