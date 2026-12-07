# Diário da Dissertação

**Tema:** Sistema Inteligente de Observabilidade e Diagnóstico de Incidentes em Plataformas Cloud-IoT

- **Orientador:** Prof. Doutor Hélder Zagalo
- **Coorientador:** Fernão Abreu
- **Projeto:** CUK4ALL - New Technologies for Autonomous Kitchens
- **Empresa:** Wish And Cook
- **Bolsa:** Bolsa de Investigação (BI) - DETI, Universidade de Aveiro

---

## Semana 1 - 21 a 27 de setembro de 2026

### Tarefas realizadas
- [x] Ler a proposta da tese e o plano de trabalhos da bolsa (projeto CUK4ALL), percebendo a ligação entre ambos: a plataforma Wish And Cook é o caso de estudo da dissertação
- [x] Levantar as tecnologias envolvidas (Docker, Prometheus/Grafana, OpenTelemetry, ELK, Python, deteção de anomalias)
- [x] Identificar os 3 pilares da observabilidade: logs, métricas e traces

### Tarefas a realizar
- [ ] Reunião com orientador e coorientador na Wish&Cook
- [ ] Conhecer a plataforma Cloud-IoT existente
- [ ] Iniciar leitura de papers

### Notas
- Tarefa 1 (meses 1-2): estado da arte
- Tarefa 2 (meses 2-3): requisitos + arquitetura
- Tarefa 3 (meses 3-6): desenvolvimento + testes preliminares

---

## Semana 2 - 28 de setembro a 4 de outubro de 2026

### Tarefas realizadas
- [x] Reunião (segunda-feira) no escritório da Wish&Cook com o orientador e o coorientador
- [x] Perceber o funcionamento da plataforma existente
- [x] Conhecer o espaço novo de construção das cozinhas autónomas
- [x] Ler paper: *Adaptive Anomaly Detection for IoT Data in Hierarchical Edge Computing* - apontamentos e análise
- [x] Ler paper: *Anomaly Detection and Failure Root Cause Analysis in (Micro) Service-Based Cloud Applications* - apontamentos e análise

### Tarefas a realizar
- [ ] Ler paper: *Integrating Large Language Models with Cloud-Native Observability for Automated Root Cause Analysis and Remediation* - apontamentos e análise
- [ ] Ler paper: *Observability in Fog Computing* - apontamentos e análise
- [ ] Fazer e preparar a apresentação para a Sprint 1

### Notas
- Existem vários métodos de root cause analysis e de deteção de anomalias
- Ver mais tarde qual se aplica melhor ao caso da Wish&Cook

---

## Semana 3 - 5 a 11 de outubro de 2026

### Tarefas realizadas
- [ ] Ler paper: *Integrating Large Language Models with Cloud-Native Observability for Automated Root Cause Analysis and Remediation* - apontamentos e análise
- [ ] Ler paper: *Observability in Fog Computing* - apontamentos e análise
- [ ] Fazer e preparar a apresentação para a Sprint 1

### Tarefas a realizar
- Preparar para apresentação da Sprint 1
- Ver que logs, métricas e monitorização já existem na plataforma Wish and Cook
- Ler paper: *Anomaly Detection for IoT Time-Series Data: A Survey* - apontamentos e análise



### Notas
No primeiro paper, usam o LLM para diagnosticar a causa raiz e propor a remediação, mas não explicam como separaram os dados de treino dos de teste nem como mediram os resultados, por isso os ganhos reportados não são verificáveis.

---

## Semana 4 - 12 a 18 de outubro de 2026

### Tarefas realizadas
- [x] Preparar a apresentação da Sprint 1
- [x] Ver que logs, métricas e monitorização já existem na plataforma Wish and Cook
- [x] Ler paper: *Anomaly Detection for IoT Time-Series Data: A Survey* - apontamentos e análise

### Tarefas a realizar
- [ ] Ler paper: *A Survey of AIOps Methods for Failure Management* (Notaro, Cardoso, Gerndt) - apontamentos e análise
- [ ] Ler paper: *Automatic Root Cause Analysis via Large Language Models for Cloud Incidents* (Chen et al.) - apontamentos e análise
- [ ] Ler paper: *Anomaly Detection and Root-Cause Identification in Microservices: A Survey* (Barata et al.) - apontamentos e análise




### Notas
Com base apenas na análise do código e da configuração (a stack ainda não foi executada): a monitorização cobre parte da infraestrutura, mas a configuração da aplicação tem erros, os alertas não estão ativos e não há traces. No repositório, as métricas não identificam os robôs e o broker MQTT não é monitorizado.

