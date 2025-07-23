# Arquitectura de Infraestructura — Plataforma de Microservicios

## 1. Visión general

| Capa              | Tecnología principal                  | Plataforma de **cómputo** | Contenedores |
|-------------------|---------------------------------------|----------------------------|--------------|
| **Frontend**       | React (Vite) / Azure Static Web Apps | Azure                      | —            |
| **API Gateway**    | Spring Cloud Gateway + JWT           | VM en **Azure**            | Docker       |
| **Microservicios** | Spring Boot 3                        | 1 VM Azure *por* servicio  | —            |
| **Persistencia**   | MySQL 8 (una por MS) / Redis         | Misma VM del servicio      | Docker       |
| **Mensajería**     | Kafka 3 (cluster de 1 nodo dev)      | VM Azure dedicada          | Docker       |

> En esta arquitectura, cada microservicio es desplegado directamente como un `.jar` ejecutable mediante Java. No usamos contenedores para los microservicios; sólo para bases de datos y servicios auxiliares como Redis o Kafka.

---

## 2. Frontend — Azure Static Web Apps

- **Repositorio**: `/frontend` con pipeline de CI/CD que realiza el _build_ y despliegue al branch *production*.
- **Dominio público**: [`https://victorious-water-0ec758310.2.azurestaticapps.net`](https://victorious-water-0ec758310.2.azurestaticapps.net)
- **Outbound**: todo el tráfico sale por **HTTPS (8280)** hacia el API Gateway.

---

## 3. API Gateway (Spring Cloud Gateway + JWT)

| Puerto       | Protocolo | Propósito                                   |
|--------------|-----------|----------------------------------------------|
| **8280/TCP** | HTTPS     | Entrada externa desde Frontend / clientes    |
| **8080/TCP** | HTTP      | Salida a los microservicios                  |

- Autenticación con **JWT** firmado; claves gestionadas mediante variables de entorno.
- Filtros de *rate-limiting*, *CORS* y *circuit-breaker* (Resilience4j).
- Despliegue: contenedor Docker en una **VM Linux Azure** (2 vCPU, 4 GiB).
- **Acceso de red restringido**: solo esta VM tiene permisos de salida hacia los microservicios.
- **Despliegue continuo**: GitHub Actions hace **SSH a la VM Azure**, reinicia el contenedor con la nueva imagen.

---

## 4. Microservicios (MS) en Azure

| Servicio              | VM Azure       | Puertos expuestos                  |
|-----------------------|----------------|------------------------------------|
| **UserService**        | Standard B1s   | `8080` (HTTP), `3336` (MySQL)      |
| **InterviewService**   | Standard B1s   | `8080`, `3336`                     |
| **OfferJobService**    | Standard B1s   | `8080`, `3336`                     |
| **NotificationService**| Standard B1s   | `8080`                             |
| **StreamingService**   | Standard B1s   | `8080`, `6379` (Redis)             |
| **CodeService**        | Standard B1s   | `8086` (HTTP), `3336`              |

- Arquitectura **hexagonal**: `Controller → Service → ServiceImpl → Model → Repository → DB`.
- **Observabilidad**: Spring Boot Actuator (`/actuator/*`), logs estructurados en JSON.
- **Despliegue continuo**: desde GitHub Actions vía **SSH directo a las VMs**, subiendo el `.jar` y reiniciando el proceso manualmente con `nohup`.

---

## 5. Bases de datos

- **MySQL 8 (`3336/TCP`)**
  - Un contenedor por microservicio.
  - Datos persistidos en volumen montado (`/var/lib/mysql-<ms>`).
  - No hay replicación; modelo simple de datos por microservicio.

- **Redis 6 (`6379/TCP`)**
  - Solo usado por `StreamingService`.
  - Configurado sin *append-only* para rendimiento en dev.

---

## 6. Kafka (`9092/TCP`)

- Contenedor Docker único ejecutado en VM dedicada (`KafkaService`).
- **Topics definidos**:

  | Topic              | Productor         | Consumidor          |
  |--------------------|-------------------|----------------------|
  | `interview.events` | InterviewService  | NotificationService  |
  | `offer.filled`     | OfferJobService   | InterviewService     |

- Zookeeper embebido para desarrollo.
- Posible migración a **Event Hubs o Kafka en AKS** en producción.

---

## 7. CI/CD

### Flujo para microservicios

Usamos GitHub Actions para desplegar directamente los servicios:

por ejemplo

```yaml
name: Deploy Code Service to Azure VM

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Build with Maven
        run: mvn clean package -DskipTests

      - name: Copy JAR to Azure VM
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.CODE_SERVER_HOST }}
          username: ${{ secrets.CODE_SERVER_USER }}
          password: ${{ secrets.CODE_SERVER_PASSWORD }}
          source: target/code-service-0.0.1-SNAPSHOT.jar
          target: /opt/codeServer/

      - name: Restart Code Service on Azure VM
        uses: appleboy/ssh-action@v0.1.10
        with:
          host: ${{ secrets.CODE_SERVER_HOST }}
          username: ${{ secrets.CODE_SERVER_USER }}
          password: ${{ secrets.CODE_SERVER_PASSWORD }}
          script: |
            echo "🛑 Killing any process on port 8086..."
            fuser -k 8086/tcp || true

            echo "🧹 Removing previous .jar..."
            rm -f /opt/codeServer/code-service-0.0.1-SNAPSHOT.jar

            echo "📦 Moving new .jar..."
            mv /opt/codeServer/target/code-service-0.0.1-SNAPSHOT.jar /opt/codeServer/code-service-0.0.1-SNAPSHOT.jar

            echo "🚀 Starting code service with nohup..."
            nohup java -jar /opt/codeServer/code-service-0.0.1-SNAPSHOT.jar > /opt/codeServer/app.log 2>&1 &

            echo "📄 Showing last 50 lines of app.log..."
            sleep 5
            tail -n 50 /opt/codeServer/app.log
