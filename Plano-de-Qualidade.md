# Plano de Qualidade

Baseado no modelo de qualidade da ISO/IEC 25010

Este plano de qualidade define como será avaliada a qualidade do sistema desenvolvido no projeto. O sistema tem como objetivo ajudar famílias a controlar os medicamentos de um idoso, organizando horários, quantidades e avisando quando os remédios estiverem acabando.

Para definir os critérios de qualidade do sistema foi utilizado como referência o modelo de qualidade da ISO/IEC 25010, que apresenta diferentes características importantes para avaliar softwares.

---

## 1. Atributos de Qualidade

### 1.1 Adequação Funcional

O sistema precisa funcionar corretamente e atender às funcionalidades principais, como cadastro de medicamentos, controle de horários e acompanhamento da quantidade de remédios disponíveis.

| Item | Descrição |
|---|---|
| **Meta** | Pelo menos 95% das funcionalidades planejadas devem estar implementadas. Nos testes realizados, 90% ou mais das funcionalidades devem funcionar corretamente. Não devem existir erros graves nas funcionalidades principais. |
| **Métrica** | Quantidade de funcionalidades que funcionam corretamente em relação ao total planejado. Número de erros graves encontrados durante os testes. |
| **Metodologia de Validação** | Testes manuais de cada funcionalidade do sistema, registrando quais funcionam corretamente e quais apresentam falhas. |

---

### 1.2 Usabilidade

O sistema será utilizado por familiares ou cuidadores, e possivelmente por pessoas que não têm muita experiência com tecnologia. Por isso, é importante que a interface seja simples e fácil de entender.

| Item | Descrição |
|---|---|
| **Meta** | Um usuário deve conseguir cadastrar um medicamento em até 2 minutos. Pelo menos 85% dos usuários devem conseguir realizar as tarefas básicas sem dificuldades. A avaliação de usabilidade deve ser maior que 4 em uma escala de 1 a 5. |
| **Métrica** | Tempo medido para realização de tarefas. Percentual de usuários que completam as tarefas sem ajuda. Nota média de avaliação de usabilidade. |
| **Metodologia de Validação** | Testes com usuários simulando o uso real do sistema, utilizando cronômetro para medir o tempo das tarefas e aplicando questionário de avaliação ao final. |

---

### 1.3 Confiabilidade

Como o sistema controla medicamentos, é importante que ele funcione corretamente e não apresente erros que possam prejudicar o controle dos remédios.

| Item | Descrição |
|---|---|
| **Meta** | O sistema deve funcionar corretamente em pelo menos 95% do tempo durante os testes. O número de falhas críticas encontradas deve ser mínimo. |
| **Métrica** | Percentual de tempo em que o sistema funciona sem falhas. Número de falhas críticas registradas durante os testes. |
| **Metodologia de Validação** | Execução contínua de testes manuais e automatizados, registrando todas as falhas encontradas e calculando o percentual de funcionamento correto. |

---

### 1.4 Eficiência de Desempenho

O sistema precisa responder rapidamente às ações do usuário para não dificultar o uso no dia a dia.

| Item | Descrição |
|---|---|
| **Meta** | O tempo de carregamento das páginas deve ser menor que 2 segundos. As operações de cadastro e consulta devem ocorrer em menos de 1 segundo. |
| **Métrica** | Tempo de resposta das páginas medido em segundos. Tempo de execução das operações de cadastro e consulta. |
| **Metodologia de Validação** | Medição do tempo de resposta utilizando cronômetro e ferramentas de desenvolvedor do navegador durante a execução das tarefas principais do sistema. |

---

## 2. Métodos de Medição Recomendados em Contexto Profissional

Em um ambiente profissional, existem outras formas mais avançadas de avaliar a qualidade de um sistema. Alguns exemplos são:

- Testes automatizados utilizando ferramentas específicas
- Testes de desempenho com muitos usuários acessando o sistema ao mesmo tempo
- Monitoramento contínuo do sistema em ambiente real de uso
- Ferramentas de análise automática da qualidade do código
