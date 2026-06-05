
# Controle de Risco

Esta página descreve as ações de controle baseadas em teste para os modos de falha identificados na [Análise e Controle de Risco de Produto](Análise-e-Controle-de-Risco-de-Produto).

---

## TF1 — Validação de campos obrigatórios no cadastro

**Modo de falha controlado:** F1 — Nome do medicamento não preenchido / F3 — Horário não informado

**Descrição do teste:**
Verificar que o sistema rejeita o cadastro de um medicamento quando campos obrigatórios (nome e horário) não são preenchidos, exibindo mensagem de erro adequada.

---

## TF2 — Validação de quantidade mínima no cadastro

**Modo de falha controlado:** F2 — Quantidade cadastrada como zero ou negativa

**Descrição do teste:**
Verificar que o sistema rejeita valores de quantidade iguais a zero, negativos ou não numéricos, aceitando apenas inteiros positivos.

---

## TF3 — Exibição e ordenação dos medicamentos do dia

**Modo de falha controlado:** F4 — Medicamentos do dia não exibidos / F5 — Lista fora de ordem

**Descrição do teste:**
Verificar que, ao acessar a tela principal, o sistema exibe todos os medicamentos programados para o dia atual ordenados cronologicamente por horário de administração.

---

## TF4 — Bloqueio de registro duplicado no mesmo horário

**Modo de falha controlado:** F7 — Dose duplicada registrada no mesmo horário

**Descrição do teste:**
Verificar que o sistema impede o registro de uma segunda dose para o mesmo medicamento no mesmo horário do mesmo dia, exibindo mensagem de erro ao tentar duplicar.

---

## TF5 — Bloqueio de registro com estoque zerado

**Modo de falha controlado:** F8 — Registro permitido com estoque zerado

**Descrição do teste:**
Verificar que o sistema bloqueia o registro de dose quando a quantidade disponível do medicamento é zero, exibindo alerta de estoque insuficiente.

---

## TF6 — Persistência do registro de dose

**Modo de falha controlado:** F9 — Registro de dose não salvo após confirmação

**Descrição do teste:**
Verificar que, após o cuidador confirmar a administração, o registro é salvo corretamente e aparece no histórico com data e horário corretos.

---

## TF7 — Atualização correta do estoque após dose

**Modo de falha controlado:** F11 — Estoque não reduzido após registro / F12 — Estoque reduzido mais de uma vez

**Descrição do teste:**
Verificar que o estoque do medicamento é reduzido em exatamente 1 unidade após cada registro de dose, sem reduções duplicadas.


