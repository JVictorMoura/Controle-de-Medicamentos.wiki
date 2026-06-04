# Tabela de Decisão (TD) — RF3: Registrar Dose Aplicada

## Contexto

O sistema permite que o cuidador registre a aplicação de um medicamento marcando-o como MEDICAÇÃO DADA. Um medicamento pode ser administrado múltiplas vezes no mesmo dia em horários diferentes (ex: de 6 em 6 horas). O sistema bloqueia apenas o registro duplicado no **mesmo horário** do mesmo dia, não impedindo registros em horários distintos.

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|---|---|---|---|---|---|
| R1 — Medicamento cadastrado | S | N | S | S | S |
| R2 — Estoque disponível (> 0) | S | — | N | S | S |
| R3 — Dose já registrada neste horário hoje | N | — | — | S | N (horário diferente) |
| **Resultado esperado** | **Dose registrada** | **Medicamento não encontrado** | **Estoque insuficiente** | **Dose já registrada** | **Dose registrada** |

> `—` indica que a condição não é avaliada pois uma condição anterior já determina o resultado.

---

## Casos de Teste Derivados

### CT01 — Registro realizado com sucesso

| Campo | Valor |
|---|---|
| Medicamento | Paracetamol (cadastrado) |
| Estoque | 10 unidades |
| Dose registrada neste horário hoje | Não |

Resultado esperado: Dose registrada com sucesso. Estoque reduzido para 9.

---

### CT02 — Medicamento não cadastrado

| Campo | Valor |
|---|---|
| Medicamento | Dipirona (não cadastrado) |
| Estoque | — |
| Dose registrada neste horário hoje | — |

Resultado esperado: Erro — medicamento não encontrado.

---

### CT03 — Estoque zerado

| Campo | Valor |
|---|---|
| Medicamento | Paracetamol (cadastrado) |
| Estoque | 0 unidades |
| Dose registrada neste horário hoje | Não |

Resultado esperado: Erro — estoque insuficiente.

---

### CT04 — Dose já registrada no mesmo horário hoje

| Campo | Valor |
|---|---|
| Medicamento | Paracetamol (cadastrado) |
| Estoque | 10 unidades |
| Dose registrada neste horário hoje | Sim (08:00) |

Resultado esperado: Erro — dose já registrada para este horário hoje.

---

### CT05 — Segunda dose no mesmo dia em horário diferente

| Campo | Valor |
|---|---|
| Medicamento | Paracetamol (cadastrado) |
| Estoque | 9 unidades |
| Dose registrada neste horário hoje | Não (primeira dose às 08:00, novo registro às 14:00) |

Resultado esperado: Dose registrada com sucesso. Estoque reduzido para 8.

---
