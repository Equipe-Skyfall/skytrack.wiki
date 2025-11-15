# Testes de Integração

## 1. O que é?
Teste de integração valida se as partes do sistema funcionam juntas:
- **Frontend (React + TypeScript)** → exibe os dados
- **Backend (NestJS + Prisma)** → processa e salva
- **Banco de Dados (PostgreSQL)** → armazena

Diferente de teste unitário (testa função isolada com mock), o teste de integração usa **dados reais** e testa o **fluxo completo**.

---

## 2. Quem cria?
- Qualquer pessoa do time que está trabalhando na task
- Ou alguém com mais experiência em testes
- Sempre baseado nos **critérios de aceitação** da feature

**Exemplo:** _"deve criar um alerta com nome, tipo e estação"_

---

## 3. Quando criar?
- Durante ou logo após terminar a funcionalidade
- **Obrigatório** para passar da `dev` para `test`

---

## 4. Fluxo de desenvolvimento

### Passo a passo:
1. Desenvolvedor cria o teste com **dados mockados** em sua branch da task
2. Faz PR da task → `dev` → CI passa (mock evita erro)
3. Após terminar a funcionalidade → volta na branch da task
4. **Remove os dados mockados** → atualiza para usar **dados reais**
5. Faz push → atualiza o PR da `dev` → `test`
6. Alguém do time aprova → merge na `test` → CI roda com integração real

### Resumo:
- Branch `dev` → aceita arquivos mockados
- Branch `test` → só aceita arquivos reais

### Branches:
- `feat/SS-123` → trabalho individual
- `dev` → aceita **testes com mock** (teste unitário)
- `test` → só aceita **testes sem mock** (teste de integração)
- `main` → produção

**Todas as branches `dev`, `test` e `main` são protegidas** (precisa aprovação para merge).

---

## 5. O que o CI/CD faz?

### Backend (`skytrack-back`):
```bash
npm run lint          # verifica padrão de código
npm run typecheck     # verifica tipos TypeScript
npm test              # roda os testes
npm run build         # compila o projeto
```

### Frontend (`skytrack-front`):
```bash
npm run lint          # verifica padrão de código
npm run typecheck     # verifica tipos TypeScript
npm test              # roda os testes
npm run build         # compila o projeto
```

### Quando roda?
- Todo **PR** para `main`, `dev` ou `test`
- Todo **push** direto na `main`

---

## 6. Se der erro no CI

1. GitHub Actions mostra qual comando quebrou
2. A pessoa responsável pela task corrige
3. Faz novo push
4. CI roda de novo
5. **Só mergeia se passar 100%**

---

## 7. Por que fazemos?

✅ Garante que front → back → banco funcionem juntos  
✅ Pega bugs que teste unitário não vê  
✅ Dá segurança para mudar código depois  
✅ CI bloqueia código quebrado automaticamente  

---

## 8. Exemplo prático - Backend (Integração REAL)

Mesmo arquivo de teste, mas **sem mock**. Testa criando uma **estação** e verifica se salvou no **PostgreSQL**:

```typescript
// tests/unit/stationController.test.ts
import { Test, TestingModule } from '@nestjs/testing';
import { INestApplication } from '@nestjs/common';
import * as request from 'supertest';
import { AppModule } from '../../src/app.module';
import { PrismaService } from '../../src/prisma/prisma.service';

describe('POST /api/stations - Criar Estação', () => {
  let app: INestApplication;
  let prisma: PrismaService;

  beforeAll(async () => {
    const module: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = module.createNestApplication();
    prisma = app.get(PrismaService);
    await app.init();
    
    // Limpa o banco antes do teste
    await prisma.station.deleteMany();
  });

  afterAll(async () => {
    await prisma.station.deleteMany();
    await app.close();
  });

  it('deve criar estação e salvar no PostgreSQL', async () => {
    const dto = {
      name: 'Estação Teste',
      macAddress: 'AA:BB:CC:DD:EE:FF',
      latitude: -23.5505,
      longitude: -46.6333,
      status: 'ACTIVE',
    };

    // Faz requisição HTTP real
    const response = await request(app.getHttpServer())
      .post('/api/stations')
      .send(dto)
      .expect(201);

    // Verifica resposta
    expect(response.body.name).toBe('Estação Teste');
    expect(response.body).toHaveProperty('id');

    // Verifica se salvou no banco PostgreSQL
    const saved = await prisma.station.findUnique({
      where: { id: response.body.id },
    });
    
    expect(saved).not.toBeNull();
    expect(saved?.macAddress).toBe('AA:BB:CC:DD:EE:FF');
  });
});
```

**O que esse teste faz:**
- ✅ Usa aplicação NestJS completa (não é mock)
- ✅ Faz requisição HTTP real para `/api/stations`
- ✅ Salva no banco PostgreSQL de verdade
- ✅ Verifica se os dados estão corretos no banco

---

## 9. Resumo

| Item | Descrição |
|------|-----------|
| **O que testar** | Fluxos críticos (alertas, estações, sensores) |
| **Quando** | Durante/após desenvolvimento da feature |
| **Onde rodar** | Localmente (`npm test`) + CI (automático) |
| **Banco** | PostgreSQL real (não mock) |
| **Aprovação** | CI passa + code review do time |
