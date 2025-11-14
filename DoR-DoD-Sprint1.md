# Definition of Ready (DoR) e Definition of Done (DoD) — Skytrack

Documentação dos critérios de prontidão e conclusão para User Stories e Tasks do projeto Skytrack.

---

## 📋 Definition of Ready (DoR)

O Definition of Ready estabelece os critérios que uma User Story deve atender antes de ser incluída em uma Sprint e desenvolvida pela equipe.

### ✅ Checklist para User Stories

#### Sobre User Stories

- [ ] **Título Claro**: Tem título claro, descrição bem definida e objetivo compreendido
- [ ] **Critérios de Aceitação**: Tem critérios de aceitação escritos e detalhados
- [ ] **Regras de Negócio**: Tem regras de negócio claras e documentadas
- [ ] **Estimativa**: Foi estimada pela equipe (Planning Poker/Story Points)
- [ ] **Dependências**: Sem dependências bloqueadoras identificadas
- [ ] **Compreensão**: Compreensão validada com o time (sem dúvidas pendentes)

#### Sobre Artefatos Correlatos

- [ ] **Documentação Disponível**: Documentação técnica e funcional disponível
- [ ] **Regras de Negócio Detalhadas**: Regras de negócio documentadas com cenários
- [ ] **Estratégia de Testes**: Estratégia de testes definida (unitários, integração, E2E)

---

## ✅ Definition of Done (DoD)

O Definition of Done estabelece os critérios que uma Task deve atender para ser considerada completamente finalizada.

### 📝 Checklist Padrão para Tasks

#### Qualidade e Funcionalidade

- [ ] **Independência**: A task não interfere negativamente no funcionamento de outras funcionalidades ou tarefas já implementadas
- [ ] **Funcionalidade Principal**: A task cumpre integralmente sua finalidade e objetivo definidos
- [ ] **Qualidade do Código**: O código foi escrito seguindo boas práticas de programação, padrões de projeto e convenções estabelecidas pela equipe
- [ ] **Critérios de Aceitação**: Todos os critérios de aceitação definidos pelo Product Owner foram validados e atendidos

#### Testes e Validação

- [ ] **Testes**: Foram criados e executados testes unitários (e/ou automatizados quando aplicável), todos aprovados com sucesso
- [ ] **Revisão por Pares**: O código foi revisado por pelo menos um outro membro da equipe e eventuais ajustes sugeridos foram aplicados

---

## 📊 User Stories Sprint 1

### US 1 - CRUD de Estações

**Como** Administrador, **quero** um CRUD para as estações, **para** gerenciar as informações de cada estação.

**Critérios de Aceitação:**
- Criar estação com: Nome, Localização, Identificador único, Status
- Listar todas as estações cadastradas
- Atualizar dados de uma estação existente
- Excluir estação (exclusão lógica)
- Impedir duplicidade no Identificador
- Registrar ações em log de auditoria

**Regras de Negócio:**
- Apenas Administradores podem usar o CRUD
- Identificador único obrigatório
- Exclusão deve ser lógica (inativar)

### US 2 - Visualizar Lista de Estações

**Como** Usuário Público, **quero** visualizar a lista de estações **para** saber qual estação gerou os dados exibidos.

**Critérios de Aceitação:**
- Exibir lista de estações com: Nome, Localização e Status
- Estações inativas não aparecem para usuários públicos
- Permitir busca por nome ou localização
- Interface responsiva (desktop e mobile)

**Regras de Negócio:**
- Acesso liberado para todos (não requer login)
- Apenas estações ativas podem ser exibidas

### US 3 - CRUD de Parâmetros

**Como** Administrador, **quero** um CRUD para os parâmetros das estações, **para** manusear dados de maneira adequada.

**Critérios de Aceitação:**
- Criar, visualizar, atualizar e excluir parâmetros
- Associar parâmetros a uma ou mais estações
- Validação para tipos de dados (ex: temperatura numérico)
- Registro de alterações em log

**Regras de Negócio:**
- Apenas Administradores têm acesso
- Tipos de parâmetros devem seguir padrões (numérico, texto, booleano)
- Exclusão deve ser lógica

### US 4 - Serviço de Recepção de Dados

