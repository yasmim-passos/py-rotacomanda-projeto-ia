# RotaComanda

Projeto 02 de Inteligência Artificial (SINF0042 – UFS, DSI Itabaiana).

O entregador fotografa as comandas do turno. O sistema lê endereço, horário e itens de cada pedido, calcula a urgência de cada um com lógica fuzzy (prazo + perecibilidade da comida) e usa busca A* para escolher a ordem de entrega e traçar a rota no mapa de Itabaiana.

## Como rodar

1. No Google Colab: *Arquivo → Fazer upload de notebook* → `RotaComanda.ipynb`.
2. *Ambiente de execução → Executar tudo*.

Com `MODO_DEMO = True` os pedidos são gerados em pontos aleatórios da cidade. Para usar comandas reais, coloque `MODO_DEMO = False` e envie as fotos na Parte 3 (há um modelo em `comandas_teste/`).

## Conteúdos da disciplina

| Parte do notebook | Conteúdo | Fala |
|---|---|---|
| 1. Mapa da cidade | Grafos, espaço de estados | 1 |
| 2. Busca no mapa | Largura, custo uniforme, A*, heurística admissível | 2 |
| 3. Leitura das comandas | Suporte (OCR com Tesseract) | 1 |
| 4. Urgência fuzzy | Pertinência, regras, defuzzificação | 3 |
| 5. Ordem das entregas | Busca gulosa, A*, subida da encosta | 4 |
| 6. RotaComanda completo | Integração e mapa | 1 e 4 |
| 7. Experimentos | Comparação de desempenho | 2 e 4 |

## Formato da comanda

Foto (JPG/PNG) de um cupom impresso, uma comanda por foto, com:

- horário do pedido (`19:42` ou `19h42`);
- linha de endereço começando com `Endereço:`, `Rua`, `Av.`, `Travessa`…, e linha `Bairro:`;
- itens do pedido.

## Equipe

* Igor Dias ([@iidias](https://github.com/iidias/))
* Yasmim Passos ([@yasmim-passos](https://github.com/yasmim-passos/))
