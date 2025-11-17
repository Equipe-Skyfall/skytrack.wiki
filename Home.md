# FATEC Profº Jessen Vidal - São José dos Campos - 4º Semestre DSM - 2025

<p>Projeto desenvolvido para a API (Aprendizagem por Projeto Integrado) do 4° Semestre do curso Desenvolvimento de Software Multiplataforma (DSM) em parceria com a Tecsus.</p>

> _A API se trata de um projeto submetido à metodologia de ensino em implantação na Fatec São José dos Campos, do qual os alunos formam equipes baseadas na metodologia ágil SCRUM, tendo um aluno como Scrum Master, um sendo o Product Owner e o restante dos integrantes como Dev Team._

 <img src="https://github.com/Equipe-Skyfall/skytrack/blob/main/dev-docs/Sistema%20de%20Monitoramento%20Meteorol%C3%B3gico.png" alt="Diagrama do sistema" />

### 📃 Repositórios
- [Repositório FrontEnd](https://github.com/Equipe-Skyfall/skytrack-front)
- [Repositório BackEnd](https://github.com/Equipe-Skyfall/skytrack-back)
- [Repositório BD](https://github.com/Equipe-Skyfall/skytrack-bd)
- [Repositório Principal](https://github.com/Equipe-Skyfall/skytrack)

---

## 📑 Sumário
- [Visão do Projeto](#visao-do-projeto)
- [Cronograma do Projeto](#cronograma)
- [Padrões de Commit](#padrao)
- [Requisitos](#requisitos)
- [Product Backlog](#backlog)
- [Sprint Backlog](#backsprint)
- [Links úteis](#links)
- [Equipe](#equipe)

---

## 🏥 Dores do Cliente

### Problemas Identificados
- **Ausência de dados em tempo real**: Atualmente o cliente não dispõe de informações atualizadas instantaneamente sobre direção e velocidade do vento, índice pluviométrico, umidade, temperatura e pressão.
- **Dificuldade em antecipar riscos**: Sem medições contínuas, se torna complexo a análise de riscos como enchentes, deslizamentos ou eventos climáticos extremos com antecedência.
- **Falta de Padronização**: Estações e sensores seguem padrões diferentes, afetando o recebimento de dados de múltiplas fontes em um único sistema.
- **Decisões Estratégicas Prejudicadas**: Sem dados claros e estruturados, afetando o entendimento de usuários comuns (Ex: Alunos, Pesquisadores).

### Objetivos
- **Instalação de Estações**: Montar e instalar estações meteorológicas de baixo custo, com sensores para chuva, vento, temperatura, umidade e pressão.
- **Sistema de Alerta Automático**: Implementar um sistema de alertas automáticos, notificando em tempo real sobre riscos como chuvas intensas, enchentes e deslizamentos.
- **Centralização de modelos**: Garantir um modelo de dados dinâmico que permita integrar diferentes tipos de sensores e protocolos.
- **Estruturação para acadêmicos**: Incluir conteúdo educativo e dashboards acessíveis para alunos.
- **Escalabilidade**: Preparar o sistema para a adição de novas estações.

---

## 👁 Visão do Projeto <a name="visao-do-projeto"></a>

Nosso projeto é um Sistema de Coleta de Dados Meteorológico em Tempo Real, com foco na prevenção de riscos e desastres naturais. A plataforma centraliza e analisa informações captadas por uma rede de sensores de baixo custo. Haverá um painel de controle moderno e intuitivo e um sistema de notificações proativo.

---

## Cronograma de Sprints <a name="cronograma"></a>
| Sprint | Data | Status | Relatório |
|:------:|:----:|:------:|:---------:|
| 1 | 08/09/2025 à 28/09/2025 | Concluído | [Ver Relatório](https://github.com/Equipe-Skyfall/skytrack/blob/main/docs/Sprint%201)|
| 2 | 06/10/2025 à 26/09/2025 | Concluído |[Ver Relatório](https://github.com/Equipe-Skyfall/skytrack/blob/main/docs/Sprint%202)|
| 3 | 03/11/2025 à 23/11/2025 | Em Andamento | |

---

### 📃 Estrutura de Branches
- **main** — versão estável
- **dev** — desenvolvimento atual
- **sprint-x** — snapshot ao fim da sprint

---

## 💻 Padrões de commit <a name="padrao"></a>

Use os tipos convencionais: `FEAT`, `FIX`, `CHORE`, `DOCS`, `STYLE`, `REFACTOR`, `TEST`, `PERF`, `BUILD`, `REVERT`, `HOTFIX`.

---

## 📜 Product Backlog <a name="backlog"></a>

Veja o backlog no repositório principal — itens incluem CRUDs, ingestão, dashboards e alertas.

---

## 📝 Sprint Backlog <a name="backsprint"></a>

Links para os Backlogs da Sprint estão no repositório principal (docs/Sprint X).

---

## Links Úteis <a name="links"></a>

- [Arquitetura do Projeto](https://github.com/Equipe-Skyfall/skytrack/blob/main/dev-docs/Arquitetura%20do%20Projeto.pdf)
- [Modelo de Entidade e Relacionamento](https://github.com/Equipe-Skyfall/skytrack/blob/main/dev-docs/Modelo-Entidade-Relacionamento.png)
- [WireFrame](https://github.com/Equipe-Skyfall/skytrack/blob/main/dev-docs/Wireframe-Skytrack.pdf)
- [Product Backlog e Requisitos](https://github.com/Equipe-Skyfall/skytrack/blob/main/dev-docs/Product%20Backlog%20e%20Requisitos-2.pdf)

---

## 👥 Equipe <a name="equipe"></a>

|  Foto        |     Função    |           Nome            |                            LinkedIn                            |                      GitHub                       |
| :----: | :-----------: | :-----------------------: | :------------------------------------------------------------: | :-----------------------------------------------: |
| <img src="https://avatars.githubusercontent.com/u/160733714?v=4" width="75px"> | Product Owner  | Eduardo da Silva Fontes | [Linkedin](https://www.linkedin.com/in/eduardo-da-silva-fontes/)  | [GitHub](https://github.com/DuuhZero)           |
| <img src="https://avatars.githubusercontent.com/u/162118889?v=4" width="75px"> | Dev Team | Eduardo Kuwahara Jr. |  [Linkedin](https://www.linkedin.com/in/eduardo-kuwahara-3b2267303/)  | [GitHub](https://github.com/EduardoKuwahara) |
| <img src="https://avatars.githubusercontent.com/u/161594793?v=4" width="75px"> | Dev Team      | Eric Kawata |  [Linkedin](https://www.linkedin.com/in/eric-kawata-99678b302/)  | [GitHub](https://github.com/ericFatec)    |
| <img src="https://avatars.githubusercontent.com/u/144804717?v=4" width="75px"> | Dev Team      | Fábio Hiroshi |  [Linkedin](https://www.linkedin.com/in/f%C3%A1bio-hiroshi-5393a51a0)  | [GitHub](https://github.com/FabioHiros)    |
| <img src="https://avatars.githubusercontent.com/u/119539664?v=4" width="75px">|Dev Team| João Pedro França Alves de Souza |  [Linkedin](https://www.linkedin.com/in/joão-pedro-frança-alves-de-souza-8700a62b3/)  | [GitHub](https://github.com/jofran2001)  |
| <img src="https://avatars.githubusercontent.com/u/162117916?v=4" width="75px"> | Dev Team  | João Vitor Rossi Ferreira |  [Linkedin](https://www.linkedin.com/in/joão-rossi-7311a0301/)  | [GitHub](https://github.com/joaorossiferreira)    |
| <img src="https://avatars.githubusercontent.com/u/95691713?v=4" width="75px"> | Dev Team      | Kathellyn Caroline Alves dos Santos |  [Linkedin](https://www.linkedin.com/in/kathellyn-caroline-a562101b9)  | [GitHub](https://github.com/CarolineKathellyn)    |
| <img src="https://avatars.githubusercontent.com/u/162117908?v=4" width="75px"> | Scrum Master      | Paulo Henrique Martins de Almeida |  [Linkedin](https://www.linkedin.com/in/paulo-almeida-3102452a7/)  | [GitHub](https://github.com/pauloalmeida46)    |
| <img src="https://avatars.githubusercontent.com/u/161987258?v=4" width="75px"> | Dev Team      | Victor Daniel |  [Linkedin](https://www.linkedin.com/in/victor-daniel-ramos-bessa-1436a3215/)  | [GitHub](https://github.com/victordanielrb)    |