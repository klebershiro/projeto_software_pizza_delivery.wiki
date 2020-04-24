# Caso de Uso - Alterarr Pedido – Visão Encomendador
### [Link do arquivo com o Diagrama](https://github.com/klebershiro/projeto_software_pizza_delivery/blob/master/REVISAOv1.1_alteraPedido_projeto_pizza_express_casoDeUso.pdf)
<p><strong>Identificador</strong>: UC002</p>
<p><strong>Nome</strong>: Alterar Pedido</p>
<p><strong>Atores</strong>: Encomendador (Principal)</p>
<p><strong>Sumário</strong>: Permitir o ator a alterar o pedido realizado na plataforma Pizza Express</p>
<p><strong>Complexidade</strong>: Media</p>
<p><strong>Regras de Negócio</strong>: </p>
<p><strong>Pré-condições</strong>:O pedido deve estar cadastrado na base de dados.</p>
<p><strong>Pós-condição</strong>: Pós-condição	Informação do pedido alterado, diferença de valor total a pagar ou a receber, e status da alteração confirmada.</p>
<p><strong>Pontos de Inclusão</strong>: Buscar Pedido</p>
<p><strong>Pontos de Extensão</strong>: Não há</p>

## Fluxo Principal
Ações do Ator | Ações do Sistema
:------------- | :------
| 1. Na tela principal, o Encomendador clica em `Login` ou em `ONLINE STORE` para acessar o sistema Pizza Express <p>2.	Encomendador informa seu CPF para login e digita a senha previamente cadastrados, e solicita o acesso ao sistema.</p> | 3.	Sistema busca por CPF a autenticação de login e senha por cadastro anterior. <p>4. Sistema exibe a informação de acesso autorizado e de saudação ao cliente, e depois de 2 segundos o sistema automaticamente exibe a próxima tela com as principais opções de iteração do usuário.
| 5. Neste caso o Encomendador sempre selecionará `Alterar Pedido` | 6. Sistema solicita que informe o  número do pedido gerado previamente.
| 7. Encomendador informa o número do pedido que deseja alterar.| 8. Sistema valida o número do pedido gerado previamente.
| 9. Encomendador seleciona os produtos a serem acrescidos ou excluídos do pedido, clicando nos ícones `carrinho` ou `<-` `->` ao lado de cada sabor da pizza. <p>10. Encomendador confirma a alteração clicando na seta `->`.</p> | 11.	Sistema exibe os produtos selecionados e alterados, informa o valor da diferença a pagar ou a receber, e solicita a escolha da forma de pagamento da alteração (cartão ou dinheiro).
| 12. Encomendador informa como deseja pagar pela alteração e confirma clicando na seta `->`. | <p> 13.	Sistema valida e armazena a forma de pagamento. </p> <p> 14.	Sistema confirma a alteração do pedido. </p> <p> 15.	Sistema envia o recibo (nota fiscal) do pedido por e-mail atualizada. </p> <p>16.	Sistema exibe mensagem de agradecimento do pedido.</p>


## Fluxos alternativos:
### Fluxo Alternativo – Passo 3 – Login (CPF) ou senha não encontrado ou não correspondem ao cadastrado
Ações do Ator | Ações do Sistema
:------------- | :------
| <p></p>| 3. Sistema informa que o CPF de  login ou a senha não foi encontrado ou não confere com o que está cadastrado na base. <p>4. Sistema pede para o encomendador inserir novamente o CPF para login e a senha ou clicar em `Esqueci minha senha`.</p>

### Fluxo Alternativo – Passo 8 – Número do pedido não encontrado ou não correspondem ao cadastrado
Ações do Ator | Ações do Sistema
:------------- | :------
| <p></p>| 8. Sistema informa que o número do pedido não confere com o que está cadastrado na base. <p>9. Sistema pede para o encomendador inserir novamente o número do pedido.</p>

### Fluxo Alternativo – Passo 11 – Produto não selecionado
Ações do Ator | Ações do Sistema
:------------- | :------
| <p></p>| 11. Sistema informa que não há produtos selecionados ou que não houve alteração dos produtos selecionados.<p>12. Sistema informa que ao menos um produto deve ser alterado.</p><p>13. Sistema continua no passo 9.</p>

### Fluxo Alternativo – Passo 13 – Forma de pagamento não selecionado
Ações do Ator | Ações do Sistema
:------------- | :------
| <p></p>| 13. Sistema informa que não há forma de pagamento selecionado. <p>14. Sistema informa que uma forma de pagamento deve ser selecionada.</p><p>15. Sistema continua no passo 12.</p>

### Fluxo Alternativo – Passo 15 – Recibo (nota fiscal) não entregue
Ações do Ator | Ações do Sistema
:------------- | :------
| <p></p>| 15. Sistema informa que o recibo (nota fiscal) por e-mail não pode ser entregue. <p>16. Sistema informa o recibo (nota fiscal) na própria tela do dispositivo.</p> <p>17. Sistema continua no passo 16.</p>
