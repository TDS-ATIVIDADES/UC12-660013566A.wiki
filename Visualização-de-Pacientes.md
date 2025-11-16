## 📌 Requisitos Funcionais (RF)

| Código | Descrição |
|--------|-----------|
| **RF01** | O sistema deve permitir a visualização dos dados dos pacientes cadastrados. |
| **RF02** | A tela deve ser preenchida automaticamente com os pacientes cadastrados ao ser aberta. |
| **RF03** | O sistema deve permitir filtrar os pacientes por **ID**, **CPF** ou **Nome**. |
| **RF04** | O sistema deve permitir limpar o filtro aplicado e exibir novamente todos os pacientes cadastrados. |

## 🧩 Regras de Negócio (RN)

| Código | Regra |
|--------|--------|
| **RN01** | A tela deve ser preenchida automaticamente com todos os pacientes cadastrados ao ser aberta. |
| **RN02** | Os campos de filtro devem validar os seguintes formatos:  
— **ID**: apenas números  
— **CPF**: apenas números  
— **Nome**: apenas caracteres alfabéticos |
| **RN03** | A filtragem deve ser feita exclusivamente sobre os dados já cadastrados no sistema. |

## 🎬 Casos de Uso – Visualização de Pacientes

### UC1 – Visualização de Pacientes

**Requisito relacionado:** `RF01`  
**Ator principal:** Atendente  
**Pré-condição:** Atendente autenticado.

**Fluxo Principal**
1. O atendente seleciona a opção de visualização de pacientes.  
2. O sistema exibe a lista completa de pacientes cadastrados com seus respectivos dados.

**Pós-condição**

_Nenhuma._


### UC2 – Preenchimento Automático ao Abrir a Tela

**Requisito relacionado:** `RF02`  
**Ator principal:** Sistema  
**Pré-condições:** Nenhuma.

**Fluxo Principal**
1. O sistema abre a janela de visualização.  
2. O sistema busca os dados de todos os pacientes cadastrados.  
3. O sistema preenche automaticamente a tabela com esses dados.

**Pós-condição**

_Nenhuma._


### UC3 – Filtragem de Pacientes

**Requisito relacionado:** `RF03`  
**Ator principal:** Atendente  
**Pré-condição:** Acesso ao sistema.

**Fluxo Principal**
1. O atendente seleciona um ou mais filtros (ID, CPF ou Nome).  
2. O sistema exibe os campos de filtro.  
3. O atendente insere os valores desejados.  
4. O sistema aplica a filtragem na tabela.

**Pós-condição**

_Nenhuma._


### UC4 – Limpeza do Filtro

**Requisito relacionado:** `RF04`  
**Ator principal:** Atendente  
**Pré-condição:** Algum filtro aplicado.

**Fluxo Principal**
1. O atendente seleciona a opção “Limpar filtro”.  
2. O sistema remove a filtragem atual.  
3. O sistema exibe novamente todos os pacientes cadastrados.

**Pós-condição**

_Nenhuma._