# Modelo de Dados — Skytrack

## Diagrama Entidade-Relacionamento

<img src="https://github.com/Equipe-Skyfall/skytrack/blob/main/dev-docs/Modelo-Entidade-Relacionamento.png" alt="Modelo de Entidade-Relacionamento do Skytrack" />

## Entidades Principais

### Estação
Representa as estações meteorológicas físicas instaladas em campo. Armazena informações de localização, identificação e status operacional.

### LeituraSensor  
Registra todas as medições coletadas pelos sensores das estações. Cada leitura é timestampada e vinculada a uma estação específica.

### Parâmetros
Define os tipos de medições disponíveis (temperatura, umidade, pressão, etc.) e suas configurações como unidade de medida e limites.

### Usuário
Gerencia os usuários do sistema com diferentes perfis de acesso (administrador, operador).

## Entidades de Controle

### Tipo_Alerta
Configura os diferentes tipos de alertas meteorológicos e suas regras de ativação baseadas em thresholds dos parâmetros.

### AlertasRegistrados
Histórico de todos os alertas disparados pelo sistema, incluindo data/hora e status de resolução.

### Status_Estação
Enumeração dos possíveis status operacionais das estações (Ativo/Inativo).

### Migração
Controle de versões e migrações do banco de dados para manutenção do schema.

## Relacionamentos Principais

- **Estação** → **LeituraSensor**: Uma estação pode ter múltiplas leituras (1:N)
- **Parâmetros** → **LeituraSensor**: Um parâmetro pode estar em várias leituras (1:N)  
- **Tipo_Alerta** → **AlertasRegistrados**: Um tipo de alerta pode gerar múltiplos registros (1:N)
- **Estação** → **AlertasRegistrados**: Uma estação pode ter vários alertas registrados (1:N)
- **LeituraSensor** → **Leitura_Parâmetro**: Tabela associativa para relacionar leituras com seus parâmetros (N:N)

## Tabelas de Ligação

### Leitura_Parâmetro
Conecta leituras específicas aos parâmetros medidos, permitindo que uma leitura contenha múltiplos parâmetros simultaneamente (temperatura + umidade + pressão, etc.).