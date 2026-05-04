# Database Model - Sistema Fila Careli

## Objetivo

Estruturar o banco de dados para gerenciar a fila e o circuito de atendimento de clientes em eventos.

## Entidades principais

### Events
Eventos de lançamento

### Profiles
Usuários do sistema

### Event Users
Relação entre usuários e eventos

### Stages
Etapas do atendimento (reserva, negociação, etc.)

### Service Points
Mesas/guichês de atendimento

### Customers
Clientes do evento

### Queue
Fila de atendimento

### Queue History
Histórico de movimentações da fila (CRÍTICO)
## Queue (Fila)

Representa o estado atual do cliente dentro do fluxo de atendimento.

Campos sugeridos:

- id (uuid)
- event_id (uuid)
- customer_id (uuid)
- current_stage_id (uuid)
- current_service_point_id (uuid, nullable)
- status (enum)
- position (int)
- priority (int)
- is_active (boolean)
- created_at (timestamp)
- updated_at (timestamp)

Regras:

- Um cliente só pode ter um registro ativo na fila por evento
- position define a ordem na fila
- status representa o estado atual (aguardando, chamado, em atendimento, etc.)
## Queue History (Histórico da Fila)

Registra TODAS as movimentações da fila.

Campos sugeridos:

- id (uuid)
- queue_id (uuid)
- event_id (uuid)
- customer_id (uuid)
- from_stage_id (uuid, nullable)
- to_stage_id (uuid, nullable)
- from_status (enum)
- to_status (enum)
- service_point_id (uuid, nullable)
- user_id (uuid)
- action (text)
- metadata (jsonb)
- created_at (timestamp)

Exemplos de action:

- "CREATED"
- "CALLED"
- "STARTED_SERVICE"
- "FINISHED_STAGE"
- "TRANSFERRED"
- "MARKED_ABSENT"
- "RETURNED"
- "CANCELLED"

Regras:

- TODA mudança na tabela queue deve gerar um registro aqui
- Nunca deletar dados dessa tabela
- Usar para métricas e auditoria