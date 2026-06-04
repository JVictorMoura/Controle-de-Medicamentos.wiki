# Análise de Valor Limite (BVA) — RF1: Cadastro de Medicamentos

## Contexto

O sistema permite que cuidadores cadastrem medicamentos informando nome, dose, horários de administração e quantidade disponível. Esta modelagem aplica a técnica de Análise de Valor Limite nos campos que possuem restrições numéricas ou de tamanho.

---

## Análise de Valor Limite — Campo: Nome

Limite definido: mínimo de 1 caractere, máximo de 100 caracteres.

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Abaixo do mínimo | Nome com 0 caracteres (vazio) | Erro: campo obrigatório |
| P2 | No mínimo | Nome com exatamente 1 caractere | Cadastro realizado com sucesso |
| P3 | Acima do mínimo | Nome com 2 caracteres | Cadastro realizado com sucesso |
| P4 | Abaixo do máximo | Nome com 99 caracteres | Cadastro realizado com sucesso |
| P5 | No máximo | Nome com exatamente 100 caracteres | Cadastro realizado com sucesso |
| P6 | Acima do máximo | Nome com 101 caracteres | Erro: nome excede o limite |

### Casos de teste

| Índice | Caso de Teste | Valor | Resultado Esperado |
|---|---|---|---|
| CT01 | Nome com 0 caracteres | `""` | Erro: campo obrigatório |
| CT02 | Nome com 1 caractere | `"A"` | Cadastro realizado com sucesso |
| CT03 | Nome com 2 caracteres | `"Ab"` | Cadastro realizado com sucesso |
| CT04 | Nome com 99 caracteres | `"A" × 99` | Cadastro realizado com sucesso |
| CT05 | Nome com 100 caracteres | `"A" × 100` | Cadastro realizado com sucesso |
| CT06 | Nome com 101 caracteres | `"A" × 101` | Erro: nome excede o limite |

---

## Análise de Valor Limite — Campo: Quantidade

Limite definido: mínimo de 1 unidade (inteiro positivo).

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Abaixo do mínimo | Quantidade igual a 0 | Erro: quantidade inválida |
| P2 | No mínimo | Quantidade igual a 1 | Cadastro realizado com sucesso |
| P3 | Acima do mínimo | Quantidade igual a 2 | Cadastro realizado com sucesso |

### Casos de teste

| Índice | Caso de Teste | Valor | Resultado Esperado |
|---|---|---|---|
| CT07 | Quantidade 0 | `0` | Erro: quantidade inválida |
| CT08 | Quantidade 1 | `1` | Cadastro realizado com sucesso |
| CT09 | Quantidade 2 | `2` | Cadastro realizado com sucesso |
