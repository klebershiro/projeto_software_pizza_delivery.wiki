# Caso de Uso - Acompanhar Pedido – Visão Encomendador
### [Link do arquivo com o Diagrama](https://github.com/klebershiro/projeto_software_pizza_delivery/blob/master/REVISAOv1.1_acompanhaPedido_projeto_pizza_express_casoDeUso.pdf)
<p><strong>Identificador</strong>: UC001</p>
<p><strong>Nome</strong>: Acompanhar Pedido</p>
<p><strong>Atores</strong>: Encomendador (Principal)</p>
<p><strong>Sumário</strong>: Permitir o ator acompanhar o pedido realizado na plataforma Pizza Express</p>
<p><strong>Complexidade</strong>: Média</p>
<p><strong>Regras de Negócio</strong>: Não há </p>
<p><strong>Pré-condições</strong>: O encomendador é identificado e autenticado no sistema com sucesso e o pedido deve estar cadastrado na base de dados.</p>
<p><strong>Pós-condição</strong>Tempo estimado de entrega e a localização atual do entregador</p>
<p><strong>Pontos de Inclusão</strong>: Busca de pedidos</p>
<p><strong>Pontos de Extensão</strong>: Não há</p>

## Fluxo Principal
Ações do Ator | Ações do Sistema
:------------- | :-------------
|1. Na tela principal, o Encomendador clica em `Login` ou em `ONLINE STORE` para acessar o sistema Pizza Express. <p> 2. Encomendador informa seu CPF para login e digita a senha previamente cadastrados, e solicita o acesso ao sistema.</p> | 3. Sistema busca por CPF a autenticação de login e senha por cadastro anterior. <p>4. Sistema exibe a informação de acesso autorizado e de saudação ao cliente, e depois de 2 segundos o sistema automaticamente exibe a próxima tela com as principais opções de iteração do usuário. </p> 
|5. Encomendador clica na opção `Acompanhar Pedidos` para acompanhar a entrega do pedido realizado previamente. | 6. Sistema solicita que informe o  número do pedido gerado previamente. 
|7. Encomendador informa o número do pedido que deseja alterar. | 8. Sistema valida o número do pedido gerado previamente. <p> 9. Sistema informa a localização do entregador em um mapa. </p> <p> 10. Sistema informa a estimativa de entrega da sua localização atual até o destino. </p> <p> 11. Sistema informa o endereço de entrega.</p>

## Fluxos alternativos:
### Fluxo Alternativo – Passo 3 – Login (CPF) ou senha não encontrado ou não correspondem ao cadastrado
Ações do Ator | Ações do Sistema
:------------- | :------
| | 3. Sistema informa que o CPF de  login ou a senha não foi encontrado ou não confere com o que está cadastrado na base. <p>4. Sistema pede para o encomendador inserir novamente o CPF para login e a senha ou clicar em `Esqueci minha senha`.</p>

### Fluxo Alternativo – Passo 8 – Número do pedido não encontrado ou não correspondem ao cadastrado
Ações do Ator | Ações do Sistema
:------------- | :------
| | 8. Sistema informa que o número do pedido não confere com o que está cadastrado na base. <p>9. Sistema pede para o encomendador inserir novamente o número do pedido.</p>