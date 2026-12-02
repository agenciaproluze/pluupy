# PLUUPY — DOCUMENTO CENTRAL DO PROJETO

Versão: 1.0  
Status: Documento inicial oficial  
Idioma: Português

## 1. Leia antes de começar

Este arquivo é a fonte central de orientação da PLUUPY. Antes de planejar, desenhar ou programar:
1. Leia este arquivo inteiro.
2. Consulte os documentos complementares em `docs/`.
3. Inspecione o código e os arquivos atuais.
4. Não suponha que uma funcionalidade existe só porque está descrita aqui.
5. Se houver conflito entre documentos, código e instrução recente do responsável, explique o conflito e peça orientação.

O responsável pelo produto aprova as decisões finais.

## 2. O que é a PLUUPY

PLUUPY é uma plataforma online para restaurantes e pequenos negócios de alimentação. Cada restaurante terá sua própria loja digital hospedada na infraestrutura PLUUPY.

O consumidor acessa por link ou QR Code, consulta o cardápio, escolhe e personaliza produtos, informa os dados necessários e paga por Pix.

O restaurante usa um painel próprio para administrar a loja e os pedidos. A equipe PLUUPY usa um painel administrativo separado.

A experiência deve ser simples para o consumidor, fácil para o restaurante e eficiente para a equipe PLUUPY.

## 3. Modelo de negócio — não alterar

- Mensalidade fixa.
- Zero comissão PLUUPY por pedido.
- Implementação para o restaurante: R$ 0,00.
- A entrega é responsabilidade do restaurante.
- Cada restaurante recebe sua própria loja digital.
- Marketplaces podem continuar sendo usados para conquistar novos clientes. A loja PLUUPY atende diretamente os clientes que já conhecem o restaurante.

Não invente preços, taxas, planos ou condições comerciais. Os preços já foram definidos pelo responsável e devem ser consultados na documentação comercial aprovada ou na configuração oficial.

Não prometa funcionalidades ou integrações que ainda não foram implementadas e testadas.

## 4. Os três ambientes

### 4.1. Loja do consumidor
Deve permitir:
- Ver nome, logo, informações e horário do restaurante.
- Ver categorias e produtos.
- Pesquisar no cardápio.
- Abrir detalhes do produto.
- Escolher tamanhos, variações e adicionais, quando existirem.
- Informar observações.
- Adicionar e editar itens no carrinho.
- Escolher entrega ou retirada, conforme disponibilidade.
- Informar os dados necessários.
- Conferir o valor final.
- Pagar por Pix.
- Receber confirmação e acompanhar o pedido.

Prioridade máxima: compra rápida, clara e com poucos cliques. Não obrigue o cliente a criar conta sem necessidade aprovada.

### 4.2. Painel do restaurante
Deve permitir:
- Ver resumo de vendas e pedidos.
- Abrir ou fechar a loja.
- Receber e acompanhar pedidos.
- Aceitar ou rejeitar pedidos, conforme regras definidas.
- Atualizar o andamento dos pedidos.
- Criar e editar categorias e produtos.
- Configurar preços, imagens, variações e adicionais.
- Configurar entrega, retirada, horários e taxas.
- Consultar clientes e histórico permitido.
- Consultar relatórios.
- Editar informações da loja.
- Compartilhar link e QR Code.

Deve funcionar bem em celular e computador.

### 4.3. Painel administrativo PLUUPY
Deve permitir:
- Cadastrar e administrar restaurantes.
- Acompanhar implantação.
- Ver status das lojas.
- Administrar assinaturas e cobranças.
- Prestar suporte.
- Gerenciar usuários internos e permissões.
- Consultar indicadores gerais e registros de auditoria.

Somente pessoas autorizadas podem acessar esse ambiente.

## 5. Identidade visual e experiência

A identidade aprovada usa amarelo como cor principal, com branco, tons claros e preto para textos e contrastes. Use o logo oficial fornecido pelo responsável. Não redesenhe nem substitua o logo sem autorização.

Direção visual:
- Clean, minimalista, refinada e moderna.
- Direta, amigável e fácil de entender.
- Sem excesso de elementos, cores, sombras, bordas, efeitos ou animações.
- Priorize leitura, espaços consistentes e componentes reutilizáveis.
- Desenvolva primeiro para celular quando a tarefa envolver a experiência do consumidor.
- O painel do restaurante também precisa ser realmente utilizável no celular.
- Mantenha o comportamento responsivo em tablet e desktop.
- Não altere interfaces aprovadas sem autorização.

Consulte as referências visuais aprovadas antes de criar ou alterar telas.

## 6. Regras técnicas obrigatórias

### 6.1. Arquitetura e separação dos restaurantes
PLUUPY é um SaaS multi-tenant. Cada restaurante é um espaço separado dentro do sistema. Um restaurante nunca pode ver ou alterar dados de outro.

A separação deve ser aplicada no servidor e no banco de dados, não apenas na interface. Comece com uma arquitetura modular simples. Não adote microserviços ou infraestrutura complexa sem necessidade comprovada.

Escolha a tecnologia após analisar o projeto, os custos, a segurança e a manutenção.

