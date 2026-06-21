# Declaración de uso de IA

**Herramienta utilizada:** Claude (Anthropic)

A continuación se declara dónde se usó IA, para qué celda, qué proporcionó y qué se revisó o modificó.


## Lab 3 — BM25 y evaluación de búsqueda


### 1. BM25 desde cero (celdas `idf_bm25`, `bm25` — A.1)
- **Qué dio la IA:** la implementación desde cero del IDF suavizado de BM25 `ln(1+(N-df+0.5)/(df+0.5))`, la función `bm25` con la fórmula término por término (saturación `k1` y normalización por longitud `b`) y el cálculo de `avgdl`.
- **Qué hice yo:** cheque la fórmula, ejecuté el sanity check .

### 2. Buscador BM25, comparación y barrido (celdas `buscar_bm25`, comparación A.3, barrido A.4)
- **Qué dio la IA:** la función `buscar_bm25` (top-k por score BM25), el código que imprime TF-IDF vs BM25 lado a lado marcando diferencias (A.3) y el barrido de `(k1, b)` con su explicación (A.4).
- **Qué hice yo:** ejecuté con mis consultas, interpreté qué cambió entre ambos sistemas y redacté con mis palabras cómo y por qué se mueve el ranking al variar `k1` y `b`.

### 3. qrels y métricas desde cero (celdas `qrels` — B.1, métricas — B.2)
- **Qué dio la IA:** una propuesta de 5 consultas con relevancia graduada (0–3) y la implementación desde cero de `precision_at_k`, `recall_at_k`, `mrr`, `average_precision` y `ndcg_at_k`.
- **Qué hice yo:** revisé relevancia contra mi corpus, ejecuté las métricas y cheque qué mide cada una.

### 4. Entorno (no es celda evaluada)
- **Qué dio la IA:** el `requirements.txt` del Lab 3 y el diagnóstico del error `ModuleNotFoundError: No module named 'click'`.
- **Qué hice yo:** instalé `click`, reinicié el kernel y reejecuté el notebook.

---

## Lab 4 — Descubrimiento de temas con K-Means

### 5. Matriz TF-IDF densa + normalización L2 (celda 1.a)
- **Qué dio la IA:** solo la parte NUEVA respecto al Lab 2 — el vocabulario ordenado (`vocab`), el índice de columnas (`col`), la matriz densa `M[doc, término]` y la normalización L2 por fila (`Mn`). Las funciones `tf`, `idf`, `tfidf` son mías, reutilizadas del Lab 2.
- **Qué hice yo:** ejecuté y verifiqué que cada fila quedara con norma 1.

### 6. K-Means desde cero + codo y silueta para elegir k (celda 2.a)
- **Qué dio la IA:** la implementación de K-Means desde cero (con reinicios e inercia), el barrido k=2..8 calculando inercia (propia) y silueta (sklearn, métrica permitida), las dos gráficas y la elección de k por la silueta.
- **Qué hice yo:** ejecuté, miré las curvas y justifiqué el k elegido.

### 7. Agrupar e interpretar los grupos (celda 3.a)
- **Qué dio la IA:** el código que corre K-Means con k e imprime, por grupo, los términos top del centroide (argsort) y los documentos miembros.
- **Qué hice yo:** nombré cada grupo por sus términos e interpreté los temas.


