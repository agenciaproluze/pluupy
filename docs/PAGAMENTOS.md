# PAGAMENTOS E PIX — PLUUPY

Status: especificação de segurança. Provedor, contrato e modelo de recebimento: PENDENTES DE APROVAÇÃO.

## 1. Princípios

- Não inventar integração, credencial ou conta bancária.
- Não armazenar credenciais no frontend.
- Não confirmar pagamento com base em mensagem do navegador.
- O servidor é a fonte de verdade do estado do pagamento.
- Cada pagamento deve estar vinculado a um pedido e restaurante corretos.
- Valores devem ser conferidos no servidor antes de criar a cobrança.

## 2. Decisões necessárias antes da implementação

1. Qual provedor será utilizado?
2. O Pix será recebido diretamente por cada restaurante ou por outro modelo autorizado?
3. Como serão feitos cadastro e validação dos recebedores?
4. Quais taxas do provedor existem e quem as paga?
5. Como serão tratados estorno, cancelamento e conciliação?
6. Qual será o prazo de expiração do Pix?
7. Como o suporte identificará pagamentos não conciliados?

Essas decisões podem ter implicações contratuais, fiscais e regulatórias. Validar com o provedor e profissionais competentes.

## 3. Fluxo esperado

1. Consumidor confirma o pedido.
2. Servidor recalcula produtos, opções, taxas e total.
3. Servidor cria pedido com estado apropriado.
4. Servidor solicita cobrança ao provedor usando chave de idempotência.
5. Sistema apresenta QR Code/código Pix retornado pelo provedor.
6. Consumidor paga no aplicativo bancário.
7. Provedor envia evento de confirmação.
8. Servidor valida autenticidade do webhook.
9. Servidor verifica referência, valor, moeda, recebedor e estado.
10. Evento é processado uma única vez.
11. Pagamento é marcado como confirmado.
12. Pedido segue o fluxo operacional definido.
13. Consumidor e restaurante recebem atualização.

## 4. Estados de pagamento

Estados possíveis a mapear com o provedor:
- `pending`
- `paid`
- `failed`
- `expired`
- `cancelled`
- `refunded`
- `partially_refunded`, se aplicável

Não confundir estado de pagamento com estado operacional do pedido.

## 5. Webhooks

- Validar assinatura ou mecanismo de autenticação oficial.
- Rejeitar eventos inválidos.
- Registrar identificador único do evento.
- Ser idempotente: evento repetido não pode duplicar efeito.
- Não confiar apenas na ordem de chegada.
- Consultar o provedor quando houver inconsistência.
- Responder dentro do prazo exigido e processar tarefas pesadas de forma assíncrona.
- Monitorar falhas e permitir reprocessamento seguro.

## 6. Segurança e testes

Testar:
- Webhook inválido.
- Evento repetido.
- Valor divergente.
- Pedido inexistente.
- Pagamento expirado.
- Pagamento confirmado após expiração local.
- Pedido cancelado.
- Indisponibilidade do provedor.
- Timeout na criação de cobrança.
- Duplo clique no checkout.
- Tentativa de associar pagamento a outro restaurante.

## 7. Conciliação e suporte

Criar visão administrativa de pagamentos com referência do provedor, valor, status, pedido e datas. Restringir dados financeiros a usuários autorizados. Registrar ajustes manuais com motivo, autor e trilha de auditoria.

## 8. Produção

Não liberar pagamento real antes de:
- Contrato e configuração do provedor aprovados.
- Webhooks testados.
- Fluxos de falha testados.
- Conciliação definida.
- Procedimento de suporte pronto.
- Revisão de segurança concluída.
