# TusViajes - Kubernetes

Infraestructura declarativa (IaC) para desplegar los servicios de **TusViajes** en un clúster de Kubernetes (compatible con **Argo CD**), consumiendo las imágenes de [Docker Hub (rodribolanos)](https://hub.docker.com/u/rodribolanos).

---

## Arquitectura del Clúster

```mermaid
flowchart TD
    subgraph Host ["Máquina Host / Navegador"]
        Browser["Navegador Web\n(localhost:5173)"]
        BrowserAPI["Llamadas AJAX\n(localhost:8080)"]
        DBClient["DataGrip / DBeaver\n(localhost:5432)"]
    end

    subgraph K8s ["Clúster de Kubernetes"]
        subgraph IngressLayer ["Servicios Expuestos (LoadBalancer)"]
            FE_SVC["Service: tusviajes-frontend\nLoadBalancer :5173 -> :80"]
            BE_SVC["Service: tusviajes-backend\nLoadBalancer :8080 -> :8080"]
            PG_SVC["Service: postgres\nLoadBalancer :5432 -> :5432"]
        end

        subgraph PodLayer ["Pods (1 Pod por Servicio - Stateless / DB)"]
            FE_POD["Pod: tusviajes-frontend\n(Nginx + React SPA)"]
            BE_POD["Pod: tusviajes-backend\n(Spring Boot API)"]
            PG_POD["Pod: postgres\n(PostgreSQL 16)"]
            FL_POD["Pod: flights-backend\n(Spring Boot Service)"]
        end

        subgraph InternalLayer ["Servicios Privados (ClusterIP)"]
            FL_SVC["Service: flights-backend\nClusterIP :8081 -> :8081"]
        end
    end

    Browser --> FE_SVC --> FE_POD
    BrowserAPI --> BE_SVC --> BE_POD
    DBClient --> PG_SVC --> PG_POD

    BE_POD -- "DNS interno: http://flights-backend:8081" --> FL_SVC --> FL_POD
    BE_POD -- "JDBC: postgres:5432" --> PG_SVC
    FL_POD -- "JDBC: postgres:5432" --> PG_SVC
```

### Tabla de Servicios y Puertos

| Aplicación | Tipo de Service | Puerto Host | Puerto Contenedor | Acceso | Propósito |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **tusviajes-frontend** | `LoadBalancer` | `5173` | `80` | Público (Host) | Web SPA servida por Nginx con proxy `/api/` a `tusviajes-backend`. |
| **tusviajes-backend** | `LoadBalancer` | `8080` | `8080` | Público (Host) | API REST principal de TusViajes. |
| **postgres** | `LoadBalancer` | `5432` | `5432` | Público (Host) | Base de datos PostgreSQL 16 accesible para clientes externos. |
| **flights-backend** | `ClusterIP` | *N/A* | `8081` | Interno (Clúster) | Microservicio privado de vuelos, solo consultado por `tusviajes-backend`. |

---

## Estructura del Repositorio

Cada aplicación es **autocontenida** (incluye su propio `ConfigMap`, `Secret`, `Deployment` y `Service`) para poder gestionarse e inspeccionarse de forma independiente en **Argo CD**.

```text
kube/
├── argocd/
│   ├── root-app.yaml              # App of Apps: vincula las 4 aplicaciones de una sola vez
│   └── apps/
│       ├── postgres.yaml          # Application de Argo CD -> postgres/
│       ├── flights-backend.yaml   # Application de Argo CD -> flights-backend/
│       ├── tusviajes-backend.yaml # Application de Argo CD -> tusviajes-backend/
│       └── tusviajes-frontend.yaml# Application de Argo CD -> tusviajes-frontend/
├── postgres/
│   ├── configMap.yaml             # postgres-config (POSTGRES_DB)
│   ├── secret.yaml                # postgres-secret (usuario y contraseña)
│   ├── deployment.yaml            # Deployment de PostgreSQL 16
│   └── service.yaml               # Service LoadBalancer :5432
├── flights-backend/
│   ├── configMap.yaml             # flights-backend-config (JDBC, Flyway, timezone)
│   ├── secret.yaml                # flights-backend-secret (credenciales BD)
│   ├── deployment.yaml            # Deployment de flights-backend (espera a postgres)
│   └── service.yaml               # Service ClusterIP :8081 (privado)
├── tusviajes-backend/
│   ├── configMap.yaml             # tusviajes-backend-config (JDBC, URL flights-backend, timezone)
│   ├── secret.yaml                # tusviajes-backend-secret (credenciales BD y bootstrap)
│   ├── deployment.yaml            # Deployment de tusviajes-backend (espera a postgres y flights-backend)
│   └── service.yaml               # Service LoadBalancer :8080
├── tusviajes-frontend/
│   ├── configMap.yaml             # tusviajes-frontend-config (Nginx SPA + proxy /api/)
│   ├── deployment.yaml            # Deployment de tusviajes-frontend
│   └── service.yaml               # Service LoadBalancer :5173
├── .gitignore
└── README.md
```

---

### Prerrequisitos
* Docker Desktop con soporte de **Kubernetes habilitado**.
* `kubectl` disponible en el path de la terminal.

### 1. Aplicar los manifiestos de las aplicaciones
Desde la raíz del repositorio `kube`:
```powershell
kubectl apply -f postgres/ -f flights-backend/ -f tusviajes-backend/ -f tusviajes-frontend/
```

### 2. Verificar el estado de los recursos
```powershell
kubectl get pods,svc
```
Todos los pods deben reportar `1/1 Running`:
```text
NAME                                  READY   STATUS    RESTARTS   AGE
flights-backend-xxxxxxxxxx-xxxxx      1/1     Running   0          45s
postgres-xxxxxxxxxx-xxxxx             1/1     Running   0          45s
tusviajes-backend-xxxxxxxxxx-xxxxx    1/1     Running   0          45s
tusviajes-frontend-xxxxxxxxxx-xxxxx   1/1     Running   0          45s
```

### 3. Puntos de Acceso
* **Frontend Web:** [http://localhost:5173](http://localhost:5173)
* **Backend API REST:** [http://localhost:8080/api/countries](http://localhost:8080/api/countries)
* **Base de datos (DataGrip/DBeaver):** `localhost:5432`, base `postgres`, usuario `admin`, clave `password`.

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

# Desmantelar todos los recursos desplegados manualmente
kubectl delete -f tusviajes-frontend/ -f tusviajes-backend/ -f flights-backend/ -f postgres/
```
