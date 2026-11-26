# Lanchonete Orientada a Eventos

Trabalho da disciplina **Explorando Paradigmas de Programação**
Grupo 8 · Fernando e Emilaine · Paradigma: **Programação Orientada a Eventos** · Linguagem: **JavaScript**

Simulador de uma lanchonete com delivery em que **nenhum componente chama outro diretamente**.
Cardápio, estoque, caixa, cozinha, entregador, faturamento, painel e log se comunicam apenas
publicando e ouvindo eventos num barramento (`bus`).

![Arquitetura](docs/fluxo.png)

## Como executar

Não precisa instalar nada. **Abra o arquivo `index.html` com dois cliques** e ele abre no navegador.


## Como usar

- Clique num item do cardápio para fazer um pedido.
- Acompanhe a situação de cada pedido no painel e todos os eventos no log.
- Quando um item acaba, o botão dele é desativado. Use **Repor estoque** para reabastecer.
- Cerca de 20% dos pagamentos são recusados de propósito, para mostrar o tratamento de falhas.

## Eventos do sistema

| Evento | Quem publica | Quem ouve |
|---|---|---|
| `pedido:criado` | Cardápio (clique) | Estoque, Painel |
| `estoque:reservado` | Estoque | Caixa |
| `estoque:esgotado` | Estoque | (só o log) |
| `estoque:atualizado` | Estoque | Cardápio |
| `estoque:reposicao-solicitada` | Botão "Repor estoque" | Estoque |
| `pagamento:aprovado` | Caixa | Cozinha, Faturamento, Painel |
| `pagamento:recusado` | Caixa | Estoque (devolve o item), Painel |
| `pedido:pronto` | Cozinha | Entregador, Painel |
| `pedido:entregue` | Entregador | Faturamento, Painel |
| `*` (todos) | — | Log |

## Ciclo de um pedido

```
clique → pedido:criado → estoque:reservado → pagamento:aprovado → pedido:pronto → pedido:entregue
                                           ↘ pagamento:recusado → o estoque devolve o item
```

## Conceitos do paradigma e onde aparecem

| Conceito | No código (`index.html`) |
|---|---|
| Eventos | `pedido:criado`, `pagamento:aprovado`, `pedido:pronto`... |
| Listeners | `bus.on(...)` e `addEventListener('click', ...)` |
| Manipuladores | as funções passadas para `bus.on` e `addEventListener` |
| Callbacks | `depoisDe(3000, () => ...)` na cozinha e no entregador |
| Fluxo orientado por eventos | cada etapa só começa quando o evento da anterior chega |
| Interação entre componentes | todos se comunicam só pelo `bus` |
| Evento síncrono | `bus.emit()` executa todos os handlers na hora |
| Evento assíncrono | o caixa usa `async/await`; cozinha e entregador usam timers |
| Delegação de eventos (navegador) | um único `addEventListener` no cardápio trata todos os botões |

## Estrutura

```
index.html      a aplicação inteira (HTML, CSS e JavaScript)
docs/           diagrama e captura de tela usados neste README
```
