# Arquitetura
Proposta lógica; stack e fornecedores pendentes. Começar com aplicação modular, separar interface/regras/dados, validar no servidor, isolar tenant em todas as consultas e escritas, integrar serviços externos por adaptadores e tornar operações críticas idempotentes.
Módulos: autenticação, usuários/permissões, restaurantes, catálogo, loja pública, carrinho/preços, checkout, pedidos, pagamentos, entrega, assinaturas, notificações, relatórios, administração e auditoria.
Ambientes separados: desenvolvimento com dados fictícios, staging com sandbox e produção com credenciais reais.
Tenant deve vir da sessão autorizada ou slug público validado; nunca confiar em `restaurant_id` do navegador. Verificar tenant de pedido, produto, opção e pagamento. Rotas conceituais: `/loja/{slug}`, `/loja/{slug}/checkout`, `/pedido/{token}`, `/painel`, `/admin`.
Definir stack, banco/ORM, hospedagem, autenticação, Pix, armazenamento, e-mail, filas, tempo real e monitoramento antes de implementar os módulos dependentes.
