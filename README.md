Projeto de Testes – MyAPP
Sobre o Projeto

Este repositório contém um conjunto de documentos e casos de testes funcionais elaborados para o sistema MyAPP.
O objetivo é demonstrar a aplicação prática de técnicas de QA, cobrindo funcionalidades críticas de um e-commerce: cadastro, login, carrinho de compras, checkout/pagamento, busca de produtos, perfil de usuário e histórico de pedidos.

Estrutura do Repositório

Casos_de_Teste.xlsx → Planilha com todos os casos de teste documentados.

Relatorio_Final_Testes.md → Relatório consolidado com resumo da execução e principais bugs encontrados.

Funcionalidades Testadas

Cadastro de Usuário

Login de Usuário

Carrinho de Compras

Checkout / Pagamento

Busca de Produtos

Perfil de Usuário

Histórico de Pedidos

Resumo da Execução

Total de casos de teste: 33

Casos Passaram: 24

Casos Falharam: 9

Não executados: 0

Taxa de sucesso: 72%  

Principais Bugs Encontrados

Cadastro sem preencher Nome → sistema cadastrou usuário (BUG crítico)

Login não bloqueia após 5 tentativas inválidas (BUG de segurança)

Checkout sem endereço → sistema finalizou compra (BUG grave)

Alteração de dados do perfil sem validar campos obrigatórios (BUG grave)

Detalhes do pedido exibidos de forma incompleta (faltando valor, data e hora)

Conclusão

O sistema MyApp apresentou falhas críticas de usabilidade e segurança, impactando diretamente a confiabilidade do produto.
Apesar de 72% dos testes terem passado, recomenda-se:

Correção imediata dos bugs críticos identificados.

Nova rodada de testes de regressão após ajustes.

Autor

Pedro Antônio
QA em formação, com foco em testes funcionais, análise de requisitos e documentação de qualidade.
