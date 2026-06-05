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
<img width="955" height="700" alt="image" src="https://github.com/user-attachments/assets/86301a1f-0b88-4dfe-85ab-0c0da1f8fdf5" />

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
<img width="951" height="705" alt="image" src="https://github.com/user-attachments/assets/eeb3cf0d-5183-43e4-86c7-521af3a98412" />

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
<img width="947" height="705" alt="image" src="https://github.com/user-attachments/assets/7087a627-1e75-4d72-877c-90dd525ef60c" />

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
<img width="954" height="708" alt="image" src="https://github.com/user-attachments/assets/6a18cd82-d625-47c3-bdcb-1a2c88696135" />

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
<img width="955" height="709" alt="image" src="https://github.com/user-attachments/assets/ac974b67-67db-49f1-bda6-a6bdcc686a1f" />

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
<img width="949" height="705" alt="image" src="https://github.com/user-attachments/assets/588f5b7b-7e6e-4980-95c5-3c48a9c916be" />

# Relatório de Execução de Testes — API de Cadastro de Medicamento

## Endpoint testado

POST /medicamentos

## Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 01/06/2026 |

---

## Casos de Teste e Evidências

### CT01 — Cadastro com dados válidos

Resultado esperado: 201 — Medicamento cadastrado com sucesso
Resultado obtido: 201 — Medicamento cadastrado com sucesso
Status: Aprovado

**Evidência (Response Body — Postman)**
```json
{
  "dados": {
    "dose": "500mg",
    "horario": "08:00",
    "nome": "Paracetamol",
    "id": 1,
    "quantidade": 30
  },
  "mensagem": "Medicamento cadastrado com sucesso",
  "status": "sucesso"
}
```

---

### CT02 — Nome vazio

Resultado esperado: 400 — Nome é obrigatório
Resultado obtido: 400 — Nome é obrigatório
Status: Aprovado

**Evidência (Response Body — Postman)**
```json
{
  "status": "erro",
  "mensagem": "Nome é obrigatório",
  "codigoErro": "NOME_INVALIDO"
}
```

---

### CT03 — Nome acima do limite

Resultado esperado: 400 — Nome excede o limite de 100 caracteres
Resultado obtido: 400 — Nome excede o limite de 100 caracteres
Status: Aprovado

**Evidência (Response Body — Postman)**
```json
{
  "status": "erro",
  "mensagem": "Nome excede o limite de 100 caracteres",
  "codigoErro": "NOME_MUITO_LONGO"
}
```

---

### CT04 — Dose vazia

Resultado esperado: 400 — Dose é obrigatória
Resultado obtido: 400 — Dose é obrigatória
Status: Aprovado

**Evidência (Response Body — Postman)**
```json
{
  "status": "erro",
  "mensagem": "Dose é obrigatória",
  "codigoErro": "DOSE_INVALIDA"
}
```

---

### CT05 — Quantidade inválida

Resultado esperado: 400 — Quantidade deve ser um inteiro positivo
Resultado obtido: 400 — Quantidade deve ser um inteiro positivo
Status: Aprovado

**Evidência (Response Body — Postman)**
```json
{
  "status": "erro",
  "mensagem": "Quantidade deve ser um inteiro positivo",
  "codigoErro": "QUANTIDADE_INVALIDA"
}
```

---

### CT06 — Horário não informado

Resultado esperado: 400 — Horário é obrigatório
Resultado obtido: 400 — Horário é obrigatório
Status: Aprovado

**Evidência (Response Body — Postman)**
```json
{
  "status": "erro",
  "mensagem": "Horário é obrigatório",
  "codigoErro": "HORARIO_INVALIDO"
}
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 6 | 6 | 0 |

---

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre resultado obtido e resultado esperado.
