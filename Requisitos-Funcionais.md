RF1: Cadastro de medicamentos
Classificação: Funcional

Descrição:
O sistema deve permitir que o usuário cadastre medicamentos informando nome, dose, horários de aplicação e quantidade disponível.

Referência:
RdN1, HU1

Critério de aceitação:<br>
**Cadastro de medicamento**<br>
**Dado que** o cuidador está na tela de cadastro<br>
**Quando** ele informar nome, dose, horário e quantidade do medicamento<br>
**Então** o sistema deve registrar o medicamento no sistema<br>

RF2: Exibição de medicamentos do dia<br>
Classificação: Funcional

Descrição:<br>
O sistema deve exibir ao usuário a lista de medicamentos programados para o dia, organizados por horário de aplicação.

Referência:<br>
RdN2, HU2

Critério de aceitação<br>
**Visualizar medicamentos do dia**<br>
**Dado que** existem medicamentos cadastrados no sistema<br>
**Quando** o cuidador acessar a tela principal<br>
**Então** o sistema deve mostrar os medicamentos programados para o dia

RF3: Registro de dose aplicada<br>
Classificação: Funcional

Descrição:<br>
O sistema deve permitir que o usuário registre a aplicação de um medicamento, armazenando a data e o horário do registro.

Referência:<br>
RdN3, HU3

Critério de aceitação<br>
**Registrar medicamento aplicado**<br>
**Dado que** existe um medicamento programado para o dia<br>
**Quando** o cuidador marcar o medicamento como MEDICAÇÃO DADA<br>
**Então** o sistema deve registrar a data e o horário da aplicação

RF4: Consulta de histórico<br>
Classificação: Funcional

Descrição:<br>
O sistema deve permitir que o usuário visualize o histórico de aplicações de medicamentos registradas.

Referência:<br>
RdN3, HU4

Critério de aceitação<br>
**Consultar histórico**<br>
**Dado que** existem registros de medicamentos já aplicados<br>
**Quando** o cuidador acessar a tela de histórico<br>
**Então** o sistema deve exibir a lista de registros armazenados

RF5: Atualização da quantidade de medicamentos<br>
Classificação: Funcional

Descrição:<br>
O sistema deve atualizar automaticamente a quantidade disponível de um medicamento sempre que uma dose for registrada como MEDICAÇÃO DADA.

Referência:<br>
RdN4, HU5

Critério de aceitação<br>
**Atualizar quantidade de medicamento**<br>
**Dado que** um medicamento possui quantidade cadastrada<br>
**Quando** o cuidador registrar uma dose como MEDICAÇÃO DADA<br>
**Então** o sistema deve reduzir a quantidade disponível do medicamento


## RF1: Cadastro de medicamentos
* **Classificação:** Funcional
* **Descrição:** O sistema deve permitir que o usuário cadastre medicamentos informando nome, dose, horários de aplicação e quantidade disponível.
* **Referência:** RdN1, HU1
* **Critério de aceitação:**
  * **Cadastro de medicamento**
    * **Dado que** o cuidador está na tela de cadastro
    * **Quando** ele informar nome, dose, horário e quantidade do medicamento
    * **Então** o sistema deve registrar o medicamento no sistema

## RF2: Exibição de medicamentos do dia
* **Classificação:** Funcional
* **Descrição:** O sistema deve exibir ao usuário a lista de medicamentos programados para o dia, organizados por horário de aplicação.
* **Referência:** RdN2, HU2
* **Critério de aceitação:**
  * **Visualizar medicamentos do dia**
    * **Dado que** existem medicamentos cadastrados no sistema
    * **Quando** o cuidador acessar a tela principal
    * **Então** o sistema deve mostrar os medicamentos programados para o dia

## RF3: Registro de dose aplicada
* **Classificação:** Funcional
* **Descrição:** O sistema deve permitir que o usuário registre a aplicação de um medicamento, armazenando a data e o horário do registro.
* **Referência:** RdN3, HU3
* **Critério de aceitação:**
  * **Registrar medicamento aplicado**
    * **Dado que** existe um medicamento programado para o dia
    * **Quando** o cuidador marcar o medicamento como MEDICAÇÃO DADA
    * **Então** o sistema deve registrar a data e o horário da aplicação

## RF4: Consulta de histórico
* **Classificação:** Funcional
* **Descrição:** O sistema deve permitir que o usuário visualize o histórico de aplicações de medicamentos registradas.
* **Referência:** RdN3, HU4
* **Critério de aceitação:**
  * **Consultar histórico**
    * **Dado que** existem registros de medicamentos já aplicados
    * **Quando** o cuidador acessar a tela de histórico
    * **Então** o sistema deve exibir a lista de registros armazenados

## RF5: Atualização da quantidade de medicamentos
* **Classificação:** Funcional
* **Descrição:** O sistema deve atualizar automaticamente a quantidade disponível de um medicamento sempre que uma dose for registrada como MEDICAÇÃO DADA.
* **Referência:** RdN4, HU5
* **Critério de aceitação:**
  * **Atualizar quantidade de medicamento**
    * **Dado que** um medicamento possui quantidade cadastrada
    * **Quando** o cuidador registrar uma dose como MEDICAÇÃO DADA
    * **Então** o sistema deve reduzir a quantidade disponível do medicamento