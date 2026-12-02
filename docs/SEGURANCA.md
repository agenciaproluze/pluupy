# SEGURANÇA E PRIVACIDADE — PLUUPY

## 1. Objetivo

Proteger contas, restaurantes, consumidores, pedidos, pagamentos e dados operacionais.

## 2. Autenticação

- Usar solução de autenticação confiável.
- Armazenar senhas com algoritmo apropriado, caso a autenticação seja própria.
- Proteger recuperação de conta.
- Aplicar limitação de tentativas e proteção contra abuso.
- Recomendar ou exigir MFA para administradores PLUUPY.
- Invalidar sessões em eventos relevantes.
- Não enviar segredos por logs ou mensagens.

## 3. Autorização

- Aplicar autorização no servidor em todas as operações privadas.
- Usar menor privilégio.
- Separar papéis do restaurante dos papéis internos PLUUPY.
- Verificar associação do usuário ao restaurante solicitado.
- Proteger operações administrativas com permissões específicas.
- Registrar ações sensíveis.

## 4. Isolamento multi-tenant

Testar sempre:
- Restaurante A tenta listar pedidos de B.
- Restaurante A tenta abrir pedido de B por ID.
- Restaurante A tenta editar produto de B.
- Restaurante A tenta associar produto de B a pedido de A.
- Funcionário tenta acessar configurações sem permissão.
- Usuário tenta trocar `restaurant_id` no navegador/API.
- Link público de pedido tenta revelar dados de outro pedido.

Todas as tentativas devem ser bloqueadas no servidor.

## 5. Validação e proteção de entrada

- Validar formato, tamanho e tipo de cada campo.
- Normalizar dados relevantes.
- Evitar SQL injection, XSS, CSRF e SSRF conforme arquitetura.
- Fazer upload seguro de imagens: tipo real, tamanho, dimensões e nome.
- Limitar taxa de requisições em rotas vulneráveis.
- Escapar conteúdo exibido.
- Não executar arquivos enviados.

## 6. Segredos e infraestrutura

- Usar variáveis de ambiente/secret manager.
- Separar segredos por ambiente.
- Rotacionar credenciais quando necessário.
- Restringir acesso ao banco e infraestrutura.
- Usar HTTPS.
- Atualizar dependências e revisar vulnerabilidades.
- Fazer backups protegidos e testar restauração.

## 7. Dados pessoais

- Coletar somente o necessário.
- Explicar finalidade e uso em política de privacidade.
- Restringir acesso interno.
- Definir retenção e descarte.
- Tratar solicitações dos titulares por processo documentado.
- Não usar dados de consumidores para campanhas sem base legal e consentimento quando exigido.
- Não exibir dados completos em notificações ou logs sem necessidade.

Revisar obrigações aplicáveis da LGPD com profissional competente antes do lançamento.

## 8. Auditoria

Registrar, com minimização:
- Login e falhas relevantes.
- Alteração de permissões.
- Alteração de configurações críticas.
- Acesso administrativo excepcional.
- Alterações financeiras.
- Suspensão/reativação de loja.
- Ajustes manuais em pedidos/pagamentos.

Logs devem ser protegidos contra alteração indevida e ter política de retenção.

## 9. Resposta a incidentes

Definir responsáveis, canal de comunicação, classificação de gravidade, contenção, preservação de evidências, recuperação e comunicação. Plano operacional: PENDENTE DE APROVAÇÃO.

## 10. Checklist mínimo antes de produção

- [ ] Testes de isolamento multi-tenant aprovados.
- [ ] Permissões verificadas no servidor.
- [ ] Segredos fora do código.
- [ ] HTTPS ativo.
- [ ] Backups e restauração testados.
- [ ] Logs sem segredos/dados excessivos.
- [ ] Dependências verificadas.
- [ ] Webhooks autenticados.
- [ ] Rate limiting nas rotas necessárias.
- [ ] Política de privacidade e termos revisados.
- [ ] Procedimento de incidente definido.
