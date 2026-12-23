# RotaComanda

Projeto 02 de Inteligência Artificial (SINF0042 – UFS, DSI Itabaiana).

O entregador fotografa as comandas do turno. O sistema lê endereço, horário e itens de cada pedido, calcula a urgência de cada um com lógica fuzzy (prazo + perecibilidade da comida) e usa busca A* para escolher a ordem de entrega e traçar a rota no mapa de Itabaiana.

## Como rodar

1. No Google Colab: *Arquivo → Fazer upload de notebook* → `RotaComanda.ipynb`.
2. *Ambiente de execução → Executar tudo*.

Com `MODO_DEMO = True` os pedidos são gerados em pontos aleatórios da cidade. Para usar comandas reais, coloque `MODO_DEMO = False` e envie as fotos na Parte 3 (há um modelo em `comandas_teste/`).

## Formato da comanda

Foto (JPG/PNG) de um cupom impresso, uma comanda por foto, com:

- horário do pedido (`19:42` ou `19h42`);
- linha de endereço começando com `Endereço:`, `Rua`, `Av.`, `Travessa`…, e linha `Bairro:`;
- itens do pedido.

## Equipe

* Igor Dias ([@iidias](https://github.com/iidias/))
* Yasmim Passos ([@yasmim-passos](https://github.com/yasmim-passos/))
