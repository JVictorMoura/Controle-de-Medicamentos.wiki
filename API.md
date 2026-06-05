# Documentação da API — Cadastro de Medicamento

## Endpoint

POST /medicamentos

## Descrição

Responsável pelo cadastro de novos medicamentos no sistema de controle de medicamentos.

---

## Requisição

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

### Body

```json
{
  "nome": "string",
  "dose": "string",
  "horario": "HH:MM",
  "quantidade": "integer"
}
```

---

## Respostas

### 201 — Medicamento cadastrado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Medicamento cadastrado com sucesso",
  "dados": {
    "id": 1,
    "nome": "Paracetamol",
    "dose": "500mg",
    "horario": "08:00",
    "quantidade": 30
  }
}
```

### 400 — Nome inválido

```json
{
  "status": "erro",
  "mensagem": "Nome é obrigatório",
  "codigoErro": "NOME_INVALIDO"
}
```

### 400 — Nome excede o limite

```json
{
  "status": "erro",
  "mensagem": "Nome excede o limite de 100 caracteres",
  "codigoErro": "NOME_MUITO_LONGO"
}
```

### 400 — Dose inválida

```json
{
  "status": "erro",
  "mensagem": "Dose é obrigatória",
  "codigoErro": "DOSE_INVALIDA"
}
```

### 400 — Quantidade inválida

```json
{
  "status": "erro",
  "mensagem": "Quantidade deve ser um inteiro positivo",
  "codigoErro": "QUANTIDADE_INVALIDA"
}
```

### 400 — Horário inválido

```json
{
  "status": "erro",
  "mensagem": "Horário é obrigatório",
  "codigoErro": "HORARIO_INVALIDO"
}
```
