# ✅ Seguridad y Redes

## 1. Arquitectura de Red en Azure

- Toda la infraestructura de **microservicios** está desplegada en **Azure App Services**, dentro de una **red virtual (VNet)** 
- El **cliente (React)** está hospedado en **Azure Static Web Apps**, el cual se comunica únicamente con el **API Gateway** mediante HTTPS.
- El **API Gateway** (implementado con **Spring Cloud Gateway**) funciona como **único punto de entrada**, gestionando la comunicación entre el cliente y los microservicios internos.
- La comunicación entre servicios está restringida dentro de la VNet, evitando exposición pública directa.

## 2. Control de Acceso

- Cada **microservicio** solo acepta peticiones **provenientes del API Gateway**, garantizando así control total del tráfico.
- El **API Gateway** restringe el acceso exclusivamente a peticiones provenientes del dominio:

https://apigateway-b8exa0bnakh6bvhx.canadacentral-01.azurewebsites.net

- Se implementa **autenticación y autorización mediante JWT**, los cuales son validados en el Gateway antes de reenviar solicitudes a servicios internos.

## 3. Seguridad en enlaces de entrevistas

- Las URLs para enlaces de entrevistas están **doblemente encriptadas**, usando un algoritmo con **firma personalizada**.
- Cada enlace incluye un **timestamp** que:
- Verifica la identidad de quien accede.
- Garantiza que el enlace no ha expirado.
- Previene accesos no autorizados o interceptados.

## 4. Certificados y Cifrado

- Todas las conexiones externas utilizan **HTTPS con certificados válidos y actualizados**.
- El tráfico entre servicios se mantiene dentro de la **red privada**, reduciendo la exposición a ataques externos.

## 5. Bases de Datos y Mensajería

- Cada microservicio administra su propia base de datos **MySQL dockerizada** alojada en **Azure Container Instances** o **Azure VMs** conectadas a la VNet.
- No existe una base de datos compartida entre servicios, promoviendo el **principio de autonomía y encapsulamiento**.
- Se utiliza **Kafka** como sistema de mensajería, aislado en la red interna.

## 6. Reglas de Seguridad de Red

- Se definen reglas de **NSG (Network Security Groups)** para limitar el tráfico:
- **Entradas (Ingress):** solo se permiten puertos específicos (`8080`, `8280`, `9092`, `3306`, `6379`) desde IPs o dominios autorizados.
- **Salidas (Egress):** habilitadas para dependencias externas como APIs o proveedores.

---

# 🚀 Escalabilidad y Calidad

## Microservicios y Escalabilidad

- La arquitectura está basada en **microservicios**, lo que permite:
- Escalabilidad **horizontal** (por servicio) según la carga.
- Despliegues independientes sin afectar el sistema global.
- Aislamiento de fallos y facilidad de mantenimiento.
- Cada microservicio puede escalar automáticamente usando las capacidades de **Azure App Service Plan** o **AKS (Kubernetes)**.

## Otros Criterios de Calidad

- **Desacoplamiento:** cada componente es independiente, facilitando evolución continua.
- **Automatización:** despliegues CI/CD automatizados con GitHub Actions o Azure Pipelines.
- **Resiliencia:** uso de patrones como circuit breakers, timeouts y retries para evitar fallos en cascada.
- **Seguridad:** tokens, aislamiento de red, cifrado en tránsito y en reposo, autenticación robusta.
