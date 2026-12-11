# fumiga-plagas-contracts

Fuente única de los contratos de Fumiga Plagas (contract-first, ADR-004). Un archivo OpenAPI por microservicio en `openapi/<dominio>.yaml`. Todos van por el gateway (`http://localhost:8080/api/v1`).

| Archivo | Servicio | Estado |
|---|---|---|
| `openapi/iam.yaml` | [`fumiga-plagas-iam-service`](https://github.com/Kevin-Stiven-Lopez-Amaya404/fumiga-plagas-iam-service) | completo (login, usuarios y accesos, cambio de clave) |
| `openapi/customers.yaml` | [`fumiga-plagas-customers-service`](https://github.com/Kevin-Stiven-Lopez-Amaya404/fumiga-plagas-customers-service) | completo (clientes, portal `/customers/mine`, estaciones, plano de sede) |
| `openapi/operations.yaml` | [`fumiga-plagas-operations-service`](https://github.com/Kevin-Stiven-Lopez-Amaya404/fumiga-plagas-operations-service) | rutas y esquemas principales |
| `openapi/documents.yaml` | [`fumiga-plagas-documents-service`](https://github.com/Kevin-Stiven-Lopez-Amaya404/fumiga-plagas-documents-service) | completo |
| `openapi/billing.yaml` | [`fumiga-plagas-billing-service`](https://github.com/Kevin-Stiven-Lopez-Amaya404/fumiga-plagas-billing-service) | completo |
| `openapi/notifications.yaml` | [`fumiga-plagas-notifications-service`](https://github.com/Kevin-Stiven-Lopez-Amaya404/fumiga-plagas-notifications-service) | completo (preferencias de avisos, HU-CLI-007) |

Eventos entre servicios: ver ADR-005 en `fumiga-plagas-docs` (sobre `{ id, type, version, occurredAt, source, data }`).

Regla: un cambio de API se hace **primero aquí** (PR), y después en el servicio y en los frontends.
