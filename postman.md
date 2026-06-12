POST http://localhost:8080/medicamentos

{
  "nome": "Losartana",
  "dose": 50,
  "quantidadeEstoque": 30,
  "horario": "08:00"
}

pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Registrado com sucesso");
});

{
  "nome": "Losartana",
  "dose": 50,
  "quantidadeEstoque": -5,
  "horario": "08:00"
}

pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de estoque", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Quantidade de estoque inválida");
});

{
  "nome": "Losartana",
  "dose": 50,
  "quantidadeEstoque": 30,
  "horario": "25:99"
}

pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de horário", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Horário inválido");
});

