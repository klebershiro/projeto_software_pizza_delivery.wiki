# Caso de Uso - Acompanhar Pedido – Visão Encomendador
<p><strong>Identificador</strong>: UC001</p>
<p><strong>Nome</strong>: Acompanhar Pedido</p>
<p><strong>Atores</strong>: Encomendador (Principal)</p>
<p><strong>Sumário</strong>: Permitir o ator acompanhar o pedido realizado na plataforma Pizza Express</p>
<p><strong>Complexidade</strong>: Baixa</p>
<p><strong>Regras de Negócio</strong>: </p>
<p><strong>Pré-condições</strong>: O encomendador é identificado e autenticado no sistema com sucesso e o pedido deve estar cadastrado na base de dados.</p>
<p><strong>Pós-condição</strong>: Não há</p>
<p><strong>Pontos de Inclusão</strong>: Busca de pedidos</p>
<p><strong>Pontos de Extensão</strong>: Não há</p>

## Fluxo Principal
Ações do Ator | Ações do Sistema
:------------- | :-------------
1.Encomendador informa seu login e senha de acesso, e solicita o acesso | <p> 2. Sistema busca a autenticação de login e senha por cadastro anterior</p> <p> 3. Sistema exibe a informação de acesso autorizado e de saudação ao cliente </p><p>4. Sistema exibe menu de opções para o Encomendador. Neste caso o Encomendador sempre selecionará <strong>Acompanhar Pedido</strong> </p> <p> 5. Sistema exibe campo para que o Encomendador digite o identificador do pedido </p> | 
6.Encomendador digita o identificador de um pedido| <p> 7. Caso de Uso UC002: Buscar Pedido<p>8. Sistema exibe na tela as informações do pedido</p><p> 9. Caso de uso termina com sucesso </p> 

## Fluxos alternativos:
### Fluxo Alternativo – Passo 2 – Login (e-mail) ou senha não encontrado ou não correspondem ao cadastrado
Ações do Ator | Ações do Sistema
:------------- | :------
| | 1. Sistema informa que o login ou a senha não foi encontrado ou não confere com o que está cadastrado na base <p>2. Sistema pede para o encomendador inserir novamente o login e a senha ou clicar em ‘Esqueci minha senha’</p>
