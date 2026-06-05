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


# Implementação no Postman — Cadastro de Medicamento

## Endpoint

POST http://localhost:8080/medicamentos

---

## Configuração padrão da requisição

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

### Autenticação

Não aplicável.

---

## Caso de Teste 01 — Cadastro com sucesso

### Body (Request)

```json
{
  "nome": "Paracetamol",
  "dose": "500mg",
  "horario": "08:00",
  "quantidade": 30
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Medicamento cadastrado com sucesso");
});
```

---

## Caso de Teste 02 — Nome vazio

### Body (Request)

```json
{
  "nome": "",
  "dose": "500mg",
  "horario": "08:00",
  "quantidade": 30
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de nome", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nome é obrigatório");
});
```

---

## Caso de Teste 03 — Nome acima do limite

### Body (Request)

```json
{
  "nome": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA",
  "dose": "500mg",
  "horario": "08:00",
  "quantidade": 30
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de nome longo", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nome excede o limite de 100 caracteres");
});
```

---

## Caso de Teste 04 — Dose vazia

### Body (Request)

```json
{
  "nome": "Paracetamol",
  "dose": "",
  "horario": "08:00",
  "quantidade": 30
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de dose", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Dose é obrigatória");
});
```

---

## Caso de Teste 05 — Quantidade inválida

### Body (Request)

```json
{
  "nome": "Paracetamol",
  "dose": "500mg",
  "horario": "08:00",
  "quantidade": 0
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de quantidade", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Quantidade deve ser um inteiro positivo");
});
```

---

## Caso de Teste 06 — Horário não informado

### Body (Request)

```json
{
  "nome": "Paracetamol",
  "dose": "500mg",
  "horario": "",
  "quantidade": 30
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de horário", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Horário é obrigatório");
});
```
