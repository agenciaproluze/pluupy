# API e integrações
Contrato conceitual, não rotas implementadas. Cada operação deve especificar método, rota, autenticação, papel, tenant, entrada, validações, resposta, erros, idempotência e auditoria.
Domínios: loja pública, catálogo, carrinho/checkout, pedidos, configurações, administração e webhooks. Não criar endpoint sem inspecionar convenções do código.
Pix: adaptador isolado, segredos no servidor, webhook autenticado, conferir valor/recebedor/referência e deduplicar evento. Assinatura PLUUPY é separada do pagamento do pedido. E-mail/WhatsApp só após aprovação; falha de notificação não pode apagar pedido. Uploads validados e seguros.
Definir padrão de erros para validação, não autenticado, sem permissão, inexistente, conflito, limite e falha externa. Pendências: framework, versão, autenticação, provedores, limites e tempo real.