---

## Semana 5 - 19 a 25 de outubro de 2026

### Tarefas realizadas
- [x] Ler paper: *A Survey of AIOps Methods for Failure Management* (Notaro, Cardoso, Gerndt) - apontamentos e análise
- [x] Ler paper: *Automatic Root Cause Analysis via Large Language Models for Cloud Incidents* (Chen et al.) - apontamentos e análise
- [x] Ler paper: *Anomaly Detection and Root-Cause Identification in Microservices: A Survey* (Barata et al.) - apontamentos e análise

### Tarefas a realizar
- [ ] Ler paper: *Evaluation of IoT Self-healing Mechanisms using Fault-Injection in Message Brokers* (Duarte et al.) - apontamentos e análise
- [ ] Ler paper: *ART: A Unified Unsupervised Framework for Incident Management in Microservice Systems* (Sun et al.) - apontamentos e análise
- [ ] Ler paper: *Flow-of-Action: SOP Enhanced LLM-Based Multi-Agent System for Root Cause Analysis* (Pei et al.) - apontamentos e análise
- [ ] Ler paper: *Solving The IoT Cascading Failure Dilemma using A Cooperative Multi-agent System* (Guittoum et al.) - apontamentos e análise
- [ ] Ler paper: *RCAEval: A Benchmark for Root Cause Analysis of Microservice Systems with Telemetry Data* (Pham et al.) - apontamentos e análise
- [ ] Fazer o PPT da Sprint 2 de PDE

### Notas
- **Notaro et al.:** organiza a gestão de falhas em AIOps. O sistema da tese é reativo (deteção, causa raiz e remediação), e a remediação é a parte menos estudada.
- **Chen et al. (RCACopilot):** usa um LLM para classificar a causa raiz de incidentes cloud a partir de evidência recolhida automaticamente. Depende de um histórico de incidentes rotulados, que a Wish&Cook não tem.
- **Barata et al.:** a abordagem mais comum é deteção não supervisionada com causa raiz baseada em grafos. Os resultados dos artigos não são comparáveis entre si e não há trabalhos em IoT.

---

## Semana 6 - 26 de outubro a 1 de novembro de 2026

### Tarefas realizadas
- [x] Ler paper: *Evaluation of IoT Self-healing Mechanisms using Fault-Injection in Message Brokers* (Duarte et al.) - apontamentos e análise
- [x] Ler paper: *ART: A Unified Unsupervised Framework for Incident Management in Microservice Systems* (Sun et al.) - apontamentos e análise
- [x] Ler paper: *Flow-of-Action: SOP Enhanced LLM-Based Multi-Agent System for Root Cause Analysis* (Pei et al.) - apontamentos e análise
- [x] Ler paper: *Solving The IoT Cascading Failure Dilemma using A Cooperative Multi-agent System* (Guittoum et al.) - apontamentos e análise
- [x] Ler paper: *RCAEval: A Benchmark for Root Cause Analysis of Microservice Systems with Telemetry Data* (Pham et al.) - apontamentos e análise
- [x] Fazer o PPT da Sprint 2 de PDE

### Tarefas a realizar
- [ ] Fazer a apresentação para a Sprint 2 de PDE
- [ ] Ler paper: *OpsCortex: Operational Memory for Self-Diagnosing Microservice Systems* (Seedat) - apontamentos e análise
- [ ] Ler paper: *MicroRCA-Agent: Microservice Root Cause Analysis Method Based on Large Language Model Agents* (Tang et al.) - apontamentos e análise
- [ ] Ler paper: *ST-GraphRCA: A Root Cause Analysis Model for Spatio-Temporal Graph Propagation in IoT Edge Computing* (Su et al.) - apontamentos e análise

---

## Semana 7 - 2 a 8 de novembro de 2026

### Tarefas realizadas
- [x] Apresentação da Sprint 2 de PDE (3 de novembro)
- [x] Ler paper: *ST-GraphRCA* (Su et al.) - apontamentos e análise
- [x] Escrever a introdução e a motivação e definir a estrutura do estado da arte
- [x] Analisar o feedback do orientador sobre o documento da dissertação
- [x] Levantamento das plataformas de observabilidade existentes (Dynatrace, Datadog, Grafana, ThingsBoard, HolmesGPT)
- [x] Plano da Sprint 3: arquitetura, tecnologias e mapa de dependências

