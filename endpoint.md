
Content-Type: application/json

{
  "nome": "string",
  "dose": "number",
  "quantidadeEstoque": "number",
  "horario": "HH:MM"
}

{
  "status": "sucesso",
  "mensagem": "Registrado com sucesso",
  "dados": {
    "idMedicamento": "m1a2b3c4",
    "nome": "Losartana",
    "dataCriacao": "2026-06-12T10:15:30Z"
  }
}

{
  "status": "erro",
  "mensagem": "Quantidade de estoque inválida",
  "codigoErro": "ESTOQUE_INVALIDO",
  "timestamp": "2026-06-12T10:15:30Z"
}

{
  "status": "erro",
  "mensagem": "Horário inválido",
  "codigoErro": "HORARIO_INVALIDO",
  "timestamp": "2026-06-12T10:15:30Z"
}
