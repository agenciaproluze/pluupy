# IMPLANTAÇÃO E OPERAÇÃO — PLUUPY

Status: plano inicial. Provedores e valores: PENDENTES DE APROVAÇÃO.

## 1. Ambientes

### Desenvolvimento
- Uso local.
- Dados fictícios.
- Serviços em sandbox.
- Segredos locais fora do repositório.

### Staging
- Ambiente semelhante à produção.
- Domínio de teste.
- Banco separado.
- Integrações sandbox.
- Testes completos antes de publicar.

### Produção
- Domínio oficial.
- Credenciais reais.
- Monitoramento ativo.
- Backup configurado.
- Acesso restrito.
- Processo de rollback definido.

## 2. Domínios e lojas

Definir:
- Domínio principal PLUUPY.
- Formato dos links das lojas.
- Estratégia de subdomínio ou caminho por slug.
- Certificados HTTPS.
- Regras para slug reservado e alteração de slug.
- Redirecionamento de links antigos, se aplicável.

Decisão final: PENDENTE DE APROVAÇÃO.

## 3. Publicação

Antes de cada publicação:
1. Revisar alterações.
2. Executar testes automatizados.
3. Revisar migrações.
4. Fazer backup quando aplicável.
5. Publicar em staging.
6. Executar testes de fumaça.
7. Aprovar publicação.
8. Publicar em produção.
9. Monitorar erros e métricas.
10. Ter plano de rollback.

## 4. Migrações de banco

- Versionar migrações.
- Testar em cópia de staging.
- Evitar operações destrutivas.
- Planejar compatibilidade entre versões.
- Fazer backup antes de migrações críticas.
- Documentar reversão ou estratégia de correção.

## 5. Operação e suporte

Criar procedimento para:
- Restaurante não consegue entrar.
- Loja aparece fechada incorretamente.
- Pedido não aparece no painel.
- Pix pago sem atualização.
- Pedido duplicado.
- Falha no link/QR Code.
- Problema de imagem/cardápio.
- Restaurante suspenso por engano.
- Indisponibilidade da plataforma.

Cada incidente deve ter registro, prioridade, responsável e resolução.

## 6. Monitoramento

Acompanhar:
- Disponibilidade.
- Erros da aplicação.
- Latência.
- Falhas de pagamento/webhook.
- Pedidos criados e falhas de criação.
- Filas atrasadas.
- Uso de banco e armazenamento.
- Custos de infraestrutura.

## 7. Backups e recuperação

Definir:
- Frequência.
- Retenção.
- Criptografia.
- Local de armazenamento separado.
- Responsáveis.
- Objetivos de recuperação (RPO/RTO).
- Testes periódicos de restauração.

Todos os parâmetros: PENDENTES DE APROVAÇÃO.

## 8. Onboarding do restaurante

Checklist operacional:
- [ ] Dados do estabelecimento recebidos.
- [ ] Responsável e acesso definidos.
- [ ] Logo e identidade recebidos.
- [ ] Categorias e produtos cadastrados.
- [ ] Preços e adicionais conferidos.
- [ ] Horários configurados.
- [ ] Entrega/retirada configuradas.
- [ ] Link público testado.
- [ ] QR Code gerado e testado.
- [ ] Pedido de teste realizado.
- [ ] Pix validado no fluxo aprovado.
- [ ] Responsável treinado.
- [ ] Loja aprovada para publicação.

A implementação cobrada do restaurante é R$ 0,00 conforme regra comercial aprovada. Não criar cobrança de implantação no sistema.

## 9. Custos

Não escolher fornecedor apenas pelo preço inicial. Avaliar custo total: hospedagem, banco, armazenamento, tráfego, e-mail, monitoramento, pagamentos, suporte, backups e crescimento. Não registrar estimativas como preço contratado.