### 6.2. Segurança e permissões
- Verifique permissões no servidor.
- Proteja dados de restaurantes e clientes.
- Nunca exponha senhas, tokens ou chaves privadas.
- Guarde segredos em variáveis de ambiente.
- Valide todos os dados recebidos.
- Proteja arquivos enviados.
- Registre ações administrativas importantes.
- Use permissões por função.
- Teste tentativas de acesso entre restaurantes.
- Não confie em valores enviados pelo navegador.

### 6.3. Banco de dados
Planeje dados para restaurantes, usuários, permissões, produtos, categorias, adicionais, clientes, endereços, pedidos, itens, pagamentos, entregas, assinaturas, notificações e auditoria.

Use relacionamentos, restrições e índices adequados. Valores financeiros devem ser calculados com precisão, preferencialmente armazenados em centavos inteiros.

Guarde no pedido uma cópia dos nomes, preços e opções compradas. Mudanças futuras no cardápio não podem alterar pedidos antigos.

### 6.4. Pedidos
Pedido e pagamento são coisas diferentes. Mantenha estados separados.

Valide no servidor produtos, disponibilidade, quantidades, variações, adicionais, preços, descontos, entrega, valor final e restaurante.

Impeça pedidos duplicados e mudanças inválidas de status. Guarde o histórico das mudanças.

### 6.5. Pix
A confirmação deve vir do provedor de pagamento por um meio seguro, como webhook validado. Nunca confirme pagamento apenas porque o navegador informou sucesso.

Trate pagamentos pendentes, confirmados, recusados, expirados, estornados e notificações repetidas. Não invente credenciais ou integrações. Use ambiente de testes antes de produção.

A forma de recebimento de cada restaurante deve ser validada com o provedor escolhido e com orientação profissional adequada.

### 6.6. Entrega
A entrega é responsabilidade do restaurante. Permita configurar áreas atendidas, taxas, horários, pedido mínimo e retirada, conforme funcionalidades aprovadas.

Não prometa entrega fora da área configurada. Não desenvolva operação própria de entregadores no MVP sem aprovação.

## 7. Regras de desenvolvimento

Antes de programar:
1. Leia este documento e a documentação relacionada.
2. Inspecione o código existente.
3. Entenda como a funcionalidade atual funciona.
4. Liste arquivos que serão criados ou alterados.
5. Identifique riscos e dependências.
6. Apresente um plano curto.
7. Peça aprovação quando a mudança exigir decisão do responsável.

Durante:
- Faça uma tarefa pequena por vez.
- Preserve o que já funciona.
- Reutilize componentes existentes.
- Evite dependências desnecessárias.
- Não altere áreas fora da tarefa.
- Não mude regras comerciais ou telas aprovadas sem autorização.
- Não simule integrações reais.

Depois:
1. Execute os testes relacionados.
2. Verifique celular e desktop.
3. Verifique permissões e separação entre restaurantes.
4. Confira erros e estados de carregamento.
5. Atualize a documentação.
6. Informe o que foi feito e o que falta.

## 8. Como a IA deve trabalhar

Seja direta e organizada. Não escreva explicações enormes quando uma lista simples resolver. Não faça várias mudanças grandes de uma vez.

Não invente decisões do responsável pelo produto. Se faltar informação importante, faça uma pergunta objetiva. Se a informação não bloquear o trabalho, registre a suposição e marque-a para confirmação.

Não diga que algo está pronto sem testar. Não diga que uma integração funciona sem verificar a integração real. Não esconda erros ou limitações.

## 9. Ordem inicial do MVP

1. Analisar o projeto e registrar decisões.
2. Definir arquitetura, banco de dados e segurança.
3. Criar login e permissões.
4. Criar estrutura multi-restaurante.
5. Criar cadastro e configurações do restaurante.
6. Criar categorias e produtos.
7. Criar loja pública.
8. Criar carrinho e checkout.
9. Criar pedidos e painel de pedidos.
10. Integrar Pix em ambiente de testes.
11. Implementar confirmação segura do pagamento.
12. Implementar entrega e retirada.
13. Criar painel administrativo PLUUPY.
14. Criar relatórios essenciais.
15. Testar o fluxo completo.
16. Fazer piloto com restaurantes.
17. Corrigir problemas antes da publicação.

Divida cada etapa em tarefas pequenas e testáveis.

## 10. O que não fazer

Nunca:
- Alterar preços ou condições comerciais por conta própria.
- Cobrar comissão por pedido ou criar taxa de implantação.
- Mudar a responsabilidade da entrega.
- Permitir acesso de um restaurante aos dados de outro.
- Confirmar Pix pelo frontend.
- Confiar em preços enviados pelo navegador.
- Apagar histórico de pedidos.
- Publicar pagamentos sem testes.
- Remover funções existentes sem autorização.
- Trocar design aprovado sem autorização.
- Instalar ferramentas sem avaliar necessidade.
- Fazer mudanças em produção sem aprovação.
- Afirmar que uma tarefa foi concluída sem evidências.

## 11. Regra final

A PLUUPY deve ser simples para quem usa e bem construída por dentro.

Prioridades:
1. Segurança dos dados.
2. Funcionamento correto.
3. Facilidade de uso.
4. Confiabilidade de pedidos e pagamentos.
5. Facilidade de manutenção.
6. Desempenho.
7. Crescimento organizado.

O responsável pelo projeto tem a palavra final sobre produto, design e regras comerciais.

**PLUUPY — Your restaurant. Your storefront. Your sales.**
