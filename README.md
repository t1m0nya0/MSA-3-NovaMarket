# MSA-3-NovaMarket

Проектная работа 3 спринта — NovaMarket (event-driven маркетплейс).

## Структура

| Папка | Содержимое |
| --- | --- |
| Task1 | C2-диаграмма, реестр Saga, sequence diagrams |
| Task2 | C2 с историей заказов, ADR |
| Task3 | Deployment, Service, HPA, locustfile, лог масштабирования |
| Task4 | nginx-rate-limiter.conf, nginx-circuit-breaker.conf |

## Task3 — как проверить локально

```bash
minikube start
minikube addons enable metrics-server
kubectl apply -f Task3/deployment.yaml
kubectl apply -f Task3/service.yaml
kubectl apply -f Task3/hpa.yaml
minikube service scaletestapp --url
locust -f Task3/locustfile.py
minikube dashboard
```
