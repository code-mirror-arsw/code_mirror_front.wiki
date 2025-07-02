# 🧠 Gestión Ágil del Proyecto – Metodología Scrum

Este proyecto se desarrolla bajo la metodología **Scrum**, enfocada en la entrega iterativa e incremental de valor. se va a trabajar  en ciclos definidos llamados **sprints**, cada uno con entregables funcionales y validación continua.

---

## 🧩 Épicas

Las historias de usuario han sido organizadas en **épicas** para facilitar la planificación y visualización de funcionalidades relacionadas. Cada épica agrupa una serie de historias con un objetivo común.

| Épica | Descripción |
|-------|-------------|
| 🛡️ Autenticación y Seguridad | Control de acceso, roles, sesiones, y manejo de identidad. |
| 📢 Gestión de Ofertas | Creación, visualización, y postulación de ofertas laborales. |
| 🎥 Entrevistas Grupales | Gestión, programación y ejecución de entrevistas colaborativas. |
| 📨 Notificaciones y Seguimiento | Comunicación por correo de eventos relevantes. |
| 👨‍💻 Evaluación Técnica | Evaluación automatizada y visualización del perfil del candidato. |

---

## 🗓️ Planificación de Sprints

El proyecto se divide en **3 sprints** de **3 semanas** cada uno:

| Sprint | Estado | Objetivo principal |
|--------|--------|--------------------|
| Sprint 1 | ✅ Finalizado | Login, publicación de ofertas, postulaciones. |
| Sprint 2 | 🔄 En progreso | Entrevistas grupales, sala colaborativa y notificaciones. |
| Sprint 3 | ⏳ Pendiente | Evaluación automática y mejoras técnicas finales. |

---

## 🧩 Épicas y sus Historias de Usuario

### 🛡️ Épica: Autenticación y Seguridad

- Historia #1: Login con roles diferenciados
- Historia #8: Acceder a sala privada

---

### 📢 Épica: Gestión de Ofertas

- Historia #2: Publicar una oferta
- Historia #3: Visualizar nuevas ofertas en tiempo real
- Historia #4: Postularse a una oferta
- Historia #5: Aceptar candidatos y agruparlos
- Historia #6: Filtro automático de candidatos según perfil

---

### 🎥 Épica: Entrevistas Grupales

- Historia #7: Programar entrevistas
- Historia #9: Sala colaborativa con código y audio en tiempo real

---

### 📨 Épica: Notificaciones y Seguimiento

- Historia #10: Envío de notificaciones automáticas

---

### 👨‍💻 Épica: Evaluación Técnica

- Historia #11: Evaluar automáticamente el código
- Historia #12: Visualizar el perfil técnico del candidato

---

## ✅ Criterios de Calidad

- Todas las historias están cubiertas con **criterios de aceptación verificables**.
- Las funcionalidades están priorizadas por valor al usuario.
- Los entregables de cada sprint son **funcionales y probados**.
- Se utilizan **tokens JWT**, validación por rol, restricciones por horario y enlaces encriptados.
- Cada microservicio solo acepta solicitudes del API Gateway.

---

## 🛠️ Herramientas y Proceso

- Seguimiento en [Jira/Trello/Notion] *(según el que uses)*.
- Revisión diaria (Daily Scrum).
- Planificación de sprint y retrospectiva cada 3 semanas.
- Pull Requests con revisión obligatoria y pruebas unitarias.


## descripcion de cada historia de usuario


---
## 🧠 Historias de Usuario

---

### 🔹 Historia #1: Login con roles diferenciados

**Como** usuario del sistema  
**Quiero** iniciar sesión según mi rol (entrevistador o entrevistado)  
**Para** acceder a las funcionalidades específicas de mi perfil

**Criterios de aceptación**:
- [ ] Formulario de login con campos de email y contraseña.
- [ ] El sistema debe identificar automáticamente el rol del usuario al iniciar sesión.
- [ ] Redirección al dashboard correspondiente según el rol.
- [ ] Mensajes de error claros para credenciales incorrectas o inexistentes.
- [ ] Autenticación segura (por ejemplo, token JWT o sesiones cifradas).
- [ ] No permitir el acceso a funcionalidades fuera del rol del usuario autenticado.


---

### 🔹 Historia #2: Publicar una oferta

**Como** entrevistador  
**Quiero** poder crear una oferta de trabajo  
**Para** que los candidatos puedan postularse

**Criterios de aceptación**:
- [ ] Formulario para crear oferta con campos requeridos.
- [ ] Oferta visible públicamente para usuarios autenticados.
- [ ] La oferta debe permitir número máximo de postulantes.

