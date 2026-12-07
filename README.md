# Customer Churn MLOps

Proyecto integrador de Mineria de Datos. Predice el riesgo de abandono de clientes de telecomunicaciones y expone el modelo mediante una API REST.

## Prueba rapida

Con Docker instalado, ejecutar:

```bash
docker run --rm -p 127.0.0.1:8000:8000 -e MODEL_VERSION=v1.0.0 ghcr.io/kud-1987/istea-customer-churn-ml:v1.0.0
```

1. Abrir [Swagger](http://localhost:8000/docs) y ejecutar `GET /health/ready`: debe responder `200` con el modelo cargado.
2. Ejecutar `POST /predict` con el [JSON de ejemplo](examples/predict_request_valid.json): devuelve la clase, la probabilidad estimada y el nivel de riesgo.

La imagen `v1.0.0` permite probar la API sin instalar Python ni recuperar el modelo por separado. Para verificar **Prometheus y Grafana**, usar [la configuracion de monitoreo de `main`](docs/MONITOREO_CLASE_15.md), incorporada despues de esa release.

## Resultados y evidencias

| Que revisar | Resultado |
| --- | --- |
| [Evaluacion del modelo](docs/RESULTADOS_MODELOS.md) | Regresion logistica balanceada: recall de abandono de 72 % y ROC-AUC de 0,812. |
| [Pruebas HTTP y despliegue](docs/EVIDENCIAS_VERIFICACION_FINAL.md) | API y prediccion verificadas en Ubuntu WSL2. |
| [Monitoreo de la API](docs/MONITOREO_CLASE_15.md) | 15 tests aprobados y consultas de trafico, errores y latencia verificadas. |
| [Drift de datos](docs/RESULTADOS_DRIFT.md) | Cambios en 11 de 19 variables; no demuestran una caida del rendimiento. |

[Checklist final](docs/CHECKLIST_FINAL.md) · [Runbook](docs/RUNBOOK.md) · [GitHub Actions](https://github.com/kud-1987/istea-customer-churn-ml/actions) · [Release v1.0.0](https://github.com/kud-1987/istea-customer-churn-ml/releases/tag/v1.0.0)
