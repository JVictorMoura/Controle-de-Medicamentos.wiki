# Modelagem de Teste de Interface — Tabela de Decisão (TD)

## Tela testada

Formulário de cadastro de medicamento

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|---|---|---|---|---|---|
| R1 — Nome preenchido | S | N | S | S | S |
| R2 — Dose preenchida | S | S | N | S | S |
| R3 — Horário selecionado | S | S | S | N | S |
| R4 — Quantidade válida (> 0) | S | S | S | S | N |
| **Resultado esperado** | **Cadastro realizado** | **Nome obrigatório** | **Dose obrigatória** | **Horário obrigatório** | **Quantidade inválida** |

---

## Casos de Teste Derivados

### CT01 — Cadastro com dados válidos

| Campo | Valor |
|---|---|
| Nome | Paracetamol |
| Dose | 500mg |
| Horário | 08:00 |
| Quantidade | 30 |

Resultado esperado: Medicamento cadastrado com sucesso.

---

### CT02 — Nome não preenchido

| Campo | Valor |
|---|---|
| Nome | _(vazio)_ |
| Dose | 500mg |
| Horário | 08:00 |
| Quantidade | 30 |

Resultado esperado: Mensagem de erro — Nome é obrigatório.

---

### CT03 — Dose não preenchida

| Campo | Valor |
|---|---|
| Nome | Paracetamol |
| Dose | _(vazio)_ |
| Horário | 08:00 |
| Quantidade | 30 |

Resultado esperado: Mensagem de erro — Dose é obrigatória.

---

### CT04 — Horário não selecionado

| Campo | Valor |
|---|---|
| Nome | Paracetamol |
| Dose | 500mg |
| Horário | _(sem seleção)_ |
| Quantidade | 30 |

Resultado esperado: Mensagem de erro — Horário é obrigatório.

---

### CT05 — Quantidade inválida

| Campo | Valor |
|---|---|
| Nome | Paracetamol |
| Dose | 500mg |
| Horário | 08:00 |
| Quantidade | 0 |

Resultado esperado: Mensagem de erro — Quantidade deve ser maior que zero.
# Implementação — Robot Framework com SeleniumLibrary

## Suite de Teste — cadastro.robot

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o cuidador acessa a tela de cadastro de medicamento
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 file:///C:/faculdade/teste/index.html (localmente & máquina específica)
${BROWSER}             chrome

${INPUT_NOME}          id=nome
${INPUT_DOSE}          id=dose
${INPUT_HORARIO}       id=horario
${INPUT_QUANTIDADE}    id=quantidade
${BOTAO_CADASTRAR}     id=btnCadastrar
${MENSAGEM}            id=mensagem

*** Test Cases ***
CT01 - Deve cadastrar medicamento com dados válidos
    Recarregar pagina
    Dado que o cuidador informa o nome           Paracetamol
    E informa a dose                             500mg
    E informa o horario                          0800
    E informa a quantidade                       30
    Quando solicitar o cadastro
    Então o sistema deve apresentar a mensagem   Medicamento cadastrado com sucesso

CT02 - Deve validar nome obrigatório
    Recarregar pagina
    Dado que o cuidador informa o nome
    E informa a dose                             500mg
    E informa o horario                          0800
    E informa a quantidade                       30
    Quando solicitar o cadastro
    Então o sistema deve apresentar a mensagem   Nome é obrigatório

CT03 - Deve validar dose obrigatória
    Recarregar pagina
    Dado que o cuidador informa o nome           Paracetamol
    E informa a dose
    E informa o horario                          0800
    E informa a quantidade                       30
    Quando solicitar o cadastro
    Então o sistema deve apresentar a mensagem   Dose é obrigatória

CT04 - Deve validar horário obrigatório
    Recarregar pagina
    Dado que o cuidador informa o nome           Paracetamol
    E informa a dose                             500mg
    E informa o horario
    E informa a quantidade                       30
    Quando solicitar o cadastro
    Então o sistema deve apresentar a mensagem   Horário é obrigatório

CT05 - Deve validar quantidade inválida
    Recarregar pagina
    Dado que o cuidador informa o nome           Paracetamol
    E informa a dose                             500mg
    E informa o horario                          0800
    E informa a quantidade                       0
    Quando solicitar o cadastro
    Então o sistema deve apresentar a mensagem   Quantidade deve ser maior que zero

*** Keywords ***
Dado que o cuidador acessa a tela de cadastro de medicamento
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=10s

Recarregar pagina
    Go To    ${URL}
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=10s

Dado que o cuidador informa o nome
    [Arguments]    ${nome}=${EMPTY}
    Run Keyword If    '${nome}' != '${EMPTY}'    Input Text    ${INPUT_NOME}    ${nome}

E informa a dose
    [Arguments]    ${dose}=${EMPTY}
    Run Keyword If    '${dose}' != '${EMPTY}'    Input Text    ${INPUT_DOSE}    ${dose}

E informa o horario
    [Arguments]    ${horario}=${EMPTY}
    Run Keyword If    '${horario}' != '${EMPTY}'    Input Text    ${INPUT_HORARIO}    ${horario}

E informa a quantidade
    [Arguments]    ${quantidade}=${EMPTY}
    Run Keyword If    '${quantidade}' != '${EMPTY}'    Input Text    ${INPUT_QUANTIDADE}    ${quantidade}

Quando solicitar o cadastro
    Click Button    ${BOTAO_CADASTRAR}
    Sleep    1s

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem_esperada}
    Sleep    1s
    ${texto}=    Execute Javascript    return document.getElementById('mensagem').innerText;
    Should Be Equal    ${texto}    ${mensagem_esperada}

E fecha o navegador
    Close Browser
```

---
# Relatório de Execução de Testes — Interface de Cadastro de Medicamento

## Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Local (arquivo) |
| URL | file:///C:/faculdade/teste/index.html |
| Data de execução | 05/06/2026 |

---

## Comando de execução

```bash
python -m robot cadastro.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — Cadastro válido | Medicamento cadastrado com sucesso | Medicamento cadastrado com sucesso | Aprovado |
| CT02 — Nome obrigatório | Nome é obrigatório | Nome é obrigatório | Aprovado |
| CT03 — Dose obrigatória | Dose é obrigatória | Dose é obrigatória | Aprovado |
| CT04 — Horário obrigatório | Horário é obrigatório | Horário é obrigatório | Aprovado |
| CT05 — Quantidade inválida | Quantidade deve ser maior que zero | Quantidade deve ser maior que zero | Aprovado |

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução:

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/JVictorMoura/Controle-de-Medicamentos/blob/main/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](https://github.com/JVictorMoura/Controle-de-Medicamentos/blob/main/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](https://github.com/JVictorMoura/Controle-de-Medicamentos/blob/main/output.xml) |
<img width="1224" height="583" alt="image" src="https://github.com/user-attachments/assets/0dc7434b-da1d-420a-9fc2-3c50409c91be" />

<img width="840" height="601" alt="image" src="https://github.com/user-attachments/assets/2c0a0314-56af-4399-b6ca-824f8cd2594f" />




---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

---

## Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro, sem divergências entre os resultados esperados e os resultados obtidos.
