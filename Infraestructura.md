# Arquitectura de Infraestructura — Plataforma de Microservicios

## 1. Visión general

| Capa | Tecnología principal | Plataforma de **cómputo** | Contenedores |
|------|---------------------|---------------------------|--------------|
| **Frontend** | React (Vite) &nbsp;/ Azure Static Web Apps | Azure | — |
| **API Gateway** | Spring Cloud Gateway + JWT | VM EC2 (AWS) | Docker |
| **Microservicios** | Spring Boot 3 | 1 VM EC2 *por* servicio | Docker |
| **Persistencia** | MySQL 8 (una instancia por MS) / Redis | Misma VM del servicio | Docker |
| **Mensajería** | Kafka 3 (cluster de 1 nodo para dev) | VM EC2 dedicada | Docker |

> Cada elemento expuesto en la tabla se ejecuta dentro de un **contenedor Docker**; la VM hospeda únicamente el contenedor (o contenedores auxiliares) de su servicio.

---

## 2. Frontend — Azure Static Web Apps

- **Repositorio**: `/frontend` con pipeline de CI/CD que hace _build_ y despliega al branch *production*.
- **Dominio público**: No desplegado todavia
- **Outbound**: todo el tráfico sale por **HTTPS (8080)** hacia el API Gateway.

---

## 3. API Gateway (Spring Cloud Gateway + JWT)

| Puerto | Protocolo | Propósito |
|--------|-----------|-----------|
| **8280/TCP** | HTTPS | Entrada externa desde Frontend / clientes |
| **8080/TCP** | HTTP (interna) | Salida a los microservicios |

- Autenticación con **JWT** firmado; claves en **AWS Secrets Manager**.
- Filtros de *rate‑limiting*, *CORS* y *circuit‑breaker* (Resilience4j).
- Despliegue: contenedor Docker en una VM t3.small (2 vCPU, 2 GiB).

---

## 4. Microservicios (MS) en AWS EC2

| Servicio | VM sugerida | Puertos expuestos |
|----------|-------------|-------------------|
| **UserService** | t3.small | `8080` (HTTP), `3336` (MySQL) |
| **InterviewService** | t3.small | `8080`, `3336` |
| **OfferJobService** | t3.small | `8080`, `3336` |
| **NotificationService** | t3.micro | `8080` |
| **StreamingService** | t3.small | `8080`, `6379` (Redis) |
| **CodeService** | t3.small | `8080`, `3336` |

- **Hierarquía hexagonal** interna: *Controller → Service → ServiceImpl → Model → Repository → DB*.
- Build &amp; run con **Jib** → imágenes livianas basadas en `eclipse‑temurin:21‑jre`.
- **Observabilidad**: Spring Boot Actuator en `/actuator/*`; logs JSON a CloudWatch.

---

## 5. Bases de datos

- **MySQL 8 (3336/TCP)**  
  - Un contenedor independiente **por** microservicio.  
  - Volumen persistente en EBS (`/var/lib/mysql‑<ms>`).  
  - Replicación no necesaria inicialmente (monolínea de datos).

- **Redis 6 (6379/TCP)**  
  - Usado sólo por *StreamingService* para colas y caché efímero.  
  - Configuración en modo *append‑only* deshabilitada para rendimiento.

---

## 6. Kafka (9092/TCP)

- Contenedor único en una VM t3.small dedicada (`KafkaService`).  
- **Topics** mínimos:

  | Topic | Productor | Consumidor |
  |-------|-----------|-----------|
  | `interview.events` | InterviewService | NotificationService |
  | `offer.filled`     | OfferJobService  | InterviewService    |

- Zookeeper embebido para entorno de desarrollo; escalar a MSK en producción.

---


## 7. CI/CD 

1. **GitHub Actions**  
   - Build de contenedores; push a **Amazon ECR**.  
   - Despliegue a EC2 vía **AWS CodeDeploy** (rolling update).


---

Diagrama de infrastructura:
https://app.diagrams.net/?src=about#G1a9TzZ_1vHQhO2UbQIYX_ac_klmSKoY1Z#%7B%22pageId%22%3A%22UwSg3yvzD6RNjr8wR05G%22%7D

