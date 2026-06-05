# Partição de Equivalência — RF1: Cadastro de Medicamentos

## Contexto

O sistema permite que cuidadores cadastrem medicamentos informando nome, dose, horários de administração e quantidade disponível.

---

## Partições de Equivalência — Campo: Nome

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Nome inválido — vazio | Campo nome não preenchido | Erro: campo obrigatório |
| P2 | Nome inválido — muito longo | Nome com mais de 100 caracteres | Erro: nome excede o limite |
| P3 | Nome válido | Nome com entre 1 e 100 caracteres | Cadastro realizado com sucesso |

### Casos de teste

| Índice | Caso de Teste | Valor | Resultado Esperado |
|---|---|---|---|
| CT01 | Nome vazio | `""` | Erro: campo obrigatório |
| CT02 | Nome acima do limite | `"A" × 101` | Erro: nome excede o limite |
| CT03 | Nome válido | `"Paracetamol"` | Cadastro realizado com sucesso |

---

## Partições de Equivalência — Campo: Dose

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Dose inválida | Campo dose não preenchido | Erro: campo obrigatório |
| P2 | Dose válida | Texto preenchido em formato livre | Cadastro realizado com sucesso |

### Casos de teste

| Índice | Caso de Teste | Valor | Resultado Esperado |
|---|---|---|---|
| CT04 | Dose vazia | `""` | Erro: campo obrigatório |
| CT05 | Dose válida | `"500mg"` | Cadastro realizado com sucesso |

---

## Partições de Equivalência — Campo: Quantidade

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Quantidade inválida — zero | Valor igual a zero | Erro: quantidade inválida |
| P2 | Quantidade inválida — negativa | Valor menor que zero | Erro: quantidade inválida |
| P3 | Quantidade inválida — não numérica | Texto não numérico informado | Erro: quantidade inválida |
| P4 | Quantidade válida | Inteiro positivo | Cadastro realizado com sucesso |

### Casos de teste

| Índice | Caso de Teste | Valor | Resultado Esperado |
|---|---|---|---|
| CT06 | Quantidade zero | `0` | Erro: quantidade inválida |
| CT07 | Quantidade negativa | `-5` | Erro: quantidade inválida |
| CT08 | Quantidade não numérica | `"abc"` | Erro: quantidade inválida |
| CT09 | Quantidade válida | `30` | Cadastro realizado com sucesso |

---

## Partições de Equivalência — Campo: Horário

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Horário inválido | Nenhum horário selecionado | Erro: campo obrigatório |
| P2 | Horário válido | Horário selecionado no seletor (HH:MM) | Cadastro realizado com sucesso |

### Casos de teste

| Índice | Caso de Teste | Valor | Resultado Esperado |
|---|---|---|---|
| CT10 | Sem seleção | *(sem seleção)* | Erro: campo obrigatório |
| CT11 | Horário válido | `08:00` | Cadastro realizado com sucesso |
