# Customer Churn MLOps

Proyecto integrador de Minería de Datos. Estima el riesgo de abandono de clientes de telecomunicaciones para priorizar acciones de retención. El modelo se ofrece mediante una API REST; su resultado orienta la revisión, no toma decisiones automáticamente.

## Prueba rápida

Con Docker instalado, ejecutar:

```bash
docker run --rm -p 127.0.0.1:8000:8000 -e MODEL_VERSION=v1.0.0 ghcr.io/kud-1987/istea-customer-churn-ml:v1.0.0
```

1. Abrir [Swagger](http://localhost:8000/docs) y ejecutar `GET /health/ready`: debe responder `200` con el modelo cargado.
2. Ejecutar `POST /predict` con el [JSON de ejemplo](examples/predict_request_valid.json): devuelve la clase, la probabilidad estimada y el nivel de riesgo.

La imagen `v1.0.0` permite probar la API sin instalar Python ni recuperar el modelo por separado. Para verificar **Prometheus y Grafana**, usar [la configuración de monitoreo de `main`](docs/MONITOREO_CLASE_15.md), incorporada después de esa release.

## Cómo se resolvió

1. **Datos y preparación.** Se analizaron 7.043 registros históricos y se reservó un 20 % para evaluar los modelos. El pipeline trata los faltantes y transforma las variables sin ajustar esas reglas con datos de prueba. Git guarda las referencias de DVC; DagsHub almacena los datos y artefactos versionados.
2. **Selección del modelo.** Se compararon seis configuraciones y se registraron en MLflow. El modelo base acertaba el 73,6 % de los casos, pero no detectaba ningún abandono. Se eligió una regresión logística balanceada que detectó 268 de 372 bajas reales, a cambio de más falsas alertas.
3. **Servicio y despliegue.** FastAPI valida las solicitudes y usa el pipeline ya entrenado. Las pruebas comprueban respuestas HTTP válidas y errores. GitHub Actions automatiza las pruebas y la publicación de imágenes en GHCR; Docker Compose ejecuta los servicios. El despliegue se verificó en Ubuntu sobre WSL2, no en un servidor público.
4. **Monitoreo.** Prometheus y Grafana muestran tráfico, errores y latencia p95 de las predicciones exitosas. Evidently compara el lote actual con el histórico; un cambio en los datos no demuestra por sí solo que el modelo haya empeorado.

## Resultados y evidencias

| Qué revisar | Resultado |
| --- | --- |
| [Evaluación del modelo](docs/RESULTADOS_MODELOS.md) | Recall de abandono del 72 % y ROC-AUC de 0,812. |
| [Pruebas HTTP y despliegue](docs/EVIDENCIAS_VERIFICACION_FINAL.md) | API y predicción verificadas en Ubuntu WSL2. |
| [Monitoreo de la API](docs/MONITOREO_CLASE_15.md) | Ensayo de tráfico, errores y latencia verificado; 15 tests locales aprobados en la versión con monitoreo. |
| [Drift de datos](docs/RESULTADOS_DRIFT.md) | Cambios detectados en 11 de 19 variables. |

[Checklist final](docs/CHECKLIST_FINAL.md) · [Runbook](docs/RUNBOOK.md) · [GitHub Actions](https://github.com/kud-1987/istea-customer-churn-ml/actions) · [Release v1.0.0](https://github.com/kud-1987/istea-customer-churn-ml/releases/tag/v1.0.0)
