# Integração Contínua (CI)

## Introdução

A pipeline de Integração Contínua do SkyTrack automatiza a validação de código sempre que mudanças são propostas ou integradas ao repositório. Este processo garante que apenas código testado, validado e funcionando seja incorporado às branches principais do projeto.

## Por que CI no SkyTrack?

O SkyTrack é uma aplicação para monitoramento meteorológico. Por isso, a pipeline de CI é essencial para:

- Prevenir bugs que possam comprometer a coleta ou exibição de dados meteorológicos
- Garantir que as APIs de estações e alertas funcionem corretamente
- Validar a integridade das migrações de dados entre MongoDB e PostgreSQL
- Manter a qualidade do código TypeScript através de verificações automáticas
- Assegurar que mudanças não quebrem funcionalidades existentes

## Stack Tecnológica da Pipeline

A pipeline CI do SkyTrack utiliza:

| Tecnologia | Uso |
|------------|-----|
| **GitHub Actions** | Orquestração da pipeline de CI/CD |
| **Node.js 20** | Ambiente de execução |
| **TypeScript** | Validação de tipos e compilação |
| **ESLint** | Análise estática e padrões de código |
| **Jest** | Framework de testes |
| **Prisma** | Geração de cliente ORM |
| **npm** | Gerenciamento de dependências |

## Workflow Atual

### Triggers da Pipeline

A pipeline é executada automaticamente nos seguintes eventos:

**Pull Requests** direcionados para:
- `main` (produção)
- `dev` (desenvolvimento)
- `test` (testes)

**Push direto** para:
- `main` (apenas após aprovação de PR)

### Etapas da Pipeline

#### 1. Checkout do Código
A primeira etapa obtém o código-fonte do repositório usando `actions/checkout@v4`.

#### 2. Configuração do Ambiente Node.js
Instala e configura o Node.js versão 20 com cache do npm para acelerar builds subsequentes.

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'
```

#### 3. Instalação de Dependências
Utiliza `npm ci` (clean install) em vez de `npm install` para garantir instalação determinística baseada no `package-lock.json`.

#### 4. Geração do Cliente Prisma
O cliente Prisma é gerado a partir do schema, permitindo acesso tipado ao banco de dados PostgreSQL.

```bash
npx prisma generate
```

Isso cria os tipos TypeScript que representam as tabelas de:
- Estações meteorológicas
- Alertas registrados
- Parâmetros de medição
- Leituras de sensores

#### 5. Análise de Código (Linting)
O ESLint examina todo o código TypeScript em busca de:
- Problemas de sintaxe
- Violações de padrões de código
- Possíveis bugs
- Code smells

```bash
npm run lint
```

#### 6. Verificação de Tipos
O compilador TypeScript valida todos os tipos sem gerar código de saída, garantindo type safety.

```bash
npm run typecheck
```

Esta etapa é crucial pois o SkyTrack trabalha com dados estruturados de sensores e precisa de garantias de tipo.

#### 7. Execução de Testes
Os testes unitários são executados usando Jest, validando:
- Funcionamento dos controllers
- Integridade dos repositories
- Validações de dados

```bash
npm test
```

#### 8. Build da Aplicação
Por fim, a aplicação é compilada de TypeScript para JavaScript, gerando os arquivos de produção.

```bash
npm run build
```

## Arquivo de Configuração

O workflow está definido em `.github/workflows/ci.yml`:

```yaml
name: CI/CD

on:
  pull_request:
    branches: [ main, dev, test ]
  push:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v4

    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '20'
        cache: 'npm'

    - name: Install dependencies
      run: npm ci

    - name: Generate Prisma client
      run: npx prisma generate

    - name: Run linting
      run: npm run lint

    - name: Run type checking
      run: npm run typecheck

    - name: Run tests
      run: npm test

    - name: Build
      run: npm run build
```


## Quando a Pipeline Falha

Se qualquer etapa da pipeline falhar, o PR não pode ser mergeado. Falhas comuns incluem:

**Linting**
- Imports não utilizados
- Variáveis declaradas mas não usadas
- Violações de regras ESLint

**Type Checking**
- Tipos incompatíveis
- Propriedades inexistentes
- Retornos de função incorretos

**Testes**
- Quando os testes unitários falham

**Build**
- Erros de compilação TypeScript
- Problemas com o Prisma schema
- Dependências faltando

## Padrões de Desenvolvimento

Para garantir que seu código passe na pipeline:

### Antes de Criar um PR

1. **Execute o linting localmente**
   ```bash
   npm run lint
   ```

2. **Corrija automaticamente problemas de formatação**
   ```bash
   npm run lint:fix
   ```

3. **Verifique os tipos**
   ```bash
   npm run typecheck
   ```

4. **Execute os testes**
   ```bash
   npm test
   ```

5. **Teste o build**
   ```bash
   npm run build
   ```

### Durante o Desenvolvimento

- Use `npm run dev` para desenvolvimento com hot reload
- Execute `npx prisma studio` para visualizar o banco de dados
- Rode `npm run test:watch` para testes contínuos
- Use `npm run format` para formatar código com Prettier



## Monitoramento da Pipeline

Você pode acompanhar o status da pipeline:

1. Na aba **Actions** do repositório GitHub
2. Diretamente no PR, na seção **Checks**
3. Através de notificações do GitHub (configuráveis)

Cada execução mostra:
- Tempo de execução de cada etapa
- Logs detalhados
- Status de sucesso/falha
- Histórico de execuções anteriores

---
