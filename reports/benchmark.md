# Benchmark de latence — german-credit, modèle v11

1000 appels par backend, après 10 appels de chauffe · x86_64 · Python 3.12.16

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 6.139 | 9.248 | 10.994 |
| onnx_python | 0.101 | 0.267 | 0.414 |
| onnx_batch_100 | 0.411 | 0.841 | 1.160 |

Accélération ONNX vs scikit-learn (P50, 1 ligne) : x60.8
