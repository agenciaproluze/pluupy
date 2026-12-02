# ARQUITETURA — PLUUPY

Status: proposta de arquitetura lógica. Stack e fornecedores: PENDENTES DE APROVAÇÃO.

## 1. Objetivo

Construir um SaaS multi-tenant confiável, simples de operar e econômico no início. A arquitetura deve permitir evolução sem complexidade prematura.

## 2. Princípios

- Começar com aplicação modular, não com microserviços sem necessidade.
- Separar interface, regras de negócio e acesso a dados.
- Centralizar regras críticas no servidor.
- Isolar dados por restaurante em todas as consultas e operações.
- Usar contratos tipados e validação de entrada.
- Integrar serviços externos por módulos/adaptadores.
- Tornar tarefas críticas idempotentes.
- Registrar eventos relevantes e falhas.

## 3. Ambientes

- Desenvolvimento: uso local, dados fictícios.
- Staging/homologação: integração com sandbox e dados de teste.
- Produção: dados reais e credenciais reais, com acesso restrito.

Cada ambiente deve ter configuração e segredos próprios. Nunca copiar dados pessoais reais para desenvolvimento sem autorização e proteção adequada.

## 4. Blocos lógicos

1. Identidade e autenticação.
2. Gestão de usuários e permissões.
3. Gestão de restaurantes/tenants.
4. Catálogo: categorias, produtos, imagens e opções.
5. Loja pública.
6. Carrinho e cálculo de preço.
7. Checkout.
8. Pedidos e fluxo operacional.
9. Pagamentos.
10. Entrega e retirada.
11. Assinaturas PLUUPY.
12. Notificações.
13. Relatórios.
14. Administração interna.
15. Auditoria e observabilidade.

## 5. Multi-tenancy

Toda entidade pertencente a um restaurante deve ter identificador de tenant, diretamente ou por relacionamento seguro.

Regras:
- O tenant não pode ser aceito cegamente de um campo enviado pelo navegador.
- O servidor deve derivar o tenant do contexto autenticado ou resolver a loja pública por slug/domínio validado.
- Toda consulta deve aplicar escopo do tenant.
- Operações de escrita devem validar que todos os registros relacionados pertencem ao mesmo tenant.
- Chaves únicas devem considerar tenant quando apropriado.
- Testes automatizados devem tentar leitura, edição, exclusão e associação cruzada entre tenants.
- Painel administrativo global deve usar permissões separadas e auditoria.

## 6. Interfaces e rotas conceituais

Rotas ilustrativas, não contrato definitivo:
- `/loja/{slug}` — loja pública.
- `/loja/{slug}/produto/{produto}` — detalhe de produto.
- `/loja/{slug}/checkout` — checkout.
- `/pedido/{token-publico}` — acompanhamento seguro.
- `/painel` — painel do restaurante.
- `/admin` — administração PLUUPY.

Tokens públicos de pedido devem ser imprevisíveis e não expor IDs sequenciais ou dados privados.

## 7. Integrações

Criar adaptadores para:
- Provedor Pix/pagamento.
- E-mail transacional.
- Mensageria/WhatsApp, se aprovado.
- Armazenamento de imagens.
- Monitoramento de erros.

Não acoplar regras do produto diretamente a um fornecedor. Registrar fornecedor escolhido, limites, custos, webhooks e plano de contingência em documento próprio.

## 8. Processamento assíncrono

Avaliar fila para:
- Envio de notificações.
- Processamento de webhooks.
- Geração de relatórios pesados.
- Rotinas de assinatura.
- Retentativas de tarefas temporárias.

A escolha de tecnologia depende do volume, custo e stack aprovados.

## 9. Observabilidade

- Logs estruturados.
- Identificador de correlação por requisição.
- Métricas de erros e latência.
- Alertas de falha em pagamentos e webhooks.
- Monitoramento de disponibilidade.
- Não registrar tokens, senhas, dados completos de cartão ou informações sensíveis desnecessárias.

## 10. Backup e recuperação

Definir frequência, retenção, criptografia, responsáveis e procedimento de restauração. Testar restauração periodicamente. Política exata: PENDENTE DE APROVAÇÃO.

## 11. Decisões técnicas pendentes

- Linguagem e framework frontend/backend.
- Banco de dados.
- Hospedagem e região.
- Serviço de autenticação.
- Provedor Pix e modelo de recebimento.
- Armazenamento de imagens.
- Serviço de e-mail.
- Atualização de pedidos em tempo real ou consulta periódica.
- Estratégia de fila.
- Monitoramento e backup.
