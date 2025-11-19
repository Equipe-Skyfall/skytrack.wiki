# Sistema de Parser e Armazenamento — Skytrack

## 📋 Visão Geral

O Skytrack processa dados em duas etapas: **dados brutos** (MongoDB) e **dados processados** (PostgreSQL). Este fluxo garante preservação dos originais e estruturação para consultas eficientes.

## 🔄 Fluxo de Processamento

### 1. Dados Brutos (MongoDB)
```json
{
  "_id": "68c847817fbcf00af9215e9",
  "uuid": "DC:A6:32:B1:F4:85",
  "unixtime": 1726274300,
  "chuva": 3.8
}
```

### 2. Configuração de Parâmetros
| Campo | Valor | Função |
|-------|--------|--------|
| **polinomio** | a0 + a1*chuva | Fórmula de conversão |
| **coeficiente** | ["100","10"] | Valores [a0, a1] |
| **leitura** | {"chuva":{"factor":1,"offset":0}} | Config do sensor |

**Cálculo**: `100 + 10 * 3.8 = 138`

### 3. Dados Processados (PostgreSQL)
| Campo | Valor | Descrição |
|-------|--------|-----------|
| **mac_estacao** | DC:A6:32:B1:F4:85 | ID da estação |
| **uuid_estacao** | 6de4b915-3c56-4323-aa0e-cc58ef36006d | UUID interno |
| **valor** | {"chuva":138} | Valor final convertido |

## 🛠️ Componentes

### **MongoDB** (Raw Data)
- Ingestão rápida sem validação
- Backup para reprocessamento
- Esquema flexível para diferentes sensores

### **Processador**
- Aplica fórmulas matemáticas
- Converte unidades e valida limites
- Associa dados às estações

### **PostgreSQL** (Structured Data)
- Consultas SQL eficientes
- Integridade referencial
- Performance otimizada

## 🎯 Vantagens

- **Resiliência**: Dados originais preservados
- **Flexibilidade**: Novos sensores sem código
- **Performance**: Bases otimizadas para cada uso
- **Auditoria**: Rastreabilidade completa

## 🔧 Adição de Novos Sensores

1. Criar entrada em `Tipo_Parametro`
2. Definir fórmula de conversão
3. Associar à estação via `Config_Parametros`
4. Sistema processa automaticamente

**Exemplo**:
```json
{
  "sensor": "pressao",
  "formula": "x / 10 + 1013.25",
  "unidade": "hPa"
}
```