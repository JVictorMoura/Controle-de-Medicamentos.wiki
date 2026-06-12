	•	Ferramenta: Postman
	•	Ambiente: Local (localhost)
	•	Base URL: http://localhost:8080
	•	Data de execução: 12/06/2026

Casos de Teste e Evidências

CT01 — Cadastro com dados válidos

Resultado esperado: 201 — Registrado com sucesso
Resultado obtido: 201 — Registrado com sucesso
Status: Aprovado

Evidência (Response Body - Postman)

{
  "status": "sucesso",
  "mensagem": "Registrado com sucesso",
  "dados": {
    "idMedicamento": "m1a2b3c4",
    "nome": "Losartana",
    "dataCriacao": "2026-06-12T10:15:30Z"
  }
}

CT02–Estoque Inválido 
Resultado esperado: 400 — Quantidade de estoque inválida
Resultado obtido: 400 — Quantidade de estoque inválida
Status: Aprovado

Evidência (Response Body - Postman)
{
  "status": "erro",
  "mensagem": "Quantidade de estoque inválida",
  "codigoErro": "ESTOQUE_INVALIDO",
  "timestamp": "2026-06-12T10:16:10Z"
}

CT03 — Horário inválido

Resultado esperado: 400 — Horário inválido
Resultado obtido: 400 — Horário inválido
Status: Aprovado

Evidência (Response Body - Postman)
{
  "status": "erro",
  "mensagem": "Horário inválido",
  "codigoErro": "HORARIO_INVALIDO",
  "timestamp": "2026-06-12T10:16:40Z"
}

Resumo dos resultados 
|Total de testes|Aprovados|Reprovados|
|---------------|---------|----------|
|3              |3        |0         |

