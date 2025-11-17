# Tecnologias — Skytrack

## 🛠️ Stack Tecnológico

### Frontend
<div align="center">

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-B73BFE?style=for-the-badge&logo=vite&logoColor=FFD62E)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

</div>

- **React 18** - Biblioteca para interfaces de usuário
- **TypeScript** - Tipagem estática para JavaScript
- **Vite** - Build tool e dev server rápido
- **Tailwind CSS** - Framework CSS utilitário
- **Chart.js** - Biblioteca para gráficos e visualizações
- **Axios** - Cliente HTTP para consumo de APIs

### Backend
<div align="center">

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-3982CE?style=for-the-badge&logo=Prisma&logoColor=white)

</div>

- **NestJS** - Framework Node.js com arquitetura modular
- **Node.js** - Runtime JavaScript server-side
- **TypeScript** - Linguagem principal do backend
- **Prisma** - ORM moderno para TypeScript
- **Jest** - Framework de testes
- **Swagger** - Documentação automática de APIs

### Banco de Dados
<div align="center">

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)

</div>

- **PostgreSQL** - Banco principal para dados relacionais
- **MongoDB** - Armazenamento de dados brutos (raw data)
- **Redis** - Cache e sessões (planejado)

### IoT e Comunicação
<div align="center">

![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)

</div>

- **MQTT** - Protocolo de comunicação IoT
- **Mosquitto** - Broker MQTT
- **ESP32** - Microcontrolador das estações
- **Arduino IDE** - Desenvolvimento do firmware

### DevOps e Deploy
<div align="center">

![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft_Azure-0089D0?style=for-the-badge&logo=microsoft-azure&logoColor=white)

</div>

- **Docker** - Containerização da aplicação
- **GitHub Actions** - CI/CD Pipeline
- **Azure** - Cloud hosting e deploy
- **Azure Container Apps** - Orquestração de containers

## 🏗️ Arquitetura de Branches

```
main
├── dev
│   ├── feature/crud-estacoes
│   ├── feature/dashboard
│   └── feature/alertas
└── sprint-x (snapshot)
```

### Estratégia de Branching
- **main** — Versão estável em produção
- **dev** — Desenvolvimento atual, base para PRs
- **feature/** — Desenvolvimento de funcionalidades específicas
- **sprint-x** — Snapshot ao fim de cada sprint
- **hotfix/** — Correções urgentes em produção

## 🔧 Ferramentas de Desenvolvimento

### Editores e IDEs
- **VS Code** - Editor principal da equipe
- **Extensions**: Prettier, ESLint, GitLens, Thunder Client

### Gestão de Projeto
- **Jira** - Gestão de tarefas e sprints
- **GitHub** - Repositórios e controle de versão
- **Discord** - Comunicação da equipe
- **Figma** - Design e prototipação

### Testes e Qualidade
- **Jest** - Testes unitários e integração
- **Cypress** - Testes E2E (planejado)
- **ESLint** - Linting de código
- **Prettier** - Formatação automática
- **Husky** - Git hooks para qualidade

## 📊 Monitoramento e Observabilidade

### Logs e Métricas
- **Application Insights** - Monitoramento Azure
- **Console logs** - Logs estruturados
- **Health checks** - Verificação de saúde da API

### Segurança
- **JWT** - Autenticação de usuários
- **Bcrypt** - Hash de senhas
- **HTTPS** - Comunicação segura
- **Environment Variables** - Proteção de secrets

## 🚀 Pipeline de Deploy

### Processo de CI/CD
1. **Commit** → Feature branch
2. **Pull Request** → Code review
3. **Merge** → Dev branch
4. **Tests** → Testes automatizados
5. **Build** → Docker images
6. **Deploy** → Azure Container Apps

### Ambientes
- **Development** - Branch dev, deploy automático
- **Staging** - Testes de integração
- **Production** - Branch main, deploy manual