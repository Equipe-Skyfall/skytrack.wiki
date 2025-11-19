# Modelo de Dados — Skytrack

## Diagrama Entidade-Relacionamento

<img src="https://github.com/Equipe-Skyfall/skytrack/blob/main/dev-docs/Modelagem%20de%20dados.png" alt="Modelo de Entidade-Relacionamento do Skytrack" />

## Entidades Principais

### Estacao
Representa as estações meteorológicas físicas instaladas em campo. Armazena informações de localização (latitude, longitude), identificação (nome, MAC address), descrição e status operacional.

### LeituraSensor  
Registra todas as medições brutas coletadas pelos sensores das estações. Cada leitura contém timestamp, valor bruto e referência à estação que a gerou.

### Tipo_Parametro
Define os tipos de medições disponíveis (temperatura, umidade, pressão, etc.) com suas configurações como nome, unidade de medida, fator de conversão e limites mínimo/máximo.

### Usuario
Gerencia os usuários do sistema com credenciais de acesso (nome, email, senha) para autenticação e autorização.

## Entidades de Configuração e Controle

### Config_Parametros
Configura parâmetros específicos por estação, definindo tipos de parâmetros disponíveis e seus limites operacionais para cada estação.

### Tipo_Alerta
Define os tipos de alertas meteorológicos disponíveis no sistema, suas descrições, níveis de gravidade e condições padrão para ativação.

### AlertasRegistrados
Histórico de todos os alertas disparados pelo sistema, incluindo estação origem, tipo de alerta, timestamp da ocorrência, valor que disparou o alerta e status de resolução.

### Leitura_Detalhe
Tabela de processamento que transforma leituras brutas em dados estruturados, associando cada leitura a seu respectivo tipo de parâmetro com valor já convertido e processado.

## Entidades de Sistema

### Migracao
Controle de versões e migrações do banco de dados, mantendo histórico de alterações de schema, com timestamps de execução e controle de sincronização.

## Relacionamentos Principais

- **Estacao** → **LeituraSensor**: Uma estação pode gerar múltiplas leituras (1:N)
- **Estacao** → **Config_Parametros**: Uma estação pode ter múltiplos parâmetros configurados (1:N)
- **Tipo_Parametro** → **Config_Parametros**: Um tipo pode ser usado em várias estações (1:N)
- **LeituraSensor** → **Leitura_Detalhe**: Uma leitura pode gerar múltiplos detalhes processados (1:N)
- **Tipo_Parametro** → **Leitura_Detalhe**: Um tipo pode estar em várias leituras processadas (1:N)
- **Tipo_Alerta** → **AlertasRegistrados**: Um tipo pode gerar múltiplos alertas (1:N)
- **Estacao** → **AlertasRegistrados**: Uma estação pode ter vários alertas registrados (1:N)
- **LeituraSensor** → **AlertasRegistrados**: Uma leitura pode disparar múltiplos alertas (1:N)

## Fluxo de Dados

### Processamento de Leituras
1. **LeituraSensor** recebe dados brutos das estações
2. **Leitura_Detalhe** processa e converte valores usando **Tipo_Parametro**
3. **Config_Parametros** define quais parâmetros são válidos para cada estação
4. **AlertasRegistrados** é populado quando valores excedem limites definidos em **Tipo_Alerta**