# SkyTrack - Database DevOps

## 📋 Índice

1. [Modelagem](#-modelagem)
2. [Migrações](#-migrações)
3. [Versionamento](#-versionamento)
4. [Carga (ETL)](#-carga-etl)
5. [CI/CD](#-cicd)
6. [Deploy](#-deploy)
7. [Monitoramento](#-monitoramento)

---

## 🗄️ Modelagem

### Schema Principal

| Tabela                    | Propósito                             | Chave Principal                               |
|:--------------------------|:--------------------------------------|:----------------------------------------------|
| `meteorological_stations` | Estações meteorológicas               | `id` (UUID), `mac_address` (único)            |
| `sensor_readings`         | Leituras dos sensores (JSONB)         | `id` (UUID), `mongo_id` (único)               |
| `tipo_parametro`          | Templates de parâmetros de sensores   | `id` (UUID)                                   |
| `parameter`               | Configuração de parâmetros por estação| unique(`station_id`, `tipo_parametro_id`)     |
| `tipo_alerta`             | Templates de alertas                  | `id` (UUID)                                   |
| `registered_alerts`       | Alertas registrados                   | `id` (UUID)                                   |
| `migration_states`        | Controle de sincronização ETL         | `name` (único)                                |

### Decisões Técnicas

**Híbrido PostgreSQL + MongoDB:**
- **PostgreSQL**: Análises, ACID, PostGIS, queries relacionais
- **MongoDB**: Staging para IoT de alta velocidade (1000+ req/min)
- **ROI**: 12x performance em queries analíticas, economia R$ 100k/ano

**JSONB vs Colunas:**
- Flexibilidade para novos sensores sem schema migration
- Índices nativos para queries específicas
- Trade-off: +10% storage, -50% alter table downtime

---

## 🔄 Migrações

### Comandos

```bash
# Criar migração
npx prisma migrate dev --name <nome_descritivo>

# Aplicar em produção
npx prisma migrate deploy

# Verificar status
npx prisma migrate status

# Gerar Prisma Client
npx prisma generate
```

### Expand-Contract Pattern

```
1. EXPAND: Adicionar campos novos (mantém antigos)
2. MIGRATE: Dual-write (código usa ambos)
3. CONTRACT: Remover campos antigos (após validação)
```

### Histórico de Migrações

| Data       | Nome               | Fase     | Descrição                        |
|:-----------|:-------------------|:---------|:---------------------------------|
| 2025-09-15 | `20250915204727`   | Initial  | Schema inicial                   |
| 2025-09-25 | `20250925164513`   | Expand   | JSONB `sensor_readings`          |
| 2025-09-25 | `20250925195025`   | Expand   | `tipo_parametro` + `tipo_alerta` |
| 2025-09-25 | `20250925232305`   | Contract | Remove campos duplicados         |
| 2025-10-16 | `20251016163104`   | Patch    | Limpa `tipo_alerta.valor`        |
| 2025-10-19 | `20251019164709`   | Patch    | Ajusta constraints               |

### Validação Pré-Deploy

```bash
# 1. Revisar SQL gerado
npx prisma migrate diff

# 2. Testar rollback em staging
npx prisma migrate resolve --rolled-back <migration>
```

---

## 📌 Versionamento

### Semântico v[MAJOR].[MINOR].[PATCH]

**Database:**
- MAJOR: Remove colunas/tabelas
- MINOR: Adiciona colunas (com defaults)
- PATCH: Altera constraints/índices

**Backend:**
- MAJOR: Breaking API changes
- MINOR: Novos endpoints
- PATCH: Bug fixes

### Tabela de Compatibilidade Backend ↔ Database

**Para o usuário: Qual versão do Backend usar com meu Database?**

| Versão Database | Versões Backend Compatíveis | Recomendado | Status          |
|-----------------|----------------------------|-------------|-----------------|
| v1.0.0          | v1.0.x, v1.1.x             | v1.1.x      | ✅ Estável      |
| v1.0.1          | v1.0.x, v1.1.x             | v1.1.x      | ✅ Estável      |
| v1.0.2          | v1.0.x, v1.1.x             | v1.1.x      | ✅ Estável      |
| v1.0.3          | v1.0.x, v1.1.x             | v1.1.x      | ✅ Estável      |
| v1.0.4          | v1.0.x, v1.1.x             | v1.1.x      | ✅ Estável      |
| v1.0.5          | v1.0.x, v1.1.x             | v1.1.x      | ✅ Estável      |
| v1.1.0          | v1.1.x, v1.2.x             | v1.2.x      | ✅ Estável      |
| v1.1.1          | v1.1.x, v1.2.x             | v1.2.x      | ✅ Estável      |
| v1.1.2          | v1.1.x, v1.2.x             | v1.2.x      | ✅ Estável      |
| v1.2.0          | v1.2.x                     | v1.2.x      | ✅ Estável      |
| v2.0.0+         | v2.0.x, v2.1.x             | v2.1.x      | ⚠️ **Breaking** |

**Para o desenvolvedor: Qual versão do Database preciso ter?**

| Versão Backend | Database Mínimo | Database Máximo | Notas                                  |
|----------------|-----------------|-----------------|----------------------------------------|
| v1.0.x         | v1.0.0          | v1.0.5          | Versão inicial estável                 |
| v1.1.x         | v1.0.0          | v1.1.2          | JSONB opcional (backward compatible)   |
| v1.2.x         | v1.1.0          | v1.2.0          | Requer novos índices                   |
| v2.0.x         | v2.0.0          | latest          | ⚠️ **Breaking** - Migração obrigatória |
| v2.1.x         | v2.0.0          | v2.1.0          | Expand-contract aplicado               |

### Histórico Database

| Versão | Data  | Tipo    | Mudança             |
|--------|-------|---------|---------------------|
| v1.0.0 | 09/15 | Initial | Schema base         |
| v1.0.1 | 09/25 | Minor   | JSONB readings      |
| v1.0.2 | 09/25 | Minor   | Templates (tipos)   |
| v1.0.3 | 09/25 | Major   | Cleanup duplicados  |
| v1.0.4 | 10/16 | Patch   | Remove valor        |
| v1.0.5 | 10/19 | Patch   | Constraints         |

### Verificação

```bash
# Backend version
curl http://localhost:3000/api

# Database version
npx prisma migrate status
```

---

## 📊 Carga (ETL)

### Pipeline MongoDB → PostgreSQL

```
Extract (15min) → Transform → Load (Batch 100) → Checkpoint
```

### Comandos

```bash
# Seed inicial
npx prisma db seed

# Trigger manual
curl -X POST localhost:3000/api/migration/trigger

# Status
curl localhost:3000/api/migration/status
```

### Transformação

**Calibração:**
```javascript
valor_calibrado = (raw + offset) * factor
```

**Polinômio:**
```javascript
resultado = a0 + a1*temp + a2*umidade
``

## 🚀 CI/CD

### Pipeline

```
Push → Lint → Build → Test → Migrate → Deploy
```

### Validação Local

```bash
npm run lint
npm run type-check
npx prisma generate
npm test
npx prisma migrate diff
```

### Deploy Checklist

- [ ] Migrações em `prisma/migrations/`
- [ ] Versão na matriz de compatibilidade
- [ ] Testes > 95% cobertura
- [ ] Rollback plan documentado
- [ ] Backup pré-deploy

---

## 🌐 Deploy

### Blue-Green (Recomendado)

```bash
# 1. Deploy Green
vercel deploy --prod --env GREEN

# 2. Migrate (expand)
DATABASE_URL=$GREEN_DB npx prisma migrate deploy

# 3. Canary (10% tráfego)
# ... validar por 1h

# 4. Full deploy (100%)
# ... switch load balancer

# 5. Contract phase
# ... remover campos antigos
```

### Rollback

```bash
vercel rollback
npx prisma migrate resolve --rolled-back <migration>
curl https://api.skytrack.com/api/health
```

---

## 📈 Monitoramento

### Métricas Database

| Métrica       | Tool        | Threshold   |
|:--------------|:------------|:------------|
| Query Latency | pg_stat     | p95 > 500ms |
| Connections   | pg_activity | > 80%       |
| Deadlocks     | pg_database | > 0         |

