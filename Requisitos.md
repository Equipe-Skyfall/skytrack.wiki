# Requisitos do Cliente — Skytrack

Data: 2025-11-12

Este documento reúne os requisitos funcionais e não funcionais do sistema Skytrack com base nas referências fornecidas (requisitos do cliente). Ele destina-se a servir como base para desenvolvimento, testes e validação de aceitação.

## 1. Visão Geral

Skytrack é um sistema de monitoramento meteorológico que coleta, armazena, processa e exibe dados de estações meteorológicas. O foco é oferecer dashboards interativos, geração de alertas, APIs bem documentadas e um centro educacional para público estudantil.

## 2. Requisitos Funcionais (RF)

Cada requisito funcional recebe um identificador (RFx), uma breve descrição, critérios de aceitação e prioridade.

- RF1. Integração de novas estações meteorológicas
	- Descrição: Permitir conexão rápida e simples de novas estações físicas, de maneira dinâmica para diferentes tipos de sensores.
	- Critérios de aceitação: cadastro de nova estação via API ou UI; suporte a múltiplos tipos de sensores (temperatura, umidade, vento, pressão, precipitação); validação básica dos dados recebidos.
	- Prioridade: Alta

- RF2. Aquisição de dados meteorológicos
	- Descrição: Coletar, armazenar e interpretar de forma persistente e segura os dados recebidos dos sensores.
	- Critérios de aceitação: ingestão contínua de leituras; persistência em banco (Postgres/Prisma); timestamps e metadados por leitura; logs de ingestão e tratamento de erros.
	- Prioridade: Alta

- RF3. Dashboards
	- Descrição: Painéis visuais que mostrem graficamente parâmetros de cada estação e um panorama geral.
	- Critérios de aceitação: views por estação e globais; gráficos de série temporal; filtros por período e parâmetros; atualização em tempo real ou próximas de tempo-real (polling/websocket).
	- Prioridade: Alta

- RF4. Montagem de Estação Meteorológica
	- Descrição: Documentação e suporte à construção física de uma estação para utilização dos dados.
	- Critérios de aceitação: guia de montagem disponível na documentação; checklist de componentes e instruções básicas de instalação.
	- Prioridade: Média

- RF5. Notificações meteorológicas / Alertas
	- Descrição: Emissão de avisos e alertas baseados em condições climáticas específicas e thresholds configuráveis.
	- Critérios de aceitação: definição de regras (ex.: temperatura > X, chuva > Y); envio de notificações via UI (badge) e API; histórico de alertas (ativo/inativo).
	- Prioridade: Alta

- RF6. Guias interativos / Centro Educacional
	- Descrição: Fornecer explicações sobre parâmetros, conversões, fórmulas, e conceitos para público estudantil.
	- Critérios de aceitação: seção educativa no frontend com conteúdo didático, exemplos e fórmulas; navegação por abas; conteúdo responsivo.
	- Prioridade: Média

- RF7. Gestão de administradores
	- Descrição: Cadastrar e gerenciar administradores do sistema para configuração e operação.
	- Critérios de aceitação: CRUD de usuários administradores com controles de acesso; auditoria básica de ações administrativas.
	- Prioridade: Alta

- RF8. Relatórios
	- Descrição: Gerar relatórios distintos a partir dos dados coletados, com filtros e exportação (CSV/PDF).
	- Critérios de aceitação: pelo menos três tipos de relatórios (diário, mensal, evento); opção de exportar; filtros por estação e intervalo.
	- Prioridade: Média

- RF9. CRUD de Entidades
	- Descrição: CRUD completo para Estação, Parâmetros, Alertas e Usuários Administradores.
	- Critérios de aceitação: endpoints REST com validação; interface UI para operações principais; testes de integração básicos.
	- Prioridade: Alta

## 3. Requisitos Não Funcionais (RNF)

- RNF1. Experiência do Usuário (UX)
	- Descrição: Design dos dashboards deve priorizar usabilidade e estética para melhor engajamento dos usuários.
	- Critérios de aceitação: layouts responsivos, acessibilidade básica (contraste, tamanhos), testes de usabilidade com pelo menos 3 usuários.

- RNF2. Engajamento Estudantil
	- Descrição: Fomentar o interesse dos alunos do ensino médio e superior por meio de conteúdo prático e interativo.
	- Critérios de aceitação: centro educativo com exemplos práticos; conteúdos explicativos; gamificação leve (badges/achievements) — opcional.

- RNF3. Documentação de APIs
	- Descrição: Documentação detalhada para todas as rotas da API, incluindo exemplos de uso.
	- Critérios de aceitação: documentação Swagger/OpenAPI atualizada; exemplos de request/response; guia de autenticação.

- RNF4. Pipeline de Integração Contínua (CI)
	- Descrição: Implementar pipeline para automação de testes e validações.
	- Critérios de aceitação: CI com lint, build e testes unitários; PRs com checagens obrigatórias.

- RNF5. Deploy Automático
	- Descrição: Configuração de processos automáticos de deploy para garantir atualizações consistentes do sistema.
	- Critérios de aceitação: pipeline CD configurado (ex.: GitHub Actions/azd) para ambientes de staging e produção; rollback simples em caso de falha.

## 4. Critérios Gerais de Qualidade

- Segurança: armazenamento seguro de credenciais e tokens; HTTPS obrigatório em produção.
- Escalabilidade: design para suportar múltiplas estações e crescimento de volume de dados.
- Observabilidade: logs, métricas e alertas operacionais básicos (uptime, erros de ingestão).
- Testes: cobertura mínima de testes unitários para módulos críticos (ingestão, alertas, autenticação).

## 5. Backlog e Priorização (sugestão)

1. RF2 (Aquisição de dados) — infraestrutura de ingestão e persistência
2. RF3 (Dashboards) — visualização e filtros
3. RF5 (Alertas) — regras e histórico
4. RF7 / RF9 (Admin + CRUD) — gestão e endpoints
5. RNF3 / RNF4 / RNF5 — documentação, CI/CD
6. RF6 (Centro Educacional) — conteúdo e UX

## 6. Anexos e Referências

- Documento de requisitos original (imagens fornecidas pelo cliente)
- Guia de Instalação e Arquitetura: `dev-docs/instalacao.md`, `dev-docs/Arquitetura do projeto.pdf`
- API docs: `src/api` (Swagger) — mantenha sincronizado

---

Se quiser, eu posso:
- gerar uma versão em HTML pronta para publicação;
- criar issues/épicos no repositório com cada requisito;
- gerar o arquivo `dev-docs/api-alerts-history.md` mencionado anteriormente.