**Como** Administrador, **quero** que o sistema tenha um serviço de recepção de dados periódico **para** múltiplas estações que enviem informações sem perda.

**Critérios de Aceitação:**
- O sistema deve receber dados automaticamente em intervalos configurados
- Suporte a múltiplas estações simultâneas
- Garantia de não perda de dados (fila de mensagens)
- Log de recebimento armazenado

**Regras de Negócio:**
- Frequência de coleta configurável
- Falhas devem gerar alerta ao administrador

### US 5 - CRUD de Alertas Meteorológicos

**Como** Administrador, **quero** um CRUD para os alertas de condições meteorológicas, **para** gerar notificações baseadas em informações.

**Critérios de Aceitação:**
- Criar, visualizar, editar e excluir alertas
- Cada alerta deve ter: Tipo, Severidade, Regra disparadora, Mensagem
- Envio automático de notificação ao ser disparado
- Histórico de alertas armazenado

**Regras de Negócio:**
- Apenas Administradores configuram alertas
- Alertas seguem regras baseadas nos parâmetros coletados

### US 6 - Processar e Armazenar Dados do Datalogger

**Como** Administrador, **quero** processar e armazenar automaticamente os dados recebidos via datalogger, **para** utilizá-los no Dashboard.

**Critérios de Aceitação:**
- Dados recebidos devem ser processados em tempo real
- Armazenamento automático no banco de dados
- Dados disponíveis para visualização no Dashboard em até X segundos
- Logs de processamento registrados

**Regras de Negócio:**
- Dados brutos devem ser armazenados antes do processamento
- Falhas no processamento devem gerar notificação

### US 7 - Modelo Dinâmico de Estações

**Como** Cliente, **quero** que o sistema tenha um modelo dinâmico **para** registrar diversas estações com sensores diferentes, **para** receber dados de múltiplas fontes.

**Critérios de Aceitação:**
- Cadastrar diferentes tipos de sensores por estação
- Permitir associação de parâmetros variáveis (ex: chuva, vento, temperatura)
- Sistema deve aceitar inclusão de novos tipos de sensores sem alteração estrutural no código
- Dados de diferentes sensores devem ser armazenados corretamente

**Regras de Negócio:**
- Cada sensor deve estar associado a uma estação
- Validação de compatibilidade entre parâmetros e tipo de sensor

### US 8 - CRUD de Usuários

**Como** Administrador, **quero** um CRUD para os usuários da aplicação, **para** gerenciar acessos e permissões.

**Critérios de Aceitação:**
- Criar usuário com: Nome, E-mail, Senha, Perfil (Administrador/Usuário)
- Listar todos os usuários cadastrados
- Editar dados de usuário
- Desativar usuário (exclusão lógica)
- Garantir que senhas sejam armazenadas de forma segura (hash)

**Regras de Negócio:**
- Apenas Administradores têm acesso
- Cada e-mail deve ser único
- Perfis devem limitar permissões de acesso

---

## 📈 Aplicação Prática

### Como usar o DoR
1. Antes de incluir uma User Story na Sprint, verificar se todos os itens do checklist DoR estão atendidos
2. Se algum item não estiver atendido, a User Story deve retornar para refinamento
3. Product Owner e equipe devem validar conjuntamente o cumprimento dos critérios

### Como usar o DoD
1. Durante o desenvolvimento, a equipe deve verificar continuamente os critérios do DoD
2. Antes de mover uma task para "Done", todos os itens do checklist devem estar marcados
3. A revisão por pares é obrigatória antes da conclusão
4. Apenas tasks que atendem 100% do DoD podem ser consideradas prontas

### Responsabilidades
- **Product Owner**: Garantir clareza nos critérios de aceitação e regras de negócio
- **Scrum Master**: Facilitar o processo e garantir que DoR/DoD sejam seguidos
- **Dev Team**: Implementar seguindo os critérios e realizar revisões por pares

---

## 🔄 Melhoria Contínua

Este documento é vivo e deve ser atualizado conforme a equipe identifica melhorias nos processos. Sugestões de alterações devem ser discutidas nas retrospectivas e implementadas via consenso da equipe.

**Última atualização**: Sprint 1
**Próxima revisão**: Retrospectiva Sprint 2