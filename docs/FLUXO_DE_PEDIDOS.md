# Fluxo de pedidos
Proposta para aprovação; estados finais não estão aprovados. Pedido e pagamento são máquinas de estado independentes.
Estados operacionais sugeridos: `awaiting_payment`, `received`, `accepted`, `preparing`, `ready`, `out_for_delivery`, `completed`, `rejected`, `cancelled`.
Fluxo possível: checkout válido cria pedido; pagamento pendente aguarda; pagamento confirmado libera conforme regra; restaurante aceita; prepara; marca pronto; retirada conclui ou entrega passa por saiu para entrega e concluído. Rejeição/cancelamento exige motivo e tratamento financeiro.
Toda transição deve ser validada no servidor, por tenant e permissão, e gravar status anterior/novo, ator, data e motivo. Impedir transição inválida/repetida e não apagar histórico. Notificação não pode reverter pedido.
Pendências: pagamento antes/depois da aceitação, rejeição após pagamento, quem cancela, reembolso, agendamento, prazos e notificações.
