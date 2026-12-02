# TESTES E CRITÉRIOS DE QUALIDADE — PLUUPY

## 1. Regra geral

Nenhuma funcionalidade deve ser declarada concluída sem evidência de teste. Registrar o que foi testado, resultado, ambiente e limitações.

## 2. Tipos de teste

- Unitário: funções e regras isoladas.
- Integração: banco, serviços e módulos.
- API: validação, autorização e respostas.
- Ponta a ponta: jornada completa do usuário.
- Segurança: isolamento, permissões e abuso.
- Visual/responsivo: celular, tablet e desktop.
- Acessibilidade: teclado, foco, labels e contraste.
- Performance: carregamento e operações críticas.

## 3. Casos prioritários

### Loja e cardápio
- Loja aberta e fechada.
- Categoria sem produtos.
- Produto indisponível.
- Produto com e sem opções.
- Opção obrigatória não selecionada.
- Limite mínimo/máximo de adicionais.
- Busca sem resultado.
- Imagem ausente ou inválida.

### Carrinho e checkout
- Adicionar, alterar e remover item.
- Alterar preço do produto após adicionar ao carrinho.
- Recalcular total no servidor.
- Quantidade inválida.
- Endereço fora da área.
- Entrega desativada.
- Retirada desativada.
- Duplo clique para enviar pedido.
- Perda de conexão durante envio.

### Pedidos
- Pedido criado uma única vez.
- Pedido associado ao restaurante correto.
- Transições válidas e inválidas.
- Pedido cancelado.
- Histórico de status.
- Restaurante fechado durante o checkout.

### Pix
- Cobrança criada.
- QR Code/código apresentado.
- Pagamento pendente.
- Pagamento confirmado.
- Pagamento expirado.
- Webhook inválido.
- Webhook duplicado.
- Valor divergente.
- Provedor indisponível.
- Reprocessamento idempotente.

### Multi-tenant
- Testar leitura, criação, edição e exclusão cruzadas entre dois restaurantes.
- Testar IDs manipulados.
- Testar APIs e páginas privadas.
- Testar usuário removido de uma equipe.
- Testar acesso administrativo com e sem permissão.

### Responsividade
- Celular pequeno.
- Celular comum.
- Tablet.
- Desktop.
- Teclado virtual aberto.
- Orientação retrato e paisagem quando relevante.

## 4. Critérios de aceite por tarefa

Toda tarefa deve declarar:
- O comportamento esperado.
- Cenários positivos.
- Cenários negativos.
- Permissões necessárias.
- Testes executados.
- Evidência ou resultado.
- Pendências conhecidas.

## 5. Bloqueadores de lançamento

Não lançar se houver:
- Vazamento entre restaurantes.
- Confirmação insegura de pagamento.
- Cálculo de preço confiado ao frontend.
- Pedido duplicado sem controle.
- Falha grave de autenticação/autorização.
- Perda de pedidos sem recuperação.
- Fluxo principal quebrado em celular.
- Falta de backup/recuperação definida.