### Tarefas a realizar
- [ ] Conhecer o kitchen-services e pô-lo a correr localmente
- [ ] Escrever a secção *Faults, Incidents and AIOps* do estado da arte

### Notas
- O orientador pediu que o estado da arte inclua sistemas completos, e não só técnicas, e as especificidades da IoT.
- As plataformas comerciais não conhecem os dispositivos e o ThingsBoard só tem alarmes por regras. O HolmesGPT é o mais próximo da proposta.

---

## Semana 8 - 9 a 15 de novembro de 2026

### Tarefas realizadas
- [x] Estudar o kitchen-services e o caminho de uma encomenda (cloud → RabbitMQ → backend → MQTT → dispositivos)
- [x] Pôr o ambiente local-dev a correr
- [x] Primeira versão da taxonomia de falhas
- [x] Escrever a secção *Faults, Incidents and AIOps* do estado da arte e acrescentar as referências em LaTeX
- [x] Começar o coletor de métricas MQTT

### Tarefas a realizar
- [ ] Terminar o coletor e criar um dashboard no Grafana
- [ ] Injetar falhas e verificar se aparecem no dashboard

### Notas
- A monitorização não tem alertas ativos e não mede as respostas dos dispositivos.

---

## Semana 9 - 16 a 22 de novembro de 2026

### Tarefas realizadas
- [x] Coletor que mede a latência de cada dispositivo, os comandos atrasados e as encomendas paradas (MQTT + Redis)
- [x] Dashboard "Kitchen Operations" no Grafana
- [x] Scripts para injetar 8 falhas (F1 a F8) e medir se foram detetadas
- [x] Pesquisa de métodos de deteção de anomalias e do papel dos LLMs na deteção
- [x] Arquitetura proposta para a Sprint 3

### Tarefas a realizar
- [ ] Slides da Sprint 3 (entrega a 23 de novembro) e apresentação (24 de novembro)
- [ ] Escolher os métodos de deteção a comparar com os limites fixos
- [ ] Continuar o estado da arte

### Notas
- Com limites fixos, F1, F3, F4, F5, F7 e F8 foram detetadas com a causa certa.
- O F2 (carro lento) não foi detetado, porque não passa os limites. O F6 (navigator em baixo) foi detetado uma vez, mas a causa apontada foi um carro.


---

## Semana 10 - 23 a 29 de novembro de 2026

### Tarefas realizadas
- [x] Slides e apresentação da Sprint 3 (24 de novembro)
- [x] Alarmes novos no coletor: ação presa, ação parada por tipo e encomenda parada
- [x] Exportar as métricas da Sprint 3 do Prometheus para CSV (só guarda 15 dias)
- [x] Plano da Sprint 4 (24 nov → 15 dez)
- [x] Recolha de dados de treino: encomendas automáticas com ruído nos tempos e reposição de stock
- [x] Pesquisa de papers para a secção 3.6 (*Fault Injection and Evaluation*)

### Tarefas a realizar
- [ ] Métodos de deteção: M1 (mediana + MAD) e Isolation Forest, comparados com os limites fixos (M0)
- [ ] Terminar a secção 3.1 do estado da arte

### Notas
- Durante a recolha houve avarias reais, não injetadas (PC desligado, falta de água, req_id errado no navigator, stock sem lotes). O coletor detetou algumas em 20 s a 3 min, mas ninguém viu o alarme e a cozinha ficou parada horas.

---

## Semana 11 - 30 de novembro a 6 de dezembro de 2026

### Tarefas realizadas
- [x] Escrever a secção 3.1 do estado da arte (3.1.1 taxonomias, 3.1.2 representação do conhecimento, 3.1.3 tabela comparativa)`
- [x] Registar os incidentes reais (I1–I8) e os alarmes que fazem falta
- [x] Ronda de teste com falhas injetadas e avaliação automática (ground truth)
- [x] Página com os resultados (tempo de cada comando comparado com o normal do treino)

### Tarefas a realizar
- [ ] M1: limites aprendidos por comando (mediana + MAD), com o k escolhido só com o treino (*leave-one-out*)
- [ ] Isolation Forest (M3) e primeira versão da causa raiz (AC@1/AC@3)
- [ ] Slides da Sprint 4 (15 de dezembro)
- [ ] Continuar o estado da arte (3.2 em diante)

### Notas
- M0 (limites fixos): 15 de 18 falhas detetadas; o carro lento (F2) nunca passa os limites fixos.
- M1: 18 de 18 falhas, mais depressa (mediana de 19 s contra 23 s), com 1 falso alarme, como o M0.
