# Casos de uso completos

### 1. Registrar Compras a Prazo

**Pré-requisito:** Estar registrado no sistema

**Ator Principal:** Vendedor ou Funcionário da Empresa Varejista

**Descrição:** O ator principal registra uma compra a prazo feita por um cliente na plataforma "Crédito Varejo Fácil".

**Fluxo Principal:**
1. O ator acessa a plataforma.
2. Seleciona a opção para registrar uma nova compra a prazo.
3. Insere os detalhes da compra, incluindo nome do cliente, valor, prazo de pagamento, produtos adquiridos, etc.
4. A plataforma valida as informações e registra a compra.
5. O ator recebe uma confirmação da compra registrada.

**Fluxo Alternativo:**
1. Senha ou login informado incorreto.
   - Destaque nos campus de senha e login e mensagem de erro.
2. Usuário não possui credito disponível.
   - compra não realizada, pop-up com mensagem de creditos insuficientes.
3. Produto indisponível.
   - compra não completa, pop-up com mensagem de falta de produto.

### 2. Consultar Histórico de Compras

**Ator Principal:** Gerente ou Funcionário da Empresa Varejista

**Descrição:** O ator principal consulta o histórico de compras a prazo realizadas pela empresa.

**Fluxo Principal:**
1. O ator acessa a plataforma.
2. Seleciona a opção para consultar o histórico de compras.
3. Insere os filtros de pesquisa, como datas ou clientes específicos.
4. A plataforma exibe o histórico de compras correspondente.
5. O ator pode visualizar detalhes de cada compra.

**Fluxo Alternativo:**
1. Senha ou login informado incorreto.
   - Destaque nos campus de senha e login e mensagem de erro.
2. O ator não possui autorização para visualizar os dados requeridos.
   - mensagem exibindo o acesso indisponivel para aquele usuario.

### 3. Análise de Crédito do Cliente

**Ator Principal:** Gerente ou Funcionário da Empresa Varejista

**Descrição:** O ator principal verifica a capacidade de crédito de um cliente antes de aprovar uma compra a prazo.

**Fluxo Principal:**
1. O ator acessa a plataforma.
2. Seleciona a opção para realizar uma análise de crédito.
3. Insere os dados do cliente e os detalhes da compra.
4. A plataforma analisa a capacidade de crédito do cliente com base em critérios pré-definidos.
5. A plataforma fornece uma recomendação sobre a aprovação ou rejeição da compra.

**Fluxo Alternativo:**
1. Senha ou login informado incorreto.
   - Destaque nos campus de senha e login e mensagem de erro.
2. Cliente informado inesistente
   - Destaque nos campos de preenchimento e mensagem informando que o cliente não foi encontrado.
3. Criterios não selecionados
   - Mensagem notificando os campos que faltam ser preenchidos. 

### 4. Relatórios de Desempenho

**Ator Principal:** Gerente ou Funcionário da Empresa Varejista

**Descrição:** O ator principal gera relatórios de desempenho da empresa usando dados das compras a prazo.

**Fluxo Principal:**
1. O ator acessa a plataforma.
2. Seleciona a opção para gerar relatórios.
3. Escolhe os parâmetros para o relatório, como período de tempo e tipos de dados desejados.
4. A plataforma gera o relatório com informações sobre o desempenho das vendas a prazo, inadimplências, etc.
5. O ator pode baixar ou visualizar o relatório.

**Fluxo Alternativo:**
1. Senha ou login informado incorreto.
   - Destaque nos campus de senha e login e mensagem de erro.
2. O ator não possui autorização para visualizar os resgistros e informações requeridas.
   - mensagem exibindo o acesso indisponivel para aquele usuario.
3. Opções de parametros para gerar relatório não selecionadas
   - Destaque em todos os campos que devem ser selecionados e mensagem de que alguns parametros essenciais para o relatório não foram informados.

# Casos de uso resumidos

### 1. Relatório de desempenho de vendas
 - Seleciona o funcionario ou filial que desejar.
 - Seleciona o periodo que deseja verificar os registros.
 - O relatório é exibido na tela e tambem pode ser baixado. 

### 2. Gerenciamento de Contas de Clientes existentes
 - Seleciona o cliente que desejar.
 - Seleciona a ação que desejar
   - Ver registros.
   - Excluir cliente.
   - Bloquear cliente.
   - Editar perfil.
 - A ação selecionada é realizada imediatamente.
   - Existe a opção de desfazer.

### 3. Adicionar novo cliente.
 - Selecionar a opção "regitrar novo cliente"
 - Preencher os campos e clicar em salvar.
 - O cliente é adcionado a base de dados.

### 4. Adicionar novo produto
 - Selecionar opção "adicionar novo produto"
 - Informar as os dados do produto e salvar.
 - O produto é adicinado a base de dados.

# Casos de uso informais
### 1.Cancelar pedido
- Começa quando o usuario faz login no sistema, o usuario vai na aba de "meus pedidos" visualiza os pedidos realizados, ao visualizar a lista de pedidos, ele vai a barra de buscas e insere o nome ou numero(id) do pedido especifico que deseja visualizar, ao visualizar o pedido, o usuario o seleciona abrindo a janela que exibe as informações detalhadas do pedido, vai no canto superior direito e clica em "cancelar pedido", o programa pede sua senha antes de confirmar o concelamento e depois que o cliente informa e clica em "confirmar", o pedido é cancelado.

### 2.Requisitar balanço patrimonial
- Descrição: O Contador ou Gerente Financeiro acessa o sistema financeiro da empresa, escolhe um período contábil específico e requisita a geração do balanço patrimonial. O sistema gera automaticamente o balanço patrimonial, que mostra ativos, passivos e patrimônio líquido da empresa, permitindo sua análise ou inclusão em relatórios financeiros. Em caso de erros nos dados, correções podem ser feitas antes de uma nova requisição.

### 3. Solicitar suporte técnico
 - Um cliente que está tendo dificuldades técnicas ao usar a plataforma entra em contato com o suporte técnico por meio do chat da plataforma. Um representante de suporte técnico o atende e faz a triagem do tipo de problema que o cliente está tendo e busca junto ao cliente resolver o problema, fornecendo orientações passo a passo, caso ele não consiga orientar o cliente de modo que o problema seja resolvido, o atendente então passa o suporte para um funcionario especiaizado para esse então solucionar o problema. Tendo resovido o problema o atendimento é encerrado e um relatório do atendimento é gerado e é enviado para o cliente.

### 4. Análise de Tendências de Compras
 - O analista de negócios utiliza a plataforma para analisar o comportamento de compra dos clientes, selecionando parâmetros como período e critérios de seleção. A plataforma gera um relatório com informações sobre produtos mais vendidos, sazonalidade das compras, métodos de pagamento preferidos e horários de pico de compras. O analista usa essas informações para tomar decisões estratégicas, como aprimorar o estoque e planejar promoções. O relatório pode ser exportado para compartilhamento com a equipe de gestão.

