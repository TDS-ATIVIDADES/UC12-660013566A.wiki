## 🧩 Requisitos Funcionais (RF)

| Código | Descrição |
|--------|-----------|
| **RF01** | O sistema deve permitir o cadastro de um novo paciente com os seguintes campos obrigatórios: nome completo, CPF, data de nascimento, endereço e telefone. |
| **RF02** | O sistema deve verificar se todos os campos obrigatórios foram preenchidos corretamente antes de permitir o cadastro. |
| **RF03** | O sistema deve permitir a seleção de um convênio previamente cadastrado para associar ao paciente. |

---

## 🧩 Regras de Negócio (RN)

| Código | Regra |
|--------|--------|
| **RN01** | **Nome**: obrigatório; máximo de 55 caracteres. |
| **RN02** | **CPF**: obrigatório; 11 caracteres numéricos; deve ser único no sistema. |
| **RN03** | **Data de nascimento**: obrigatória; formato válido **DD/MM/AAAA**. |
| **RN04** | **Endereço**: obrigatório; máximo de 200 caracteres. |
| **RN05** | **Telefone**: obrigatório; máximo de 15 caracteres; formato esperado **(xx)xxxx-xxxx**. |
| **RN06** | **E-mail**: opcional, mas deve ser válido quando informado. |
| **RN07** | **Convênio**: obrigatório; deve estar previamente cadastrado no sistema. |

---

# 🎬 Casos de Uso – Cadastro do Paciente

---

## UC1 – Cadastro de Novo Paciente

**Requisito relacionado:** `RF01`  
**Ator principal:** Atendente  
**Pré-condição:** Atendente tem acesso ao sistema.

### Fluxo Principal
1. O atendente seleciona a opção **Cadastrar novo paciente**.  
2. O sistema exibe a tela de cadastro com os campos obrigatórios.  
3. O atendente preenche os campos obrigatórios com os dados do paciente.  
4. O atendente solicita salvar o cadastro.  
5. O sistema exibe mensagem de **confirmação** do cadastro realizado com sucesso.

### Pós-condição
- O novo paciente é salvo corretamente no sistema.

---

## UC2 – Verificação dos Campos Obrigatórios

**Requisito relacionado:** `RF02`  
**Ator principal:** Sistema  
**Pré-condição:** Atendente tem acesso ao sistema.

### Fluxo Principal
1. O atendente acessa a tela de cadastro.
2. O sistema exibe os campos obrigatórios.
3. O atendente preenche parcial ou totalmente os campos.
4. O atendente solicita salvar.
5. O sistema valida os campos:
   - Se algum obrigatório estiver incorreto ou vazio → exibe erro e impede salvar.  
   - Se todos estiverem válidos → realiza o cadastro.

### Pós-condição
- O cadastro só é salvo se todos os campos obrigatórios forem validados com sucesso.

---

## UC3 – Seleção de Convênio para Associar ao Paciente

**Requisito relacionado:** `RF03`  
**Ator principal:** Atendente  
**Pré-condições:**  
- Atendente autenticado.  
- Existência de pelo menos um convênio cadastrado.

### Fluxo Principal
1. O atendente abre a tela de cadastro de paciente.  
2. O sistema exibe a lista de convênios disponíveis.  
3. O atendente seleciona o convênio desejado.  
4. O atendente salva o cadastro.  
5. O sistema exibe mensagem confirmando o sucesso do cadastro.

### Pós-condição
- O convênio selecionado é associado ao cadastro do paciente.

---
