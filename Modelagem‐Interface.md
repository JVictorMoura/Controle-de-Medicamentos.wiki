# Modelagem de Teste de Interface — Tabela de Decisão (TD)

## Tela testada

Formulário de cadastro de medicamento

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|---|---|---|---|---|---|
| R1 — Nome preenchido | S | N | S | S | S |
| R2 — Dose preenchida | S | S | N | S | S |
| R3 — Horário selecionado | S | S | S | N | S |
| R4 — Quantidade válida (> 0) | S | S | S | S | N |
| **Resultado esperado** | **Cadastro realizado** | **Nome obrigatório** | **Dose obrigatória** | **Horário obrigatório** | **Quantidade inválida** |

---

## Casos de Teste Derivados

### CT01 — Cadastro com dados válidos

| Campo | Valor |
|---|---|
| Nome | Paracetamol |
| Dose | 500mg |
| Horário | 08:00 |
| Quantidade | 30 |

Resultado esperado: Medicamento cadastrado com sucesso.

---

### CT02 — Nome não preenchido

| Campo | Valor |
|---|---|
| Nome | _(vazio)_ |
| Dose | 500mg |
| Horário | 08:00 |
| Quantidade | 30 |

Resultado esperado: Mensagem de erro — Nome é obrigatório.

---

### CT03 — Dose não preenchida

| Campo | Valor |
|---|---|
| Nome | Paracetamol |
| Dose | _(vazio)_ |
| Horário | 08:00 |
| Quantidade | 30 |

Resultado esperado: Mensagem de erro — Dose é obrigatória.

---

### CT04 — Horário não selecionado

| Campo | Valor |
|---|---|
| Nome | Paracetamol |
| Dose | 500mg |
| Horário | _(sem seleção)_ |
| Quantidade | 30 |

Resultado esperado: Mensagem de erro — Horário é obrigatório.

---

### CT05 — Quantidade inválida

| Campo | Valor |
|---|---|
| Nome | Paracetamol |
| Dose | 500mg |
| Horário | 08:00 |
| Quantidade | 0 |

Resultado esperado: Mensagem de erro — Quantidade deve ser maior que zero.
