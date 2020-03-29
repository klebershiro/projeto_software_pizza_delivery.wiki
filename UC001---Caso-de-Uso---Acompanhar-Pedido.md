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
:------------- | :------
1.Encomendador informa seu login e senha de acesso, e solicita o acesso | 2.Sistema busca a autenticação de login e senha por cadastro anterior <p>3.Sistema exibe a informação de acesso autorizado e de saudação ao cliente</p>
4.Encomendador clica no menu de acompanhar pedido <p>5.Encomendador preenche o campo com o identificador de seu pedido</p> | 6.Sistema faz uso do caso de uso Buscar Pedido (UC002)<p>7.Sistema exibe na tela as informações disponibilizadas pelo caso de uso Buscar Pedido (UC002)</p>

## Fluxos alternativos:
### Fluxo Alternativo – Passo 2 – Login (e-mail) ou senha não encontrado ou não correspondem ao cadastrado
Ações do Ator | Ações do Sistema
:------------- | :------
| | 1. Sistema informa que o login ou a senha não foi encontrado ou não confere com o que está cadastrado na base <p>2. Sistema pede para o encomendador inserir novamente o login e a senha ou clicar em ‘Esqueci minha senha’</p>

### Fluxo Alternativo - Passo 6 - Pedido não encontrado
Ações do Ator | Ações do Sistema
:------------- | :------
| | 1. Sistema informa que não há pedido com o identificador informado <p>2. Sistema volta para o menu principal</p>
