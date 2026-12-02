# BANCO DE DADOS — PLUUPY

Este documento descreve o modelo lógico inicial. Não é um schema SQL definitivo. Tipos, nomes e restrições devem ser definidos após escolha do banco e revisão técnica.

## 1. Regras gerais

- Use identificadores únicos não previsíveis para recursos expostos.
- Registros de negócio devem ter `created_at` e `updated_at`.
- Registros importantes devem ter histórico/auditoria.
- Dados de restaurante devem estar associados a um `restaurant_id` ou tenant equivalente.
- Não confie no `restaurant_id` recebido do cliente sem autorização.
- Dinheiro deve usar centavos inteiros ou tipo decimal exato, nunca ponto flutuante.
- Datas devem ser armazenadas de forma consistente, preferencialmente UTC, e exibidas no fuso configurado.
- Não apague registros financeiros e pedidos sem política formal de retenção.

## 2. Entidades sugeridas

### restaurants
- id
- name
- slug único
- logo/image reference
- status da loja
- timezone
- dados públicos e de contato
- endereço operacional
- created_at / updated_at

### users
- id
- nome
- e-mail/identificador de login
- estado da conta
- dados de autenticação geridos com segurança

### restaurant_memberships
- id
- restaurant_id
- user_id
- role
- status
- created_at

### roles / permissions
- Papéis e permissões, se não forem definidos por enum/configuração.
- Permissões administrativas PLUUPY devem ser separadas das permissões de restaurante.

### store_hours
- restaurant_id
- dia da semana
- horário de abertura e fechamento
- exceções/feriados em estrutura separada, se necessário

### delivery_settings
- restaurant_id
- modalidade habilitada
- área atendida
- regras de taxa
- pedido mínimo
- observações e restrições

### categories
- id
- restaurant_id
- name
- display_order
- active

### products
- id
- restaurant_id
- category_id
- name
- description
- base_price_cents
- image reference
- active
- availability status
- display_order

### option_groups
- id
- restaurant_id
- product_id
- name
- required
- min_selections
- max_selections
- display_order

### option_values
- id
- restaurant_id
- option_group_id
- name
- price_delta_cents
- active
- display_order

### customers
- id
- restaurant_id, quando o cadastro for específico da loja
- nome e contato mínimos
- preferências/consentimentos quando aplicável

### customer_addresses
- id
- customer_id
- endereço estruturado
- referência e instruções de entrega

### orders
- id
- restaurant_id
- customer_id, se aplicável
- public_tracking_token_hash ou mecanismo equivalente
- status operacional
- payment_status
- fulfillment_type
- subtotal_cents
- delivery_fee_cents
- discount_cents
- total_cents
- snapshot dos dados necessários do comprador e endereço
- created_at / updated_at

### order_items
- id
- order_id
- product_id opcional como referência
- snapshot do nome, preço e quantidade
- observação
- total do item

### order_item_options
- id
- order_item_id
- snapshot do nome da opção e acréscimo de preço

### payments
- id
- restaurant_id
- order_id
- provider
- provider_payment_id
- amount_cents
- status
- expires_at
- confirmed_at
- idempotency_key
- dados mínimos de reconciliação

### payment_webhook_events
- id
- provider
- provider_event_id
- received_at
- processed_at
- processing_status
- payload armazenado de forma segura e minimizada
- resultado/erro

### subscriptions
- id
- restaurant_id
- plano/condição comercial aprovada
- status
- ciclo de cobrança
- datas relevantes
- referência do provedor

### audit_logs
- id
- actor_user_id
- actor_type
- restaurant_id quando aplicável
- action
- target_type / target_id
- timestamp
- metadados minimizados

### notifications
- id
- restaurant_id
- recipient reference
- channel
- template
- status
- attempts
- timestamps

## 3. Relacionamentos principais

- Um restaurante tem muitas categorias, produtos, membros, pedidos e configurações.
- Uma categoria pertence a um restaurante.
- Um produto pertence a um restaurante e, opcionalmente, a uma categoria.
- Um produto pode ter grupos de opções; cada grupo tem valores.
- Um pedido pertence a um restaurante e tem um ou mais itens.
- Um pedido pode ter um ou mais registros de pagamento conforme política de tentativas.
- Um item do pedido guarda snapshots das opções compradas.
- Usuários podem pertencer a mais de um restaurante apenas se essa capacidade for aprovada e implementada com seleção explícita de contexto.

## 4. Integridade e índices

- Índices para `restaurant_id`, status, data do pedido e slug.
- Restrição para slug público único.
- Chaves estrangeiras adequadas.
- Restrições para valores não negativos e quantidades válidas.
- Transações ao criar pedido e itens.
- Verificação de consistência entre tenant de pedido, produto e opções.
- Idempotência na criação de pedido e processamento de pagamento.

## 5. Privacidade e retenção

Coletar somente dados necessários para atender o pedido. Definir prazos de retenção, exclusão, anonimização, acesso e atendimento a solicitações de titulares. A política jurídica e operacional deve ser revisada antes de produção.

## 6. Pendências

- Banco e ORM.
- Estratégia de clientes: registro por restaurante ou identidade global com vínculos.
- Retenção de pedidos e logs.
- Regras de exclusão/anonimização.
- Modelo definitivo de assinatura.
- Modelo de endereço e geolocalização.
