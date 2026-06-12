
Content-Type: application/json

Body

{
  "nome": "string",
  "dose": "number",
  "quantidadeEstoque": "number",
  "horario": "HH:MM"
}

201 — Registrado com sucesso

{
  "status": "sucesso",
  "mensagem": "Registrado com sucesso",
  "dados": {
    "idMedicamento": "m1a2b3c4",
    "nome": "Losartana",
    "dataCriacao": "2026-06-12T10:15:30Z"
  }
}

400 — Quantidade de estoque inválida

{
  "status": "erro",
  "mensagem": "Quantidade de estoque inválida",
  "codigoErro": "ESTOQUE_INVALIDO",
  "timestamp": "2026-06-12T10:15:30Z"
}

400 — Horário inválido

{
  "status": "erro",
  "mensagem": "Horário inválido",
  "codigoErro": "HORARIO_INVALIDO",
  "timestamp": "2026-06-12T10:15:30Z"
}
