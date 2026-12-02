# PLUUPY — Documento central
Versão 1.1 | Português | Especificação, não prova de implementação.

## Produto
PLUUPY é um SaaS para restaurantes e pequenos negócios de alimentação venderem por loja digital própria, acessível por link ou QR Code. O consumidor consulta cardápio, personaliza, monta pedido, informa dados e paga pelo meio habilitado. O restaurante opera pedidos e loja em painel próprio. A equipe PLUUPY usa painel administrativo separado.

## Regras comerciais imutáveis
- Mensalidade fixa.
- Zero comissão PLUUPY por pedido.
- Implantação do restaurante: R$ 0,00.
- Entrega é responsabilidade do restaurante.
- Cada restaurante tem sua própria loja digital.
- Marketplaces podem ser usados para aquisição; loja PLUUPY atende clientes diretos.
- Não inventar nem alterar preços, planos, taxas ou condições comerciais.

## Três ambientes
1. Consumidor: loja, cardápio, busca, produto, opções, adicionais, carrinho, entrega/retirada, checkout, pagamento, confirmação e acompanhamento.
2. Restaurante: pedidos, status, cardápio, categorias, produtos, horários, entrega, configurações, clientes e relatórios essenciais.
3. PLUUPY: restaurantes, onboarding, assinaturas, cobrança, suporte, equipe, permissões, indicadores e auditoria.

## Visual aprovado
Amarelo principal, branco/off-white, preto/cinza. Estilo clean, minimalista, refinado e prático. Usar logo oficial. Não redesenhar marca nem alterar telas aprovadas sem autorização. Códigos exatos e tipografia ainda precisam ser confirmados.

## Regras técnicas
- SaaS multi-tenant: isolamento no servidor e banco, nunca só na interface.
- Aplicação modular simples; evitar microserviços prematuros.
- Regras críticas e preços calculados no servidor.
- Dinheiro em centavos inteiros ou decimal exato.
- Pedido e pagamento têm estados separados.
- Salvar snapshots de itens, opções e preços no pedido.
- Pix confirmado apenas por evento do provedor validado.
- Segredos fora do código e frontend.
- Ações sensíveis respeitam permissões e geram auditoria.

## Desenvolvimento
Inspecione código e telas antes de alterar. Preserve o que funciona. Altere apenas o escopo solicitado. Não remova funções nem invente integrações. Não faça migração destrutiva, produção ou cobrança real sem aprovação. Não declare pronto sem evidência de teste.
