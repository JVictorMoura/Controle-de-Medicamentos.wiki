# Análise e Controle de Risco de Produto

## Tabela FMEA

> **S** = Severidade (1–10) | **O** = Ocorrência (1–10) | **D** = Detecção (1–10) | **RPN** = S × O × D

| # | Função | Modo de Falha | Efeito da Falha | S | Causa | O | Ação de Controle / Teste | D | RPN |
|---|---|---|---|---|---|---|---|---|---|
| F1 | Cadastro de medicamentos | Nome do medicamento não preenchido | Medicamento cadastrado sem identificação | 9 | Ausência de validação do campo obrigatório | 4 | Validar campo nome antes de salvar | 2 | 72 |
| F2 | Cadastro de medicamentos | Quantidade cadastrada como zero ou negativa | Controle de estoque incorreto desde o início | 8 | Ausência de validação de valor mínimo | 4 | Validar que quantidade é inteiro positivo | 2 | 64 |
| F3 | Cadastro de medicamentos | Horário de administração não informado | Medicamento não aparece na lista do dia | 9 | Campo horário não obrigatório | 3 | Tornar horário campo obrigatório no cadastro | 2 | 54 |
| F4 | Visualizar medicamentos do dia | Medicamentos do dia não exibidos | Cuidador não sabe quais doses administrar | 9 | Erro no filtro por data | 3 | Teste de exibição com medicamentos cadastrados para o dia atual | 3 | 81 |
| F5 | Visualizar medicamentos do dia | Medicamentos exibidos fora de ordem de horário | Cuidador pode administrar doses na ordem errada | 6 | Ausência de ordenação por horário | 4 | Verificar ordenação cronológica da lista | 3 | 72 |
| F6 | Registrar administração de medicamento | Dose registrada sem que o medicamento tenha sido administrado | Histórico incorreto | 8 | Ausência de confirmação antes do registro | 4 | Exigir confirmação do cuidador antes de registrar | 3 | 96 |
| F7 | Registrar administração de medicamento | Dose duplicada registrada no mesmo horário | Histórico e estoque inconsistentes | 7 | Ausência de verificação de registro existente | 3 | Bloquear registro duplicado no mesmo horário do dia | 2 | 42 |
| F8 | Registrar administração de medicamento | Registro permitido com estoque zerado | Estoque negativo no sistema | 8 | Ausência de verificação de estoque antes do registro | 3 | Bloquear registro quando estoque for zero | 2 | 48 |
| F9 | Consultar histórico de administrações | Registro de dose não salvo após confirmação | Perda de rastreabilidade | 8 | Falha na persistência dos dados | 2 | Teste de persistência: verificar registro após confirmação | 4 | 64 |
| F10 | Consultar histórico de administrações | Histórico exibe registros de outro medicamento | Cuidador consulta informação incorreta | 7 | Erro no filtro por medicamento | 2 | Verificar isolamento dos registros por medicamento | 3 | 42 |
| F11 | Atualização de quantidade | Estoque não reduzido após registro de dose | Medicamento acaba sem aviso prévio | 8 | Erro na lógica de atualização automática | 4 | Verificar redução do estoque após cada registro de dose | 3 | 96 |
| F12 | Atualização de quantidade | Estoque reduzido mais de uma vez por dose | Estoque zerado antes do previsto | 7 | Duplo disparo do evento de atualização | 3 | Verificar que o estoque é reduzido exatamente 1 unidade por dose | 2 | 42 |

---

## Matriz FMEA

Representação gráfica dos riscos por **Severidade × Ocorrência**. Quanto mais alto e à direita, maior o risco.

|  | **O1 — Muito Improvável** | **O2 — Improvável** | **O3 — Pouco Provável** | **O4 — Provável** | **O5 — Altamente Provável** |
|---|---|---|---|---|---|
| **S5 — Catastrófico** | 🟨 | 🟨 | 🟧 | 🟥 | 🟥 |
| **S4 — Crítico** | 🟨 | 🟨 F9 | 🟧 F1, F4 | 🟥 F6, F11 | 🟥 |
| **S3 — Moderado** | 🟩 | 🟩 F10,  F12, F7 | 🟨 F3, F8 | 🟧 F2, F5 | 🟧 |
| **S2 — Marginal** | 🟩 | 🟩 | 🟨 | 🟨 | 🟧 |
| **S1 — Irrelevante** | ⬜ | 🟩 | 🟩 | 🟩 | 🟨 |

### Legenda de risco por RPN

| Faixa de RPN | Nível de Risco |
|---|---|
| RPN ≥ 90 | 🔴 Alto |
| 50 ≤ RPN < 90 | 🟡 Médio |
| RPN < 50 | 🟢 Baixo |

### Classificação dos modos de falha

| Modo | RPN | Nível |
|---|---|---|
| F6 — Dose registrada sem administração | 96 | 🔴 Alto |
| F11 — Estoque não reduzido após dose | 96 | 🔴 Alto |
| F4 — Medicamentos do dia não exibidos | 81 | 🟡 Médio |
| F1 — Nome não preenchido | 72 | 🟡 Médio |
| F5 — Lista fora de ordem | 72 | 🟡 Médio |
| F2 — Quantidade zero ou negativa | 64 | 🟡 Médio |
| F9 — Registro não salvo | 64 | 🟡 Médio |
| F3 — Horário não informado | 54 | 🟡 Médio |
| F8 — Registro com estoque zerado | 48 | 🟢 Baixo |
| F7 — Dose duplicada | 42 | 🟢 Baixo |
| F10 — Histórico de outro medicamento | 42 | 🟢 Baixo |
| F12 — Estoque reduzido mais de uma vez | 42 | 🟢 Baixo |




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


