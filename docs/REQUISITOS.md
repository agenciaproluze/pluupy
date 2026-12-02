# REQUISITOS DO PRODUTO — PLUUPY

Status: escopo inicial; itens marcados como pendentes exigem aprovação.

## 1. Objetivo do produto

Permitir que restaurantes tenham um canal próprio de pedidos online, com cardápio digital, carrinho, checkout, Pix e gestão dos pedidos. A PLUUPY fornece a tecnologia; o restaurante administra sua operação e suas entregas.

## 2. Perfis de usuário

### Consumidor
- Acessa loja pública sem precisar instalar aplicativo.
- Navega pelo cardápio.
- Monta pedido e informa dados necessários.
- Paga pelo meio habilitado.
- Consulta confirmação e andamento do pedido.

### Proprietário/gestor do restaurante
- Acessa somente os dados do seu restaurante.
- Gerencia loja, cardápio, pedidos, equipe e configurações autorizadas.

### Funcionário do restaurante
- Acessa apenas funções concedidas pelo proprietário.
- Pode, por exemplo, operar pedidos sem poder alterar cobrança ou usuários. Matriz final de permissões: PENDENTE DE APROVAÇÃO.

### Administrador PLUUPY
- Administra cadastro, implantação, suporte, cobrança e operação da plataforma.
- Acesso privilegiado deve ser restrito, autenticado e auditado.

## 3. Loja pública do restaurante

### Cabeçalho e identificação
- Nome e logotipo.
- Informações essenciais: endereço/região, horário, situação aberto/fechado.
- Tempo estimado somente se houver regra e dado confiável.
- Link compartilhável e QR Code.

### Cardápio
- Categorias ordenadas.
- Produtos ativos e disponíveis.
- Foto, nome, descrição e preço.
- Busca por nome.
- Indicação de indisponibilidade.
- Destaques ou produtos populares: opcional, sujeito à validação.

### Detalhe do produto
- Foto, nome, descrição e preço base.
- Opções obrigatórias e opcionais.
- Variações, tamanhos e adicionais.
- Limites mínimos e máximos de seleção.
- Preço atualizado conforme opções.
- Observação do consumidor.
- Quantidade.
- Botão claro para adicionar ao carrinho.

### Carrinho
- Lista de itens e escolhas.
- Alterar quantidade.
- Editar personalizações.
- Remover item.
- Subtotal e taxas aplicáveis.
- Total calculado no servidor no fechamento.
- Persistência temporária no dispositivo: comportamento a definir.

### Checkout
- Entrega ou retirada, se habilitadas.
- Dados de contato.
- Endereço e complemento quando for entrega.
- Validação de área atendida.
- Taxa e total apresentados antes da confirmação.
- Resumo final do pedido.
- Pagamento Pix, após integração aprovada.
- Não exigir criação de senha/conta por padrão.

### Confirmação e acompanhamento
- Número identificador do pedido.
- Estado real do pedido e do pagamento, sem confundir os dois.
- Instruções claras para pagamento pendente.
- Atualização do andamento por consulta segura ou atualização em tempo real.
- Canal de suporte do restaurante, se configurado.

## 4. Painel do restaurante

### Visão geral
- Pedidos novos e em andamento.
- Resumo de vendas por período.
- Alertas importantes.
- Situação da loja.
- Métricas só podem ser exibidas quando os dados estiverem corretos e definidos.

### Pedidos
- Lista com filtros por estado e período.
- Detalhe com itens, adicionais, observações, cliente, endereço e pagamento.
- Aceitar/rejeitar conforme política definida.
- Atualizar estados válidos.
- Histórico de alterações.
- Impressão ou visualização compacta: avaliar no MVP.
- Notificações de novos pedidos: canal e tecnologia PENDENTES.

