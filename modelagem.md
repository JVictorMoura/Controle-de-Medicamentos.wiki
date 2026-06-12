# Teste de API — Cadastro de Medicamento (POST /medicamentos)

## 1. Modelagem de Teste de API — Particionamento de Equivalência

### Endpoint


### Campos considerados

- **nome** (string): nome do medicamento
- **dose** (number): quantidade da dose (mg)
- **quantidadeEstoque** (number): quantidade de comprimidos/unidades em estoque
- **horario** (string, formato HH:MM): horário em que o medicamento deve ser tomado

### Partições de Equivalência — Campo `quantidadeEstoque`

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Estoque negativo | quantidadeEstoque < 0 | Quantidade de estoque inválida |
| P2 | Estoque zerado | quantidadeEstoque = 0 | Cadastrado com sucesso (estoque zerado, aviso de reposição) |
| P3 | Estoque válido | quantidadeEstoque > 0 | Cadastrado com sucesso |

### Partições de Equivalência — Campo `horario`

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P4 | Horário inválido | Formato incorreto ou inexistente (ex: "25:99") | Horário inválido |
| P5 | Horário válido | Formato HH:MM correto (ex: "08:00") | Cadastrado com sucesso |

### Casos de Teste

#### CT01 — Partição P1: Estoque negativo

```json
{
  "nome": "Losartana",
  "dose": 50,
  "quantidadeEstoque": -5,
  "horario": "08:00"
}
Quantidade de estoque inválida

{
  "nome": "Losartana",
  "dose": 50,
  "quantidadeEstoque": 30,
  "horario": "25:99"
}
Horário inválido

{
  "nome": "Losartana",
  "dose": 50,
  "quantidadeEstoque": 30,
  "horario": "08:00"
}
Registrado com sucesso

