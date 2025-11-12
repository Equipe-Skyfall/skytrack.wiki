# Arquitetura do Projeto — Skytrack

Visão geral curta

O Skytrack é um sistema de ingestão, processamento e apresentação de dados meteorológicos coletados por estações remotas. O fluxo principal é: estações enviam leituras via MQTT → um receptor persiste dados brutos (MongoDB) → um processador transforma e persiste registros normalizados em PostgreSQL → backend (API) expõe dados ao frontend (aplicação web) e integra regras de alerta.

## Principais componentes

- Estações (dispositivos ESP32, sensores): coletam medidas (vários parâmetros) e publicam mensagens MQTT. Cada estação tem identificador físico (MAC) e timestamp local.

- MQTT Broker (Mosquitto): recebe publicações das estações. Serve como ponto de desacoplamento entre produtores (estações) e consumidores (receptor/processador).

- Receptor / Ingestão: componente que assina tópicos MQTT e grava mensagens brutas em MongoDB. Objetivo: garantir persistência rápida e tolerância a picos de ingestão.

- MongoDB (raw storage): armazena mensagens/leituras brutas (JSON) para retenção imediata e replay em caso de falhas de processamento.

- Processador de Dados (worker): consome dados brutos do MongoDB (ou diretamente do broker), valida e transforma leituras, aplica calibrações e regras, e replica/insere os registros relevantes em PostgreSQL (schema relacional). Também cria registros de alertas (`AlertasRegistrados`) quando regras são acionadas.

- PostgreSQL (fonte de verdade relacional): armazena o modelo relacional principal (estações, leituras normalizadas / materializadas, parâmetros, tipos de alerta, alertas registrados). Usado para consultas, dashboards e histórico.

- Backend (API) — NestJS + Prisma: fornece endpoints REST/GraphQL usados pelo frontend e por integrações externas; aciona operações de resolução de alertas, autenticação e regras administrativas.

- Frontend — React/TypeScript (Vite): painel web para visualização de leituras, gestão de estações e histórico de alertas; consome a API do backend.

- Observabilidade / Jobs: processos de migração, limpeza, e jobs periódicos (ex.: arquivamento de leituras antigas, reprocessamento) e métricas/alertas de infraestrutura.

## Fluxo de dados (resumido)

1. Estação publica leitura → MQTT broker.
2. Receptor (subscriber) persiste a mensagem bruta no MongoDB rapidamente.
3. Processador valida/agrupa/calibra e escreve versões normalizadas em PostgreSQL.
4. Regras de `Tipo_Alerta` são avaliadas; quando verdadeiro, insere um `AlertasRegistrados` em Postgres.
5. Backend expõe APIs para o frontend consultar leituras e alertas; frontend exibe dashboards e permite ações (resolver alerta, parâmetros).

(O diagrama anexo ao projeto mostra esse fluxo com Mosquitto → MongoDB → Processador → PostgreSQL → Backend → Frontend.)

## Responsabilidades e motivos das escolhas

- Desacoplamento e resiliência: usar MQTT + MongoDB desacopla ingestão de processamento; mensagens não são perdidas se o processor estiver offline.
- Flexibilidade de ingestão: MongoDB armazena JSON bruto (esquema flexível) permitindo estações com diferentes conjuntos de sensores.
- Consistência para consultas: PostgreSQL provê consultas relacionais rápidas, índices e integridade para histórico e regras de negócio.
- Processamento assíncrono: regras complexas e calibrações são aplicadas offline (workers), evitando impacto na latência de ingestão.

## Tecnologias observadas no repositório

- Backend: NestJS (arquitetura modular), Prisma (ORM), TypeScript, scripts de migração (Prisma migrations), Dockerfile presente.
- Frontend: React + TypeScript, Vite (build), Tailwind CSS (estilos) — estrutura em `skytrack-front` e `frontend` dentro do monorepo.
- Dados: MongoDB (raw), PostgreSQL (relacional). MQTT broker (Mosquitto) conforme diagrama.

## Escalabilidade e recomendações rápidas

- Ingestão alta: dimensionar o broker e receptor em instâncias múltiplas; usar particionamento de tópicos por estação/grupo.
- Armazenamento de leituras: particionar `LeituraSensor` por tempo (ex.: por mês) ou por estação para reduzir índices monolíticos.
- Processamento: usar filas (Redis/Kafka) entre receptor e processors se desejar maior controle de retry/throughput.
- Observabilidade: exportar métricas (Prometheus) e criar dashboards (Grafana) para taxa de ingestão, atrasos de processamento e erros.
- Backups/retenção: políticas para MongoDB (raw) e PostgreSQL; arquivar leituras brutas antigas em storage frio (S3) se necessário.

## Segurança e operações

- Autenticação/Autorização: proteger API com JWT/OAuth; garantir roles (admin, operator).
- Comunicação segura: MQTT com TLS e autenticação para evitar fontes não autorizadas.
- Secrets: não armazenar credenciais em repositório; usar vaults / provider secrets em deploy.

## Boas práticas e próximos passos possíveis

- Documentar contratos de mensagem MQTT (tópicos, payloads, versão) e disponibilizar exemplos para integradores.
- Adicionar testes de carga para validar o pipeline (ingest → process → query) com volumes esperados.
- Gerar diagramas (SVG/PNG) da arquitetura para a wiki (posso gerar/embutir se desejar).
- Criar DDLs e scripts de índices para PostgreSQL com base na modelagem atual (posso gerar um rascunho).

---

Arquivo criado: `Arquitetura-do-projeto.md` na raiz da wiki.

Próximo passo sugerido: quer que eu gere um diagrama SVG/PNG a partir do fluxo (ou incorporar a imagem anexa) e insira na página da wiki? Se preferir, eu também posso gerar um rascunho de DDL (Postgres) com tabelas principais e índices propostos.
