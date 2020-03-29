# Caso de Uso - Buscar Pedido – Visão Encomendador
<p><strong>Identificador</strong>: UC002</p>
<p><strong>Nome</strong>: Buscar Pedido</p>
<p><strong>Atores</strong>: Encomendador (Principal)</p>
<p><strong>Sumário</strong>: Permitir o ator a buscar o pedido realizado na plataforma Pizza Express</p>
<p><strong>Complexidade</strong>: Media</p>
<p><strong>Regras de Negócio</strong>: </p>
<p><strong>Pré-condições</strong>:O pedido deve estar cadastrado na base de dados.</p>
<p><strong>Pós-condição</strong>: Sistema disponibiliza as informações do pedido</p>
<p><strong>Pontos de Inclusão</strong>: Não há</p>
<p><strong>Pontos de Extensão</strong>: Não há</p>

## Fluxo Principal
Ações do Ator | Ações do Sistema
:------------- | :------
| 1. Encomendador informa o identificador do pedido | 2. Sistema faz a busca do pedido informado na base de pedidos <p>3. Sistema disponibiliza as informações sobre o pedido (Data e hora do pedido, estado de cada pizza do pedido: Pré-preparo, em preparo, no forno, a caminho e entregue)

## Fluxos alternativos:
### Fluxo Alternativo – Passo 2 – Pedido não encontrado
Ações do Ator | Ações do Sistema
:------------- | :------
| | 1. Sistema informa que não há pedido com o identificador informado <p>2. Sistema volta para o menu principal</p>
