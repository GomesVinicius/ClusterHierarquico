# Clusterização hierárquica do zero

Implementação manual da clusterização hierárquica, aglomerativa e divisiva, em Python orientado a objetos.

## O que tem

- **Aglomerativa** (`agglomerative.py`): começa com cada ponto num grupo e junta os dois mais próximos a cada passo.
- **Divisiva** (`diviseve.py`): começa com um grupo só e divide usando uma árvore geradora mínima (algoritmo de Prim).
- **Critérios de ligação** (`linkages.py`): single, complete, average, centroid e Ward.
- **Distâncias** (`distances.py`): euclidiana, Manhattan e Chebyshev.
- **Dendrograma** (`utils.py`): desenha a árvore a partir da matriz de ligação.

Distâncias, ligações e forma de divisão são estratégias intercambiáveis (padrão Strategy), então dá para combinar qualquer distância com qualquer ligação sem mudar o algoritmo.

## Como rodar

```bash
pip install numpy scipy matplotlib
python main.py
```

O `main.py` gera 10 pontos aleatórios, roda a divisiva e mostra o dendrograma. O `test.py` tem outro exemplo, com a aglomerativa.

## Tecnologias

Python, NumPy, SciPy (só para desenhar o dendrograma), matplotlib.
