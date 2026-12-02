# Requisitos do produto
Consumidor acessa sem instalar app; navega por loja, categorias e produtos; escolhe variações/adicionais; informa observações; edita carrinho; escolhe entrega/retirada disponível; informa contato/endereço; vê taxas e total; paga pelo meio habilitado; acompanha pedido por token seguro.
Restaurante administra pedidos, cardápio, disponibilidade, imagens, preços, opções, horários, entrega/retirada, dados da loja e relatórios.
Admin PLUUPY administra restaurantes, onboarding, assinaturas, cobrança, suporte, equipe, indicadores e auditoria.
Regras: zero comissão, implantação R$0, mensalidade fixa, entrega do restaurante, pedido vinculado a um restaurante, isolamento entre tenants, total recalculado no servidor, snapshots preservam compra antiga.
Não exigir conta do consumidor por padrão. Não lançar com vazamento entre tenants, pagamento inseguro ou fluxo principal quebrado.
Fora do MVP sem aprovação: apps nativos, frota própria, marketplace agregador, fidelidade complexa, automação avançada.
Pendências: cancelamentos, agendamento, cupons, gorjetas, estados finais, notificações, permissões e retenção.
