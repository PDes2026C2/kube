# TusViajes - Kubernetes

Infraestructura declarativa (IaC) para desplegar los servicios de **TusViajes** y su stack completo de **observabilidad** (**Prometheus, Grafana, Loki, Alloy y Tempo**) en un clúster de Kubernetes (compatible con **Argo CD**), consumiendo las imágenes de [Docker Hub (rodribolanos)](https://hub.docker.com/u/rodribolanos).

---

## Arquitectura del Clúster

```mermaid
flowchart TD
    subgraph Host ["Máquina Host / Navegador"]
        Browser["Navegador Web\n(localhost:5173)"]
        BrowserAPI["Llamadas AJAX / Swagger\n(localhost:8080)"]
        DBClient["DataGrip / DBeaver\n(localhost:5432)"]
        GrafanaUI["Grafana UI\n(localhost:3000)"]
        PromUI["Prometheus UI\n(localhost:9090)"]
    end

    subgraph K8s ["Clúster de Kubernetes"]
        subgraph IngressLayer ["Servicios Expuestos (LoadBalancer)"]
            FE_SVC["Service: tusviajes-frontend\nLoadBalancer :5173 -> :80"]
            BE_SVC["Service: tusviajes-backend\nLoadBalancer :8080 -> :8080"]
            PG_SVC["Service: postgres\nLoadBalancer :5432 -> :5432"]
            GRAF_SVC["Service: grafana\nLoadBalancer :3000 -> :3000"]
            PROM_SVC["Service: prometheus\nLoadBalancer :9090 -> :9090"]
        end

        subgraph AppLayer ["Aplicaciones y Base de Datos"]
            FE_POD["Pod: tusviajes-frontend\n(Nginx + React SPA)"]
            BE_POD["Pod: tusviajes-backend\n(Spring Boot :8080 / Actuator :9091)"]
            FL_POD["Pod: flights-backend\n(Spring Boot :8081 / Actuator :9092)"]
            PG_POD["Pod: postgres\n(PostgreSQL 16)"]
        end

        subgraph InternalLayer ["Servicios Privados (ClusterIP)"]
            FL_SVC["Service: flights-backend\nClusterIP :8081, :9092"]
            BE_MET_SVC["Service: tusviajes-backend-metrics\nClusterIP :9091"]
            LOKI_SVC["Service: loki\nClusterIP :3100"]
            TEMPO_SVC["Service: tempo\nClusterIP :3200, :4318"]
            ALLOY_SVC["Service: alloy\nClusterIP :12345"]
        end

        subgraph ObsLayer ["Observabilidad"]
            PROM_POD["Pod: prometheus\n(Métricas + Alertas)"]
            GRAF_POD["Pod: grafana\n(Dashboards + Explore)"]
            LOKI_POD["Pod: loki\n(Logs JSON)"]
            ALLOY_POD["Pod: alloy\n(Colector logs K8s)"]
            TEMPO_POD["Pod: tempo\n(Trazas OTLP)"]
        end
    end

    Browser --> FE_SVC --> FE_POD
    BrowserAPI --> BE_SVC --> BE_POD
    DBClient --> PG_SVC --> PG_POD
    GrafanaUI --> GRAF_SVC --> GRAF_POD
    PromUI --> PROM_SVC --> PROM_POD

    BE_POD -- "DNS interno: http://flights-backend:8081" --> FL_SVC --> FL_POD
    BE_POD -- "JDBC: postgres:5432" --> PG_SVC
    FL_POD -- "JDBC: postgres:5432" --> PG_SVC

    PROM_POD -- "scrape /actuator/prometheus" --> BE_MET_SVC --> BE_POD
    PROM_POD -- "scrape /actuator/prometheus" --> FL_SVC
    ALLOY_POD -- "push logs" --> LOKI_SVC --> LOKI_POD
    BE_POD -- "OTLP HTTP :4318" --> TEMPO_SVC --> TEMPO_POD
    FL_POD -- "OTLP HTTP :4318" --> TEMPO_SVC
    GRAF_POD --> PROM_SVC
    GRAF_POD --> LOKI_SVC
    GRAF_POD --> TEMPO_SVC
```

### Tabla de Servicios y Puertos

| Aplicación | Tipo de Service | Puerto Host | Puerto Contenedor | Acceso | Propósito |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **tusviajes-frontend** | `LoadBalancer` | `5173` | `80` | Público (Host) | Web SPA servida por Nginx con proxy `/api/` a `tusviajes-backend`. |
| **tusviajes-backend** | `LoadBalancer` | `8080` | `8080` | Público (Host) | API REST principal de TusViajes y Swagger UI. |
| **tusviajes-backend-metrics** | `ClusterIP` | *N/A* | `9091` | Interno (Clúster) | Puerto de gestión Spring Boot Actuator (`/actuator/health`, `/actuator/prometheus`). |
| **postgres** | `LoadBalancer` | `5432` | `5432` | Público (Host) | Base de datos PostgreSQL 16 accesible para clientes externos. |
| **flights-backend** | `ClusterIP` | *N/A* | `8081`, `9092` | Interno (Clúster) | Microservicio privado de vuelos (`:8081`) y su puerto Actuator (`:9092`). |
| **grafana** | `LoadBalancer` | `3000` | `3000` | Público (Host) | Visualización unificada de métricas, logs y trazas con dashboard preconfigurado. |
| **prometheus** | `LoadBalancer` | `9090` | `9090` | Público (Host) | Recolección de métricas cada 15s y evaluación de reglas de alertas. |
| **loki** | `ClusterIP` | *N/A* | `3100` | Interno (Clúster) | Almacenamiento de logs estructurados (retención 7 días). |
| **alloy** | `ClusterIP` | *N/A* | `12345` | Interno (Clúster) | Recolección de logs de los pods de las APIs vía Kubernetes API hacia Loki. |
| **tempo** | `ClusterIP` | *N/A* | `3200`, `4318` | Interno (Clúster) | Almacenamiento de trazas distribuidas OpenTelemetry (OTLP HTTP en `:4318`, consultas en `:3200`). |

---

## Estructura del Repositorio

Cada aplicación es **autocontenida** (incluye su propio `ConfigMap`, `Secret`, `PVC`, `Deployment` y `Service`) para poder gestionarse e inspeccionarse de forma independiente en **Argo CD**.

```text
kube/
├── argocd/
│   ├── root-app.yaml              # App of Apps: vincula las 9 aplicaciones de una sola vez
│   └── apps/
│       ├── postgres.yaml          # Wave 0 -> postgres/
│       ├── loki.yaml              # Wave 0 -> loki/
│       ├── tempo.yaml             # Wave 0 -> tempo/
│       ├── flights-backend.yaml   # Wave 1 -> flights-backend/
│       ├── tusviajes-backend.yaml # Wave 2 -> tusviajes-backend/
│       ├── tusviajes-frontend.yaml# Wave 3 -> tusviajes-frontend/
│       ├── prometheus.yaml        # Wave 3 -> prometheus/
│       ├── alloy.yaml             # Wave 3 -> alloy/
│       └── grafana.yaml           # Wave 4 -> grafana/
├── postgres/
├── flights-backend/
├── tusviajes-backend/
├── tusviajes-frontend/
├── prometheus/
│   ├── configMap.yaml             # prometheus.yml (scrape APIs) y rules/alerts.yml
│   ├── pvc.yaml                   # Volumen persistente TSDB (2Gi, retención 7d)
│   ├── deployment.yaml            # prom/prometheus:v3.13.5
│   └── service.yaml               # Service LoadBalancer :9090
├── loki/
│   ├── configMap.yaml             # loki config.yml (TSDB v13, retención 7d)
│   ├── pvc.yaml                   # Volumen persistente (1Gi)
│   ├── deployment.yaml            # grafana/loki:3.7.9
│   └── service.yaml               # Service ClusterIP :3100
├── tempo/
│   ├── configMap.yaml             # tempo config.yml (OTLP HTTP :4318, retención 7d)
│   ├── pvc.yaml                   # Volumen persistente (1Gi)
│   ├── deployment.yaml            # grafana/tempo:3.1.1
│   └── service.yaml               # Service ClusterIP :3200 y :4318
├── alloy/
│   ├── rbac.yaml                  # ServiceAccount, Role y RoleBinding (lectura de pods/log)
│   ├── configMap.yaml             # config.alloy (discovery.kubernetes -> Loki)
│   ├── pvc.yaml                   # Volumen persistente de posiciones (256Mi)
│   ├── deployment.yaml            # grafana/alloy:v1.21.3
│   └── service.yaml               # Service ClusterIP :12345
├── grafana/
│   ├── secret.yaml                # Credenciales iniciales (admin / admin)
│   ├── configMap-provisioning.yaml# Datasources (Prometheus, Loki, Tempo) y provider de dashboard
│   ├── configMap-dashboards.yaml  # Dashboard TusViajes - Métricas de las APIs
│   ├── pvc.yaml                   # Volumen persistente (1Gi)
│   ├── deployment.yaml            # grafana/grafana:13.3.1
│   └── service.yaml               # Service LoadBalancer :3000
├── .gitignore
└── README.md
```

---

## Despliegue

### Prerrequisitos
* Docker Desktop con soporte de **Kubernetes habilitado**.
* `kubectl` disponible en el path de la terminal.

### Opción A: Con Argo CD (App of Apps)
Si Argo CD está instalado en el clúster, aplicar `argocd/root-app.yaml` despliega automáticamente tanto las aplicaciones de TusViajes como todo el stack de observabilidad respetando las sync waves:

```powershell
kubectl apply -f argocd/root-app.yaml
```

### Opción B: Despliegue manual con `kubectl`
Desde la raíz del repositorio `kube`:

```powershell
kubectl apply -f postgres/ -f loki/ -f tempo/ -f flights-backend/ -f tusviajes-backend/ -f tusviajes-frontend/ -f prometheus/ -f alloy/ -f grafana/
```

### Verificar el estado de los recursos
```powershell
kubectl get pods,svc
```
Todos los pods deben reportar `1/1 Running`:
```text
NAME                                  READY   STATUS    RESTARTS   AGE
alloy-xxxxxxxxxx-xxxxx                1/1     Running   0          45s
flights-backend-xxxxxxxxxx-xxxxx      1/1     Running   0          45s
grafana-xxxxxxxxxx-xxxxx              1/1     Running   0          45s
loki-xxxxxxxxxx-xxxxx                 1/1     Running   0          45s
postgres-xxxxxxxxxx-xxxxx             1/1     Running   0          45s
prometheus-xxxxxxxxxx-xxxxx           1/1     Running   0          45s
tempo-xxxxxxxxxx-xxxxx                1/1     Running   0          45s
tusviajes-backend-xxxxxxxxxx-xxxxx    1/1     Running   0          45s
tusviajes-frontend-xxxxxxxxxx-xxxxx   1/1     Running   0          45s
```

### Puntos de Acceso
* **Frontend Web:** [http://localhost:5173](http://localhost:5173)
* **Backend API REST / Swagger:** [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)
* **Grafana (Dashboard de Métricas, Logs y Trazas):** [http://localhost:3000](http://localhost:3000) (usuario `admin`, clave `admin`; abre por defecto `/d/tusviajes-overview`)
* **Prometheus (Targets y Alertas):** [http://localhost:9090/targets](http://localhost:9090/targets) y [http://localhost:9090/alerts](http://localhost:9090/alerts)
* **Base de datos (DataGrip/DBeaver):** `localhost:5432`, base `postgres`, usuario `admin`, clave `password`.

---

## Observabilidad: Métricas, Logs, Alertas y Trazas

* **Métricas (Prometheus + Grafana):** Prometheus recolecta `/actuator/prometheus` cada 15s por red interna (`tusviajes-backend-metrics:9091` como job `backend` y `flights-backend:9092` como job `flights-api`). Los puertos de gestión (`9091` y `9092`) permanecen estrictamente internos (`ClusterIP`). Grafana incluye el dashboard **TusViajes - Métricas de las APIs** con métricas técnicas (RPS, 5xx, latencia p95, JVM heap/CPU/hilos, HikariCP) y métricas de negocio (búsquedas de paquetes y destinos más buscados).
* **Alertas (Prometheus):** Evalúa cada 15s las reglas `ApiMetricsUnavailable`, `ApiHighServerErrorRate` y `ApiHighLatency` (visibles en [http://localhost:9090/alerts](http://localhost:9090/alerts)).
* **Logs centralizados (Alloy + Loki):** Alloy descubre los pods de `tusviajes-backend` y `flights-backend` vía Kubernetes API y envía sus logs ECS JSON a Loki con `job="api-logs"` y `service_name` (`backend` o `flights-api`). En **Grafana → Explore → Loki**:
  ```logql
  {service_name=~"backend|flights-api"}
  {job="api-logs"} | json | requestId="<X-REQUEST-ID>"
  {job="api-logs"} | json | traceId="<X-TRACE-ID>"
  ```
* **Trazas distribuidas (OpenTelemetry + Tempo):** Ambas APIs tienen activada la exportación OTLP (`TRACING_EXPORT_ENABLED=true`, `TRACING_SAMPLING_PROBABILITY=1.0`) hacia `http://tempo:4318/v1/traces`. Cada respuesta HTTP incluye `X-Trace-ID` y `X-Request-ID`; desde **Grafana → Explore → Tempo** se puede buscar por `TraceID` y saltar a sus logs en Loki (y viceversa desde el enlace **Ver traza** en Loki).

---

## Actualización de Imágenes sin Downtime

Cuando se publica una nueva versión de una imagen en Docker Hub bajo el mismo tag (`:main`), se fuerza la descarga y el reinicio progresivo (Rolling Update) mediante:

```powershell
# Reiniciar un servicio específico (ej: tusviajes-backend)
kubectl rollout restart deployment/tusviajes-backend

# Reiniciar todos los servicios de aplicación
kubectl rollout restart deployment/tusviajes-backend deployment/tusviajes-frontend deployment/flights-backend

# Seguir el estado del despliegue en vivo
kubectl rollout status deployment/tusviajes-backend
```

---

## Comandos Útiles

```powershell
# Ver logs en vivo por etiqueta de aplicación
kubectl logs -f -l app=tusviajes-backend
kubectl logs -f -l app=flights-backend
kubectl logs -f -l app=tusviajes-frontend
kubectl logs -f -l app=postgres
kubectl logs -f -l app=prometheus
kubectl logs -f -l app=grafana
kubectl logs -f -l app=alloy
kubectl logs -f -l app=loki
kubectl logs -f -l app=tempo

# Desmantelar todos los recursos desplegados manualmente
kubectl delete -f grafana/ -f alloy/ -f prometheus/ -f tusviajes-frontend/ -f tusviajes-backend/ -f flights-backend/ -f tempo/ -f loki/ -f postgres/
```