### Cardápio
- Criar, editar, ordenar, ativar e desativar categorias.
- Criar, editar, ordenar, ativar e desativar produtos.
- Enviar, substituir e remover imagens.
- Definir preço e disponibilidade.
- Criar grupos de opções e adicionais.
- Configurar seleção obrigatória/opcional e limites.
- Validar que produtos publicados tenham dados mínimos.

### Configurações da loja
- Nome, logo, descrição e dados de contato.
- Endereço e área atendida.
- Horários de funcionamento e exceções.
- Entrega e retirada.
- Taxas, pedido mínimo e regras de área.
- Link público e QR Code.
- Status aberta/fechada e pausa temporária.

### Clientes e relatórios
- Histórico de pedidos e dados estritamente necessários.
- Exportação: PENDENTE DE APROVAÇÃO e avaliação de privacidade.
- Vendas, quantidade de pedidos e ticket médio, após definição de fórmulas.
- Filtros por período.

## 5. Painel administrativo PLUUPY

- Cadastro e edição de restaurantes.
- Status de onboarding e checklist de implantação.
- Gestão de usuários internos e permissões.
- Situação de assinatura e cobrança.
- Suporte e histórico de atendimento.
- Indicadores agregados.
- Auditoria de ações administrativas.
- Suspensão/reativação de loja com motivo e registro.
- Acesso excepcional a dados de restaurante deve ser limitado, justificado e auditado.

## 6. Regras de negócio essenciais

- Não há comissão PLUUPY por pedido.
- Implementação para o restaurante custa R$ 0,00.
- Cobrança da PLUUPY é por mensalidade fixa, conforme preço aprovado fora deste documento.
- Entrega é responsabilidade do restaurante.
- O preço final deve ser calculado no servidor.
- Pedido antigo mantém o preço e descrição da compra original.
- Um pedido pertence a um único restaurante.
- Dados de um restaurante nunca podem ser acessados por outro.
- Pagamento confirmado não significa automaticamente pedido entregue.
- Loja fechada deve impedir novos pedidos ou seguir regra explícita de agendamento, se aprovada.

## 7. Requisitos não funcionais

- Segurança por padrão.
- Isolamento multi-tenant testado.
- Interface responsiva.
- Boa performance em redes móveis.
- Acessibilidade básica: contraste, foco, labels, navegação por teclado e mensagens de erro claras.
- Logs sem dados sensíveis desnecessários.
- Backups e recuperação testados.
- Monitoramento de erros.
- Código documentado e testável.
- Privacidade e conformidade legal revisadas antes da produção.

## 8. Fora do escopo inicial, salvo aprovação

- Aplicativo nativo para iOS/Android.
- Frota própria de entregadores.
- Marketplace público que reúna restaurantes.
- Programa complexo de pontos/cashback.
- Integração com todos os marketplaces.
- Automação de marketing avançada.
- Multi-cidade operacional antes do piloto local.
- Inteligência artificial que altere preços, pedidos ou cardápios sem aprovação humana.

## 9. Critérios de aceite do MVP

O MVP só pode ser considerado pronto para piloto quando:
- Um restaurante consegue entrar no painel e configurar sua loja.
- Consegue cadastrar categorias, produtos, preços e adicionais.
- Consumidor acessa a loja por link em celular.
- Consumidor monta e envia um pedido válido.
- Valores são recalculados e validados no servidor.
- Restaurante recebe e atualiza o pedido.
- Fluxo Pix foi testado com provedor real em sandbox e webhook validado.
- Não é possível acessar dados de outro restaurante.
- Fluxos de erro, loja fechada, item indisponível e pagamento pendente foram testados.
- Existe processo de suporte e recuperação operacional.

## 10. Pendências de produto

- Política exata de cancelamento e reembolso.
- Regras de pedido agendado.
- Regras para pedido sem pagamento ou Pix expirado.
- Estados finais do pedido e prazos de cada estado.
- Política de dados e retenção.
- Regras de gorjeta, descontos e cupons, se haverá.
- Notificações: canais e preferências.
- Regras finais de permissões da equipe.
