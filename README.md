# fumiga-plagas-contracts

Fuente única de los contratos de Fumiga Plagas (contract-first, ADR-004). Un archivo OpenAPI por microservicio en `openapi/<dominio>.yaml`.

| Archivo | Servicio |
|---|---|
| `openapi/iam.yaml` | [`fumiga-plagas-iam-service`](https://github.com/Kevin-Stiven-Lopez-Amaya404/fumiga-plagas-iam-service) |
| `openapi/customers.yaml` | [`fumiga-plagas-customers-service`](https://github.com/Kevin-Stiven-Lopez-Amaya404/fumiga-plagas-customers-service) (pendiente) |
| `openapi/operations.yaml` | [`fumiga-plagas-operations-service`](https://github.com/Kevin-Stiven-Lopez-Amaya404/fumiga-plagas-operations-service) (pendiente) |

Regla: un cambio de API se hace **primero aquí** (PR), y después en el servicio y en los frontends.
