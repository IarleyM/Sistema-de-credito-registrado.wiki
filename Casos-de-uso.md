## 1. Caso de Uso: Registrar Compras a Prazo**

** Pré-requisito: Estar registrado no sistema

**Ator Principal:** Vendedor ou Funcionário da Empresa Varejista

**Descrição:** O ator principal registra uma compra a prazo feita por um cliente na plataforma "Crédito Varejo Fácil".

**Fluxo Principal:**
1. O ator acessa a plataforma.
2. Seleciona a opção para registrar uma nova compra a prazo.
3. Insere os detalhes da compra, incluindo nome do cliente, valor, prazo de pagamento, produtos adquiridos, etc.
4. A plataforma valida as informações e registra a compra.
5. O ator recebe uma confirmação da compra registrada.

**Fluxo Alternativo:**
1. O ator não possui registro.
   - Pop-up informando, pergunta se o usuario desejar realizar o registro de uma nova conta.
2. Senha ou login informado incorreto.
   - Destaque nos campus de senha e login e mensagem de erro.
3. Usuário não possui credito disponível.
   - compra não realizada, pop-up com mensagem de creditos insuficientes.
4. Produto indisponível.
   - compra não completa, pop-up com mensagem de falta de produto.

## 2. Caso de Uso: Consultar Histórico de Compras**

**Ator Principal:** Gerente ou Funcionário da Empresa Varejista

**Descrição:** O ator principal consulta o histórico de compras a prazo realizadas pela empresa.

**Fluxo Principal:**
1. O ator acessa a plataforma.
2. Seleciona a opção para consultar o histórico de compras.
3. Insere os filtros de pesquisa, como datas ou clientes específicos.
4. A plataforma exibe o histórico de compras correspondente.
5. O ator pode visualizar detalhes de cada compra.

**Fluxo Alternativo:**
1. O ator não possui registro.
   - Pop-up informando, pergunta se o usuario desejar realizar o registro de uma nova conta.
2. Senha ou login informado incorreto.
   - Destaque nos campus de senha e login e mensagem de erro.
3. O ator não possui autorização para visualizar os dados requeridos.
   - mensagem exibindo o acesso indisponivel para aquele usuario.

## 3. Caso de Uso: Análise de Crédito do Cliente**

**Ator Principal:** Gerente ou Funcionário da Empresa Varejista

**Descrição:** O ator principal verifica a capacidade de crédito de um cliente antes de aprovar uma compra a prazo.

**Fluxo Principal:**
1. O ator acessa a plataforma.
2. Seleciona a opção para realizar uma análise de crédito.
3. Insere os dados do cliente e os detalhes da compra.
4. A plataforma analisa a capacidade de crédito do cliente com base em critérios pré-definidos.
5. A plataforma fornece uma recomendação sobre a aprovação ou rejeição da compra.

**Fluxo Alternativo:**
1. O ator não possui registro.
   - Pop-up informando, pergunta se o usuario desejar realizar o registro de uma nova conta.
2. Senha ou login informado incorreto.
   - Destaque nos campus de senha e login e mensagem de erro.
3. Cliente informado inesistente
   - Destaque nos campos de preenchimento e mensagem informando que o cliente não foi encontrado.
4. Criterios não selecionados
   - Mensagem notificando os campos que faltam ser preenchidos. 

## 4. Caso de Uso: Relatórios de Desempenho**

**Ator Principal:** Gerente ou Funcionário da Empresa Varejista

**Descrição:** O ator principal gera relatórios de desempenho da empresa usando dados das compras a prazo.

**Fluxo Principal:**
1. O ator acessa a plataforma.
2. Seleciona a opção para gerar relatórios.
3. Escolhe os parâmetros para o relatório, como período de tempo e tipos de dados desejados.
4. A plataforma gera o relatório com informações sobre o desempenho das vendas a prazo, inadimplências, etc.
5. O ator pode baixar ou visualizar o relatório.

**Fluxo Alternativo:**
1. O ator não possui registro.
   - Pop-up informando, pergunta se o usuario desejar realizar o registro de uma nova conta.
2. Senha ou login informado incorreto.
   - Destaque nos campus de senha e login e mensagem de erro.

##5. Caso de Uso: Configuração de Notificações**

**Ator Principal:** Gerente ou Funcionário da Empresa Varejista

**Descrição:** O ator configura notificações para receber alertas sobre compras a prazo vencidas ou inadimplentes.

**Fluxo Principal:**
1. O ator acessa a plataforma.
2. Seleciona a opção para configurar notificações.
3. Define as preferências de notificação, como frequência e tipos de alerta desejados.
4. A plataforma configura as notificações de acordo com as preferências do ator.
5. O ator recebe alertas conforme configurado.
