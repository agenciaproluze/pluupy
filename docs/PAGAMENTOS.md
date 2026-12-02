# Pagamentos e Pix
Provedor, contrato e modelo de recebimento pendentes. Nunca inventar credenciais; nunca expor segredo no frontend; servidor é fonte da verdade; pedido e pagamento separados.
Decidir provedor, recebimento por restaurante ou outro modelo autorizado, cadastro de recebedor, taxas, expiração, cancelamento, estorno, conciliação e suporte a divergências.
Fluxo: servidor recalcula total → cria pedido → solicita cobrança idempotente → apresenta QR/código → provedor envia evento → servidor valida autenticidade, valor, moeda, referência e recebedor → processa uma vez → atualiza pagamento → atualiza pedido conforme regras → notifica.
Estados possíveis: pending, paid, failed, expired, cancelled, refunded, partially_refunded. Mapear com o provedor.
Testar webhook inválido/duplicado, valor divergente, evento tardio, timeout, provedor indisponível e associação cruzada. Não liberar produção antes de sandbox, conciliação, suporte e revisão de segurança.