---

### 🔹 Historia #3: Visualizar nuevas ofertas en tiempo real

**Como** entrevistado  
**Quiero** ver en tiempo real las nuevas ofertas que publican los entrevistadores  
**Para** poder postularme rápidamente a oportunidades relevantes

**Criterios de aceptación**:
- [ ] Visualización automática de nuevas ofertas sin necesidad de recargar la página.
- [ ] Las ofertas deben incluir título, descripción, tecnologías requeridas y límite de postulantes.
- [ ] Las ofertas nuevas deben destacarse temporalmente (ej. con un indicador de “nueva”).


---

### 🔹 Historia #4: Postularse a una oferta

**Como** candidato  
**Quiero** postularme a una oferta  
**Para** participar en una posible entrevista

**Criterios de aceptación**:
- [ ] Visualización de ofertas activas.
- [ ] Botón de postulación visible si no me he postulado.
- [ ] Notificación de postulación enviada por correo.

---

### 🔹 Historia #5: Aceptar candidatos y agruparlos

**Como** entrevistador  
**Quiero** aceptar postulantes y agruparlos automáticamente  
**Para** organizar entrevistas de manera eficiente

**Criterios de aceptación**:
- [ ] Lista de candidatos postulados.
- [ ] Botón para aceptar postulantes.
- [ ] Agrupación automática por bloques de 4 (o cantidad definida).

---

### 🔹 Historia #6: Filtro automático de candidatos según perfil

**Como** entrevistador  
**Quiero** aplicar filtros automáticos según hoja de vida y perfil técnico  
**Para** reducir revisiones manuales innecesarias

**Criterios de aceptación**:
- [ ] Importar CV o vincular LinkedIn/GitHub.
- [ ] Filtrar por tecnologías, experiencia, idiomas, ubicación.
- [ ] Visualizar candidatos filtrados y descartados.

---

### 🔹 Historia #7: Programar entrevistas

**Como** entrevistador  
**Quiero** programar fecha y hora para entrevistas grupales  
**Para** asegurar la organización de las sesiones

**Criterios de aceptación**:
- [ ] Selección de fechas y horarios.
- [ ] Asignación de grupo a un horario específico.
- [ ] Envío de notificación a los participantes.

---

### 🔹 Historia #8: Acceder a sala privada

**Como** candidato aceptado  
**Quiero** acceder a una sala privada de entrevista  
**Para** participar en la sesión asignada

**Criterios de aceptación**:
- [ ] Link único por sala/grupo generado automáticamente.
- [ ] Acceso limitado solo a los miembros de la sala.
- [ ] Restricción por horario de sesión.

---

### 🔹 Historia #9: Sala colaborativa con código y audio en tiempo real

**Como** entrevistador  
**Quiero** interactuar con candidatos en una sala virtual con código y audio en tiempo real  
**Para** evaluar habilidades técnicas de forma grupal y dinámica

**Criterios de aceptación**:
- [ ] Editor colaborativo funcional en la sala.
- [ ] Transmisión de audio grupal con WebRTC.
- [ ] Interfaz fluida para todos los miembros.
- [ ] Sesión segura y moderable por el entrevistador.

---

### 🔹 Historia #10: Envío de notificaciones automáticas

**Como** sistema  
**Quiero** enviar notificaciones por correo en eventos importantes  
**Para** mantener informados a los usuarios

**Criterios de aceptación**:
- [ ] Enviar correos de aceptación y rechazo.
- [ ] Aviso cuando falta 1 hora y 10 minutos para la entrevista.
- [ ] Confirmación de registro y postulación.

---

### 🔹 Historia #11: Evaluar automáticamente el código

**Como** entrevistador  
**Quiero** que el sistema ejecute y valide código automáticamente  
**Para** facilitar la evaluación técnica de candidatos

**Criterios de aceptación**:
- [ ] Envío de código desde el editor.
- [ ] Evaluación en un contenedor con test predefinidos.
- [ ] Retroalimentación inmediata al entrevistador.

---

### 🔹 Historia #12: Visualizar el perfil técnico del candidato

**Como** entrevistador  
**Quiero** consultar el perfil técnico de los candidatos  
**Para** tomar decisiones informadas durante la selección

**Criterios de aceptación**:
- [ ] Acceso directo a CV, LinkedIn, GitHub.
- [ ] Vista organizada y clara del perfil.
- [ ] Posibilidad de descargar o guardar el perfil.



## Planeación en azure devops

https://dev.azure.com/santiagocoronado-p/code%20mirror/_settings/serviceHooks
