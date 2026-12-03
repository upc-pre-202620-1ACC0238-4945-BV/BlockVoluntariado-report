<div align="center">

<img src="assets/md-images-front-matter/upc-logo-transparente.png" width="52"></img><br>

Universidad Peruana de Ciencias Aplicadas<br>
Carrera de Ingeniería de Software<br><br>

<strong>1ACC0238</strong><br>
<strong>Aplicaciones para Dispositivos Móviles</strong><br>
<strong>NRC</strong> <strong>4945</strong><br>
<strong>Informe de Trabajo Final (TB2)</strong><br>
Docente<br>
<strong>Jorge Luis Mayta Guillermo</strong><br>
Equipo<br>
<strong>BlockVoluntariado</strong><br><br>

Proyecto<br>
<strong>BlockVoluntariado</strong><br><br>

<strong>Integrantes</strong>

<table>
  <thead>
    <tr>
      <th>Código</th>
      <th>Apellidos y Nombres</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>U20241e014</td>
      <td>Cabrejos Chocco, Diego Alexander</td>
    </tr>
    <tr>
      <td>U20241e179</td>
      <td>Tavara Correa, Sebastian Oswaldo</td>
    </tr>
    <tr>
      <td>U20241e107</td>
      <td>Tuncar Vila, Ghorghet Saul</td>
    </tr>
  </tbody>
</table>

<strong>Período 202620</strong><br><br>

<strong>Diciembre 2026</strong>
</div>
<div style="page-break-after: always;"></div>

## Registro de Versiones del Informe
| Versión | Fecha | Autor(es) | Descripción de Modificación |
| :---: | :---: | :--- | :--- |
| **3.2** | 02/12/2026 | Todos los integrantes | **Auditoría Integral de Consistencia TB2:** Alineación transversal entre el código fuente real (Backend Spring Boot `4.0.6`, Android Kotlin/Room3, Flutter/iOS Cupertino/`sqflite` y Landing Page `index.html`/`js/i18n.js`) y el informe; cierre estricto de alcance en `ROLE_STUDENT` y `ROLE_ORGANIZATION` (retirando `ROLE_ADMIN` y empresas); reconstrucción de las 50 User Stories implementadas (`HU01`–`HU50`), Technical Stories (`TS01`–`TS05`), Spike Stories (`SPK01`–`SPK03`) y Product Backlog priorizado con asignación de Sprints; sincronización de contratos OpenAPI (`49` rutas / `57` operaciones HTTP), commits reales de Sprint 1–3, esquemas de persistencia (`13` tablas MySQL + `Room3` + `sqflite`) y numeración secuencial de figuras. |
| **3.1** | 02/12/2026 | Todos los integrantes | **Cierre Técnico Final TB2:** Actualización de despliegue productivo a **Render (Docker)** y **Aiven for MySQL (SSL)** (`https://blockvoluntariado-api.onrender.com`); documentación de workflows CI/CD con **Firebase App Distribution** para Android y Flutter/iOS; incorporación de nuevas funcionalidades de backend (perfil ONG, DNI de estudiante, reserva/liberación de vacantes, cancelación, notificaciones automáticas, evaluaciones), Android e iOS (centro de notificaciones con polling y alertas `.ogg`/`.caf`, gestión de proyectos ONG, distritos del Perú, cálculo de horas); actualización de resultados reales ejecutados (`18` tests Backend, `19` tests Android, `20` tests Flutter/iOS); ampliación de Análisis Competitivo (`2.1.1`), Arquitectura de Información (`3.1.2`), fuentes Q1/Q2 clasificadas según Anexo G, diagramas PlantUML y correcciones del Anexo F. |
| **3.0** | 01/12/2026 | Todos los integrantes | **Entrega Oficial Trabajo Final (TB2):** Levantamiento integral de las 15 observaciones de AV2; integración de almacenamiento local (`Room3` en Android y `sqflite` en Flutter), recursos del dispositivo (GPS + Cámara QR con ML Kit y ZXing), mapas OpenStreetMap + Nominatim, firma HMAC-SHA256 en certificados, pruebas automatizadas en Backend (17 JUnit5 + Cucumber BDD) y Android (13 JUnit4), Flat UI sin emojis, i18n `en_US` por defecto, Términos ACM/IEEE y CIP, Sprint 3 y Team Performance Report. |
| **2.1** | 07/11/2026 | Todos los integrantes | **Entrega Avance 2 (AV2):** Incorporación de incrementos iniciales del Sprint 2 en Flutter/iOS, seguimiento de trazabilidad y registro preliminar de evidencias de repositorio. |
| **2.0** | 09/10/2026 | Todos los integrantes | **Entrega Oficial Trabajo Parcial (TB1):** Orden alfabético de carátula; reestructuración formal del Student Outcome 7; Bounded Context Canvases; Domain Message Flow Modelling; Context Mapping; diagramas C4; normalización de títulos UI/UX y evidencias del Sprint 1. |
| **1.1** | 08/10/2026 | Equipo BlockVoluntariado | **Revisión de observaciones AV1:** Presentación, trazabilidad de historias, fases de EventStorming, flujos de mensajes y canvases preliminares. |
| **1.0** | 18/09/2026 | Todos los integrantes | **Entrega Oficial Hito 1 (AV1):** Consolidación inicial de Student Outcome 7, Objetivos SMART, EventStorming, Impact Mapping, Product Backlog, diseño DDD, C4 y esquema MySQL. |

## Project Report Collaboration Insights

El presente informe ha sido desarrollado de forma colaborativa continua mediante el repositorio oficial de GitHub del equipo:
* **Repositorio del Project Report:** [https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-report](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-report)

El flujo de trabajo se fundamenta en la adopción de **GitFlow Workflow** y el estándar **Conventional Commits** en los cinco repositorios de la organización (`platform`, `android`, `iOS`, `website` y `report`):
- **Rama `main`:** Aloja versiones estables de entregas cerradas (`AV1`, `TB1`, `TB2`) y sitios publicados.
- **Rama `develop`:** Rama de integración continua donde convergen las contribuciones validadas mediante Pull Requests con revisión entre pares (*peer review*).
- **Ramas de trabajo individual y funcional:** Ramas de especialidad (`feature/*`, `dev/*`) distribuidas entre Diego Cabrejos, Sebastian Tavara (Team Leader) y Ghorghet Tuncar.

A lo largo de todo el ciclo hasta el Trabajo Final (TB2), el equipo consolidó commits firmados por los tres integrantes en cada repositorio asegurando trazabilidad completa entre requisitos, código, pruebas e informe.

<div style="page-break-before: always;"></div>

## Contenido

- [Student Outcome](#student-outcome)
- [Objetivos SMART](#objetivos-smart)
- [Capítulo I: Presentación](#capítulo-i-presentación)
  - [1.1. Startup Profile](#11-startup-profile)
    - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
    - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
  - [1.2. Solution Profile](#12-solution-profile)
    - [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
    - [1.2.2. Lean UX Process](#122-lean-ux-process)
  - [1.3. Segmentos objetivo](#13-segmentos-objetivo)
- [Capítulo II: Requirements Development and Software Solution Design](#capítulo-ii-requirements-development-and-software-solution-design)
  - [2.1. Competidores](#21-competidores)
    - [2.1.1. Análisis competitivo](#211-análisis-competitivo)
    - [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
  - [2.2. Entrevistas](#22-entrevistas)
    - [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
    - [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
    - [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
  - [2.3. Needfinding](#23-needfinding)
    - [2.3.1. User Personas](#231-user-personas)
    - [2.3.2. User Task Matrix](#232-user-task-matrix)
    - [2.3.3. User Journey Mapping](#233-user-journey-mapping)
    - [2.3.4. Empathy Mapping](#234-empathy-mapping)
    - [2.3.5. Big Picture EventStorming](#235-big-picture-eventstorming)
    - [2.3.6. Ubiquitous Language](#236-ubiquitous-language)
  - [2.4. Requirements specification](#24-requirements-specification)
    - [2.4.1. User Stories, Technical Stories & Spike Stories](#241-user-stories-technical-stories--spike-stories)
    - [2.4.2. Impact Mapping](#242-impact-mapping)
    - [2.4.3. Product Backlog](#243-product-backlog)
  - [2.5. Strategic-Level Domain-Driven Design](#25-strategic-level-domain-driven-design)
    - [2.5.1. EventStorming](#251-eventstorming)
      - [2.5.1.1. Candidate Context Discovery](#2511-candidate-context-discovery)
      - [2.5.1.2. Domain Message Flow Modelling](#2512-domain-message-flow-modelling)
      - [2.5.1.3. Bounded Context Canvases](#2513-bounded-context-canvases)
    - [2.5.2. Context Mapping](#252-context-mapping)
    - [2.5.3. Software Architecture](#253-software-architecture)
      - [2.5.3.1. Software Architecture Context Level Diagrams](#2531-software-architecture-context-level-diagrams)
      - [2.5.3.2. Software Architecture Container Level Diagrams](#2532-software-architecture-container-level-diagrams)
      - [2.5.3.3. Software Architecture Deployment Diagrams](#2533-software-architecture-deployment-diagrams)
  - [2.6. Tactical-Level Domain-Driven Design](#26-tactical-level-domain-driven-design)
    - [2.6.1. Bounded Context: Volunteering Management Core](#261-bounded-context-volunteering-management-core)
    - [2.6.2. Bounded Contexts Complementarios Implementados en el Ecosistema](#262-bounded-contexts-complementarios-implementados-en-el-ecosistema)
- [Capítulo III: Solution UI/UX Design](#capítulo-iii-solution-uiux-design)
  - [3.1. Product design](#31-product-design)
    - [3.1.1. Style Guidelines](#311-style-guidelines)
    - [3.1.2. Information Architecture](#312-information-architecture)
      - [3.1.2.1. Organization Systems](#3121-organization-systems)
      - [3.1.2.2. Labelling Systems](#3122-labelling-systems)
      - [3.1.2.3. SEO Tags and Meta Tags](#3123-seo-tags-and-meta-tags)
      - [3.1.2.4. Searching Systems](#3124-searching-systems)
      - [3.1.2.5. Navigation Systems](#3125-navigation-systems)
    - [3.1.3. Landing Page UI Design](#313-landing-page-ui-design)
      - [3.1.3.1. Landing Page Wireframe](#3131-landing-page-wireframe)
      - [3.1.3.2. Landing Page Mock-up](#3132-landing-page-mock-up)
    - [3.1.4. Mobile Applications UX/UI Design](#314-mobile-applications-uxui-design)
      - [3.1.4.1. Mobile Applications Wireframes](#3141-mobile-applications-wireframes)
      - [3.1.4.2. Mobile Applications Wireflow Diagrams](#3142-mobile-applications-wireflow-diagrams)
      - [3.1.4.3. Mobile Applications Mock-ups](#3143-mobile-applications-mock-ups)
      - [3.1.4.4. Mobile Applications User Flow Diagrams](#3144-mobile-applications-user-flow-diagrams)
      - [3.1.4.5. Mobile Applications Prototyping](#3145-mobile-applications-prototyping)
- [Capítulo IV: Product Implementation & Validation](#capítulo-iv-product-implementation--validation)
  - [4. Product Implementation & Validation](#4-product-implementation--validation)
    - [4.1. Software Configuration Management](#41-software-configuration-management)
      - [4.1.1. Software Development Environment Configuration](#411-software-development-environment-configuration)
      - [4.1.2. Source Code Management](#412-source-code-management)
      - [4.1.3. Source Code Style Guide & Conventions](#413-source-code-style-guide--conventions)
      - [4.1.4. Software Deployment Configuration](#414-software-deployment-configuration)
    - [4.2. Landing Page & Mobile Application Implementation](#42-landing-page--mobile-application-implementation)
      - [4.2.1. Sprint 1](#421-sprint-1)
      - [4.2.2. Sprint 2](#422-sprint-2)
      - [4.2.3. Sprint 3 — Trabajo Final (TB2)](#423-sprint-3--trabajo-final-tb2)
        - [4.2.3.1. Sprint Planning 3](#4231-sprint-planning-3)
        - [4.2.3.2. Aspect Leaders and Collaborators](#4232-aspect-leaders-and-collaborators)
        - [4.2.3.3. Sprint Backlog 3](#4233-sprint-backlog-3)
        - [4.2.3.4. Development Evidence for Sprint 3 Review](#4234-development-evidence-for-sprint-3-review)
        - [4.2.3.5. Testing Suite Evidence for Sprint 3 Review](#4235-testing-suite-evidence-for-sprint-3-review)
        - [4.2.3.6. Execution Evidence for Sprint 3 Review](#4236-execution-evidence-for-sprint-3-review)
        - [4.2.3.7. Services Documentation Evidence for Sprint Review](#4237-services-documentation-evidence-for-sprint-review)
        - [4.2.3.8. Software Deployment Evidence for Sprint Review](#4238-software-deployment-evidence-for-sprint-review)
        - [4.2.3.9. Team Collaboration Insights during Sprint](#4239-team-collaboration-insights-during-sprint)
    - [4.3. Validation Interviews](#43-validation-interviews)
      - [4.3.1. Diseño de Entrevistas de Validación](#431-diseño-de-entrevistas-de-validación)
      - [4.3.2. Registro y Planificación de Pruebas con Usuarios](#432-registro-y-planificación-de-pruebas-con-usuarios)
      - [4.3.3. Evaluaciones Heurísticas](#433-evaluaciones-heurísticas)
    - [4.4. Technical Architecture & Codebase Assessment](#44-technical-architecture--codebase-assessment)
    - [4.5. Team Performance Report](#45-team-performance-report)
- [Conclusiones](#conclusiones)
  - [Conclusiones y recomendaciones](#conclusiones-y-recomendaciones)
- [Video App Validation](#video-app-validation)
- [Video About the product](#video-about-the-product)
- [Video About the team](#video-about-the-team)
- [Glosario](#glosario)
- [Bibliografía](#bibliografía)
- [Anexos](#anexos)

<div style="page-break-before: always;"></div>

## Student Outcome


El curso contribuye al cumplimiento del **Student Outcome ABET: ABET – EAC – Student Outcome 7**:
> **Criterio General:** *La capacidad de adquirir y aplicar nuevos conocimientos según sea necesario, utilizando estrategias de aprendizaje apropiadas.*

En el siguiente cuadro se describen las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC – Student Outcome 7 para las entregas del proyecto:

| Criterio Específico | Acciones Realizadas (Por participante y por entrega) | Conclusiones (Grupales y acumulativas) |
| :--- | :--- | :--- |
| **Criterio 1:**<br>Actualiza conceptos y conocimientos necesarios para su desarrollo profesional y en especial para su proyecto en soluciones de software. | **Cabrejos Chocco, Diego Alexander**<br>• *AV1:* Desarrolló competencias en Needfinding y Lean UX aplicadas a soluciones móviles.<br>• *TB1:* Integró arquitectura declarativa con **Jetpack Compose y Material Design 3** con `StateFlow`.<br>• *AV2:* Consolidó la documentación técnica del Sprint 2, la trazabilidad entre historias de usuario y pruebas, y realizó ajustes de navegación, control de audio de fondo y cierre de sesión en Android.<br>• *TB2:* Aplicó guías **Flat UI sin emojis**, accesibilidad (`a11y`), internacionalización bilingüe (`en_US` / `es_419`), iconografía SVG en la Landing Page, suites automatizadas con **Cucumber 8.1.0 + JUnit 5** en backend y principios éticos ACM/IEEE + CIP en los flujos de registro y términos de servicio.<br><br>**Tavara Correa, Sebastian Oswaldo**<br>• *AV1:* Investigó **Domain-Driven Design (DDD)** estratégico y el modelo C4.<br>• *TB1:* Implementó Web Services RESTful en Spring Boot con Java 21 y OpenAPI/Swagger.<br>• *AV2:* Cerró los flujos funcionales comprometidos de la aplicación Android para el Sprint 2 y habilitó la documentación pública **Swagger/OpenAPI** del backend.<br>• *TB2:* Configuró el despliegue productivo en **Render (Docker) + Aiven for MySQL (SSL)** y los flujos de trabajo CI/CD de **Firebase App Distribution**; implementó firma criptográfica **HMAC-SHA256** del emisor para certificados, reserva/liberación de vacantes, notificaciones con polling y sonido nativo (`.ogg`/`.caf`), persistencia local en Android con **`androidx.room3`** (`AndroidSQLiteDriver`), suite de pruebas unitarias Android (**19 pruebas en 6 suites**) y asumió el liderazgo técnico del equipo (`Team Leader`).<br><br>**Tuncar Vila, Ghorghet Saul**<br>• *AV1:* Investigó normalización en **MySQL 8.0** (3FN) y modelado relacional.<br>• *TB1:* Profundizó en persistencia ORM con Spring Data JPA e Hibernate.<br>• *AV2:* Diseñó e implementó la primera versión navegable de la aplicación multiplataforma **Flutter/iOS**, incorporando autenticación inicial, navegación principal, descubrimiento (`discovery_page`) y formulario de creación de voluntariados.<br>• *TB2:* Evolucionó el cliente **Flutter/iOS** a Cupertino Flat UI con caché SQLite (`sqflite` + `get_it`), integró geolocalización GPS (Haversine), mapas OpenStreetMap + Nominatim, lectura/generación de códigos QR mediante **CameraX + ML Kit + ZXing** y `mobile_scanner`, gestión persistida de perfiles de ONG (`OrganizationsController`), DNI de estudiante, distritos del Perú y evaluaciones recíprocas. | **Conclusiones Grupales sobre el Criterio 1:**<br>1. El equipo demostró solvencia para transformar documentación oficial (Android Room3, Google ML Kit, OpenStreetMap Nominatim, Flutter Cupertino, Spring Security, Cucumber BDD, Render y Aiven MySQL) en incrementos comprobables de software.<br>2. La evolución entre AV1, TB1, AV2 y TB2 permitió migrar de prototipos estáticos y repositorios en memoria a clientes conectados al backend productivo en Render con persistencia local real, notificaciones con audio nativo y verificación criptográfica. |
| **Criterio 2:**<br>Reconoce la necesidad del aprendizaje permanente para el desempeño profesional y el desarrollo de proyectos en soluciones de software. | **Cabrejos Chocco, Diego Alexander**<br>• *AV1 y TB1:* Reconoce la necesidad de actualización continua en técnicas de descubrimiento de usuarios (Lean UX) y desarrollo declarativo moderno en Jetpack Compose.<br>• *AV2:* Identificó la importancia de actualizar criterios de documentación arquitectónica, trazabilidad de pruebas y refinamiento continuo de la usabilidad móvil.<br>• *TB2:* Reconoce la rápida evolución de los sistemas de diseño móvil y web (Material 3, Cupertino Flat UI sin emojis, i18n accesible), las pruebas de aceptación automatizadas BDD y los códigos éticos (ACM/IEEE y CIP), exigiendo actualización continua en calidad de software.<br><br>**Tavara Correa, Sebastian Oswaldo**<br>• *AV1 y TB1:* Reconoce que el diseño estratégico DDD, la arquitectura C4 y la exposición de servicios RESTful seguros requieren formación constante.<br>• *AV2:* Comprendió la necesidad de evolucionar continuamente la integración móvil-servidor y la documentación viva OpenAPI para respaldar cada incremento.<br>• *TB2:* Reconoce que las prácticas de seguridad de APIs, verificación de integridad documental (SHA-256 + HMAC), infraestructura cloud administrada (Render, Aiven SSL, Firebase App Distribution) y arquitectura desacoplada requieren formación continua para liderar sistemas confiables.<br><br>**Tuncar Vila, Ghorghet Saul**<br>• *AV1 y TB1:* Reconoce la importancia del aprendizaje permanente en modelado relacional 3FN, optimización MySQL y mapeo objeto-relacional con Spring Data JPA.<br>• *AV2:* Asumió la adopción autodidacta de **Flutter y Dart** para iniciar desde cero la aplicación móvil multiplataforma integrada con la API REST.<br>• *TB2:* Reconoce que el desarrollo multiplataforma (Kotlin Compose y Flutter Cupertino), los sensores del dispositivo (GPS, cámara) y la persistencia offline (`Room3`, `sqflite`) evolucionan constantemente y exigen aprendizaje autónomo sostenido. | **Conclusiones Grupales sobre el Criterio 2:**<br>1. Los integrantes comprenden que la ingeniería de software exige aprendizaje permanente ante el retiro o evolución de herramientas y APIs.<br>2. El desarrollo completo de BlockVoluntariado demostró que investigar e integrar tecnologías nuevas (ML Kit QR, Nominatim, HMAC-SHA256, Cucumber, Render + Aiven, Firebase App Distribution) fortalece la autonomía técnica del equipo. |

---
<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

## Objetivos SMART
### 1. Cabrejos Chocco, Diego Alexander
* **Objetivo SMART 1 (Especialización en Desarrollo Android con Kotlin y Compose):**
  * **Declaración:** Completar la especialización oficial **Meta / Google Android Developer Professional Certificate y dominio avanzado de Jetpack Compose** en un plazo de **6 meses** posteriores a la graduación universitaria, dedicando 10 horas semanales a proyectos prácticos en Kotlin, Jetpack Compose, Room, Coroutines y arquitectura modular (sustituyendo la antigua certificación Android retirada por la ruta vigente).
  * **S (Específico):** Completar la ruta certificada de desarrollo Android moderno con Kotlin y arquitectura limpia.
  * **M (Medible):** Aprobar el 100 % de los módulos y el proyecto capstone evaluado con calificación mínima del 85 %.
  * **A (Alcanzable):** Apoyado en la experiencia de codificación nativa en Kotlin del proyecto de curso.
  * **R (Relevante):** Acreditar formalmente competencias de desarrollo móvil moderno vigentes ante la industria global.
  * **T (Temporal):** En un plazo de 6 meses tras culminar los estudios universitarios.
* **Objetivo SMART 2 (Impacto en Experiencia de Usuario y Calidad Móvil):**
  * **Declaración:** Diseñar y publicar en Google Play Store tras la culminación de la etapa universitaria una aplicación móvil nativa con impacto social o educativo que alcance una valoración promedio mínima de **4.5 estrellas** (con al menos 150 reseñas de usuarios) y una tasa de retención a 30 días superior al **25%**, dentro de los primeros **10 meses posteriores al lanzamiento**.
  * **S (Específico):** Desarrollar y lanzar al mercado una app móvil intuitiva, accesible y de alta usabilidad.
  * **M (Medible):** Mantener $\ge 4.5$ estrellas y tasa de retención D30 $\ge 25\%$.
  * **A (Alcanzable):** Aplicando procesos rigurosos de Lean UX y arquitectura reactiva libre de bloqueos de interfaz.
  * **R (Relevante):** Demostrar la capacidad de alinear el valor percibido por el usuario final con ingeniería móvil de primer nivel.
  * **T (Temporal):** Dentro de los primeros 10 meses posteriores al egreso universitario y lanzamiento público.

### 2. Tavara Correa, Sebastian Oswaldo
* **Objetivo SMART 1 (Certificación Cloud & Arquitectura):**
  * **Declaración:** Obtener la certificación oficial **AWS Certified Solutions Architect – Associate** en un lapso no mayor a **6 meses** posteriores a la graduación universitaria, dedicando 10 horas semanales a cursos oficiales y laboratorios prácticos en AWS, con la finalidad de consolidar su perfil profesional en diseño de infraestructuras distribuidas y de alta disponibilidad.
  * **S (Específico):** Aprobar la certificación AWS Certified Solutions Architect - Associate.
  * **M (Medible):** Obtener un puntaje mínimo de 750/1000 en el examen oficial SAA-C03.
  * **A (Alcanzable):** Asignar un horario fijo de 10 horas de autoestudio semanal y desplegar 5 arquitecturas serverless/contenedores en sandbox de AWS.
  * **R (Relevante):** Clave para ejercer el rol de Arquitecto de Software y diseñar sistemas escalables desacoplados.
  * **T (Temporal):** Culminar y certificar dentro de los primeros 6 meses post-titulación.
* **Objetivo SMART 2 (Liderazgo Técnico en Proyectos Móviles):**
  * **Declaración:** Liderar como **Mobile Tech Lead** o **Senior Software Engineer** el diseño e implementación de una aplicación móvil corporativa con Clean Architecture y DDD que logre una cobertura de pruebas unitarias superior al **80%** y cero vulnerabilidades críticas en SonarQube, durante sus primeros **12 meses** en el mercado laboral profesional.
  * **S (Específico):** Liderar el diseño de módulos de software móvil aplicando Clean Architecture y DDD.
  * **M (Medible):** Mantener un *code coverage* $\ge 80\%$ y cumplir con estándares de calidad de código estricto.
  * **A (Alcanzable):** Respaldado en la experiencia adquirida en el curso y en la arquitectura de BlockVoluntariado.
  * **R (Relevante):** Garantizar la mantenibilidad y calidad del software a escala empresarial.
  * **T (Temporal):** En un plazo de 12 meses de ejercicio profesional continuo.

### 3. Tuncar Vila, Ghorghet Saul
* **Objetivo SMART 1 (Certificación Profesional en Bases de Datos):**
  * **Declaración:** Aprobar la certificación internacional **Oracle Certified Professional: MySQL 8.0 Database Administrator** en un plazo máximo de **9 meses** tras graduarse de la universidad, completando un programa de preparación técnica de 8 horas semanales enfocado en indexación InnoDB, particionamiento, replicación y alta disponibilidad.
  * **S (Específico):** Obtener la certificación OCP MySQL 8.0 Database Administrator (Examen 1Z0-908).
  * **M (Medible):** Aprobar el examen oficial con una calificación igual o superior al 80%.
  * **A (Alcanzable):** Cimentado en su experiencia en optimización SQL relacional y laboratorios de administración de bases de datos.
  * **R (Relevante):** Validar internacionalmente competencias técnicas para la administración y tuning de motores de base de datos críticos.
  * **T (Temporal):** Meta a cumplirse dentro de los primeros 9 meses post-graduación.
* **Objetivo SMART 2 (Optimización de Rendimiento Backend y Datos):**
  * **Declaración:** Diseñar y desplegar una arquitectura de base de datos relacional y capa de cacheo en memoria (Redis + MySQL) en un entorno productivo que logre reducir el tiempo promedio de respuesta (*latency*) de transacciones concurrentes en un **35%**, durante sus primeros **12 meses** como ingeniero backend o de datos.
  * **S (Específico):** Optimizar la capa de persistencia y ejecución de queries complejas en producción.
  * **M (Medible):** Disminución medible del 35% en los tiempos de respuesta según métricas de APM (New Relic / Datadog).
  * **A (Alcanzable):** Mediante profiling de consultas lentas, normalización estratégica e indexación balanceada.
  * **R (Relevante):** Generar eficiencia operativa y ahorro en costos de infraestructura cloud.
  * **T (Temporal):** Durante el primer año de ejercicio laboral.

---
<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

# Capítulo I: Presentación
## 1.1. Startup Profile
### 1.1.1. Descripción de la Startup

Es una plataforma móvil y backend en la que estudiantes universitarios tienen la oportunidad de descubrir y participar en actividades de voluntariado publicadas directamente por ONG y fundaciones sociales verificables dentro del sistema. El objetivo principal de la plataforma es centralizar, agilizar y transparentar el acceso a oportunidades de impacto social y su certificación.

### 1.1.2. Perfiles de integrantes del equipo

| **Nombre Completo del integrante**    |   **Descripcion de la carrera**                                   | **Fotografia**                                                         | **Conocimientos y habilidades**
| :------------------------------------ |:-----------------------------------------------------------------|:-----------------------------------------------------------------------|:------------------------------------ |
| Cabrejos Chocco, Diego Alexander      | Ingeniería de Software Universidad Peruana de Ciencias Aplicadas | <img src="assets/md-images-chapter1/diego-cabrejos.jpeg">               | Soy Diego Alexander Cabrejos Chocco estudiante de la carrera de ingeniería de software, actualmente cursando el 6to ciclo, soy una persona sociable, creativa, que trabaja bien en equipo y busco que todo el equipo participe en las actividades activamente. Me adapto rápidamente a la modalidad de trabajo. Mi meta es poder crear y desarrollar proyectos tecnológicos que tengan un impacto positivo y que sean entretenidos. Lo más interesante de la carrera de Software es que cada vez se va expandiendo, y las opciones para poder desarrollar algún proyecto, por más interesante o retador que parezca el tema, permiten innovar dentro del marco legal.
| Tavara Correa, Sebastian Oswaldo      | Ingeniería de Software Universidad Peruana de Ciencias Aplicadas | <img src="assets/md-images-chapter1/sebastian-tavara.jpeg"> | Soy Sebastian Oswaldo Tavara Correa estudiante de la carrera de ingeniería de software, actualmente cursando el 6to ciclo, me considero una persona estudiosa y muy colaborativa al trabajar en grupo. Me adapto rápidamente a cualquier entorno. Me interesa desarrollar soluciones tecnológicas que tengan un impacto positivo. Creo que el desarrollo de software no debe limitarse a buscar la mayor funcionalidad, sino también a generar bienestar en la sociedad.
| Tuncar Vila, Ghorghet Saul      | Ingeniería de Software Universidad Peruana de Ciencias Aplicadas | <img src="assets/md-images-chapter1/ghorghet-tuncar.png">               | Soy Ghorghet Saul Tuncar Vila, estudiante de 6to ciclo de Ingeniería de Software. Cuento con una base sólida en el desarrollo de algoritmos en C++, la creación de interfaces web interactivas mediante HTML, CSS y JavaScript, y el dominio de bases de datos relacionales (MySQL) y no relacionales (MongoDB). Me apasiona transformar problemas complejos en soluciones de software eficientes, escalables y con una gestión de datos versátil. Mi enfoque combina la rigurosidad técnica con habilidades blandas como la proactividad y la empatía, lo que me permite integrarme fácilmente en equipos colaborativos bajo marcos de trabajo ágiles.

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

## 1.2. Solution Profile
### 1.2.1. Antecedentes y problemática

Según el Programa de los Voluntarios de las Naciones Unidas (VNU, 2022), la digitalización ha transformado las vías de compromiso, creando nuevos modelos de colaboración. A pesar de este avance tecnológico, muchas Organizaciones No Gubernamentales (ONG) y fundaciones sociales en América Latina aún dependen de canales de difusión fragmentados, como grupos de redes sociales no especializados o redes de contactos personales (CEPAL, 2021). Esto genera un ecosistema ineficiente donde las organizaciones invierten demasiados recursos en reclutamiento y los estudiantes universitarios no encuentran oportunidades confiables que se ajusten a su formación o tiempos. Aunque los estudiantes tienen una alta disposición para participar con el fin de aportar a la sociedad, ganar experiencia práctica y desarrollar habilidades blandas, se enfrentan a barreras estructurales:

Falta de centralización: No existe una plataforma unificada y de fácil acceso desde dispositivos móviles que consolide las convocatorias formales de ONG y fundaciones sociales.

Gestión de tiempos y reconocimiento: Los estudiantes tienen horarios académicos rígidos y necesitan que sus horas de voluntariado sean certificadas formalmente para sus currículums o créditos universitarios. Actualmente, el proceso de seguimiento de horas y emisión de constancias es manual, burocrático y propenso a errores (VNU, 2022). Estudios recientes en plataformas de voluntariado digital destacan que la coordinación descentralizada dificulta la trazabilidad, la asignación oportuna de voluntarios y la retención en campañas sociales (Sha et al., 2025). Asimismo, investigaciones sobre adopción tecnológica en voluntariado evidencian que la facilidad de uso percibida, la autoeficacia y la reducción de barreras digitales inciden directamente en la intención de participación sostenida a través de plataformas móviles (Sui et al., 2025).

### 1.2.2. Lean UX Process

#### 1.2.2.1. Lean UX Problem Statements

La problemática fue detectada en el sector de voluntarios, enfocándonos en estudiantes universitarios que buscan voluntariados de forma manual por redes sociales o paneles publicitarios y en ONG o fundaciones sociales que realizan convocatorias de voluntariado. Nuestro enfoque inicial son estudiantes universitarios que necesitan créditos extracurriculares para graduarse y no cuentan con una aplicación que facilite la búsqueda de voluntariados basándose en sus preferencias y necesidades. BlockVoluntariado es una aplicación móvil donde, después de registrarse, el estudiante puede filtrar una convocatoria según su causa, distrito y duración para postular directamente. Sabremos que tendremos éxito cuando veamos que el 50 % de los estudiantes registrados logren postular en la aplicación durante la primera semana de uso.

#### 1.2.2.2. Lean UX Assumptions
- Los jóvenes universitarios están interesados en realizar microvoluntariados.
- Los voluntarios valoran que su participación sea reconocida mediante certificados digitales verificables, niveles de avance e insignias.
- Las ONG confían más en una plataforma especializada y organizada que en convocatorias abiertas publicadas únicamente en redes sociales.
- Las organizaciones necesitan medir la participación social de sus miembros para realizar seguimiento, controlar asistencia y demostrar el impacto de sus actividades.
- Las ONG podrían estar dispuestas a adoptar módulos institucionales avanzados en etapas posteriores si estos reducen el costo y esfuerzo de gestión de voluntarios.
- Los usuarios continuarán utilizando la plataforma si obtienen beneficios emocionales, como el sentido de pertenencia y ayuda social, y beneficios tangibles, como certificados digitales o insignias.

#### 1.2.2.3. Lean UX Hypothesis Statements
- Creemos que la aplicación incrementará la cantidad de personas interesadas en participar como voluntarios. Sabremos que hemos tenido éxito cuando observemos un crecimiento de al menos 25 % en los voluntarios registrados respecto al trimestre anterior. Esto se medirá mediante las estadísticas de registro y participación de la plataforma.
- Creemos que las ONG publicarán más convocatorias si encuentran una comunidad de estudiantes correctamente registrados y con perfiles completos. Sabremos que esto es cierto cuando aumente de forma sostenida la cantidad de organizaciones activas y convocatorias publicadas.
- Creemos que los jóvenes participarán más si encuentran voluntariados que se ajusten a su disponibilidad. Sabremos que logramos el objetivo cuando una parte importante de las postulaciones utilice los filtros de causa, distrito y duración. Esto se medirá mediante métricas de interacción y registros de búsqueda.
- Creemos que una interfaz fácil e intuitiva motivará a los voluntarios a utilizar con mayor frecuencia la aplicación. Sabremos que esto es cierto cuando la mayoría de usuarios califique la experiencia como “fácil” o “muy fácil” en las evaluaciones de usabilidad.
- Creemos que trabajar con ONG reconocidas aumentará la confianza de los voluntarios. Sabremos que hemos tenido éxito cuando una proporción relevante de los usuarios participe en oportunidades publicadas por organizaciones registradas.
- Creemos que clasificar los voluntariados por causa, distrito, ubicación geográfica y duración ayudará a los usuarios a encontrar oportunidades adecuadas. Lo mediremos mediante el uso de filtros y categorías en las búsquedas.
- Creemos que entregar insignias, niveles de progreso o certificados digitales verificables por completar correctamente un voluntariado aumentará la motivación y la responsabilidad de los usuarios. Lo mediremos mediante la cantidad de logros obtenidos y constancias emitidas tras finalizar una actividad.

#### 1.2.2.4. Lean UX Canvas
El Lean UX Canvas de BlockVoluntariado resume el problema de negocio, los usuarios, los resultados esperados y las principales hipótesis de la solución.

**Business Problem.** Las ONG y otras organizaciones tienen dificultades para convocar y gestionar voluntarios de forma rápida y confiable. Al mismo tiempo, muchos jóvenes desean ayudar, pero no encuentran oportunidades que se adapten a sus horarios y disponibilidad.

**Business Outcomes.**
- Incrementar la participación de voluntarios activos durante los primeros meses de uso de la plataforma.
- Reducir el esfuerzo y costo que las ONG destinan a la convocatoria y gestión de voluntarios.
- Aumentar la visibilidad de las convocatorias publicadas por las organizaciones.

**Users.**
- Jóvenes universitarios que desean participar en voluntariados flexibles y compatibles con sus actividades académicas.
- ONG y fundaciones sociales que necesitan captar, organizar y dar seguimiento a voluntarios.

**User Outcomes & Benefits.**
- Los jóvenes podrán encontrar oportunidades presenciales o virtuales de forma rápida, aplicando filtros según sus necesidades.
- Las ONG podrán publicar convocatorias y gestionar postulantes desde un mismo espacio, mejorando el seguimiento y la confiabilidad del proceso.

**Solutions.**
- Aplicación móvil con listado de voluntariados y filtros por causa, distrito, ubicación geográfica y duración.
- Herramientas para publicar y administrar convocatorias.
- Gestión del historial y participación de los voluntarios.
- Mecanismos de reconocimiento, como certificados digitales verificables, niveles e insignias.

**Aprendizajes prioritarios.** Se necesita validar qué factores hacen que un voluntario abandone una actividad, en qué periodos existe mayor riesgo de inasistencia y qué elementos de la experiencia digital generan mayor motivación y confianza.

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

## 1.3. Segmentos objetivo
- Jóvenes universitarios

En esta sección se describe al segmento conformado por estudiantes de educación superior, principalmente de entre 18 y 30 años, con alta familiaridad tecnológica y disposición para participar en actividades de voluntariado de corta duración. Los cuales representan una parte importante de la población joven conectada del país, interesada en generar impacto social, fortalecer su perfil académico y profesional, y obtener reconocimiento a través de créditos sociales y certificaciones digitales.

- ONG y fundaciones sociales

Este segmento incluye a organizaciones sin fines de lucro que operan en distintas regiones y que requieren voluntarios confiables para tareas específicas como campañas de sensibilización, traducciones, reportes comunitarios o capacitaciones. Muchas de estas entidades trabajan con recursos limitados y necesitan optimizar su alcance y medir su impacto de forma transparente, encontrando en la plataforma una solución para acceder a voluntarios trazables y comprometidos.

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

# Capítulo II: Requirements Development and Software Solution Design
## 2.1. Competidores
### 2.1.1. Análisis competitivo

Nos enfrentamos a varios competidores de plataformas de voluntariado digital y presencial. Por un lado, Idealist que opera globalmente conectando personas con oportunidades en ONG’s, empleo y voluntariado (Idealist, s. f.). De igual modo, Hacesfalta facilita que organizaciones sin fines de lucro difundan vacantes de voluntariado y empleo social (Hacesfalta s. f.). Por otro lado, iniciativas como GoVolunteer se destacan en el ámbito local al facilitar la participación ciudadana a través de programas comunitarios, colaboraciones con empresas y gobiernos. Asimismo, plataformas especializadas como Catchafire compiten directamente en el nicho del voluntariado por habilidades, brindando a las organizaciones acceso a profesionales que ofrecen servicios específicos en áreas como diseño, finanzas o comunicación (Catchfire, s. f.). Además, emergen otras propuestas digitales que promueven el microvoluntariado o tareas virtuales de corta duración, las cuales responden a la demanda de nuevas generaciones que buscan experiencias más flexibles y rápidas.

**Análisis competitivo — parte 1**

<table style="width:100%; border-collapse:collapse; font-size:8pt; table-layout:fixed;">
<thead><tr><th style="width:15%">Criterio</th><th style="width:17%">BlockVoluntariado</th><th>Idealist</th><th>HacesFalta</th><th>GoVolunteer</th><th>Catchafire</th></tr></thead><tbody>
<tr style="break-inside:avoid;page-break-inside:avoid;"><td><strong>Overview</strong></td><td>Ecosistema móvil nativo (Android) y multiplataforma (Flutter/iOS) conectado a una API REST DDD, orientado a conectar estudiantes universitarios con ONG mediante microvoluntariados flexibles, mapas abiertos y certificados verificables con SHA-256 + HMAC-SHA256.</td><td>Es una de las plataformas más grandes y antiguas a nivel mundial para conectar a las personas con oportunidades de impacto social. Allí se pueden encontrar voluntariado y empleos en ONG, tanto presenciales como virtuales.</td><td>Es una plataforma española, gestionada por la Fundación Hazloposible, que conecta voluntarios, ONG y profesionales. Además de voluntariado, ofrece empleos y tiene presencia en España y México.</td><td>Es una plataforma creada en Alemania que conecta a voluntarios, ONG y empresas. Tiene un fuerte enfoque local: permite encontrar proyectos de voluntariado según ciudad o región, y colabora con gobiernos y centros comunitarios.</td><td>Es una plataforma global especializada en voluntariado por habilidades profesionales. Conecta a profesionales con ONG que necesitan ayuda en proyectos específicos, mayormente de forma virtual.</td></tr>
<tr style="break-inside:avoid;page-break-inside:avoid;"><td><strong>Ventaja competitiva ¿Qué valor ofrece a los clientes?</strong></td><td>Centraliza oportunidades universitarias geolocalizadas (GPS Haversine, distritos del Perú y OpenStreetMap/Nominatim), controla asistencia en campo con códigos QR y emite constancias con firma HMAC-SHA256 verificable y caché offline.</td><td>Su ventaja competitiva es reunir en un solo lugar miles de oportunidades sociales de todo el mundo, convirtiéndose en un punto de encuentro global para personas interesadas en ayudar y organizaciones.</td><td>Su ventaja competitiva es permitir encontrar voluntarios según causas específicas (medioambiente, infancia, salud, etc.), lo que la hace cercana y especializada para el público hispano.</td><td>Su ventaja competitiva es el emparejamiento local que ayuda a los usuarios a encontrar proyectos cercanos y a las empresas a gestionar programas de voluntariado corporativo.</td><td>Su ventaja competitiva es ofrecer voluntariados estructurados y de alto impacto con objetivos claros, plantillas y entregables definidos.</td></tr>
<tr style="break-inside:avoid;page-break-inside:avoid;"><td><strong>Mercado objetivo</strong></td><td>Estudiantes universitarios (18–30 años) en Perú que buscan experiencias flexibles y constancias trazables, junto con ONG y fundaciones sociales locales.</td><td>Jóvenes, estudiantes, profesionales con interés social y ONG de distintos países.</td><td>Voluntarios jóvenes y adultos en España y Latinoamérica, ONG que buscan apoyo y personas interesadas en el sector social.</td><td>Voluntarios en ciudades alemanas y europeas, ONG locales y empresas con programas de Responsabilidad Social Corporativa.</td><td>Profesionales con experiencia que desean donar su tiempo y empresas con programas de voluntariado corporativo.</td></tr>
</tbody></table>

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

**Análisis competitivo — parte 2**

<table style="width:100%; border-collapse:collapse; font-size:8pt; table-layout:fixed;">
<thead><tr><th style="width:15%">Criterio</th><th style="width:17%">BlockVoluntariado</th><th>Idealist</th><th>HacesFalta</th><th>GoVolunteer</th><th>Catchafire</th></tr></thead><tbody>
<tr style="break-inside:avoid;page-break-inside:avoid;"><td><strong>Estrategias de marketing</strong></td><td>Alianzas con universidades peruanas y ONG locales, Landing Page bilingüe optimizada (SEO/ASO), distribución directa vía Firebase App Distribution y difusión de certificados verificables en redes profesionales.</td><td>Se posiciona como portal de referencia en Google (SEO), publica artículos en su blog, mantiene presencia en redes sociales y alianzas con universidades.</td><td>Difunde oportunidades en redes sociales, utiliza SEO local en español y trabaja en colaboración con ministerios y fundaciones.</td><td>Realiza campañas comunitarias, alianzas con gobiernos locales, centros de voluntariado y colaboraciones con empresas.</td><td>Se apoya en alianzas con corporaciones para ofrecer voluntariado a empleados y ampliar su alcance digital.</td></tr>
<tr style="break-inside:avoid;page-break-inside:avoid;"><td><strong>Productos y Servicios</strong></td><td>Landing Page responsiva (HTML5/CSS3/JS), App Android nativa (Kotlin/Compose), App Flutter/iOS (Cupertino), API REST Spring Boot con reserva automática de vacantes, notificaciones in-app, control de asistencia QR y diplomas verificables.</td><td>Buscador de oportunidades de voluntariado y empleo social, espacios para que ONG publiquen ofertas y guías informativas.</td><td>Buscador de voluntariados, ofertas de empleo en ONG, foros, noticias y recursos de selección.</td><td>Buscador de oportunidades según ciudad, recursos para ONG y programas corporativos.</td><td>Emparejamiento de voluntarios por habilidades, proyectos estructurados y programas de voluntariado corporativo.</td></tr>
<tr style="break-inside:avoid;page-break-inside:avoid;"><td><strong>Precios y Costos</strong></td><td>Gratuito para estudiantes universitarios y gratuito en plan base para ONG aliadas, con futura escalabilidad hacia reportes de impacto institucional y convenios universitarios.</td><td>Gratuito para voluntarios; cobros a ONG en publicación de empleos o servicios de difusión.</td><td>Gratuito para voluntarios; cobros a ONG en empleo o servicios de visibilidad.</td><td>Gratuito para voluntarios y ONG; cobros a empresas por gestión de proyectos corporativos.</td><td>Cobra membresías a ONG y empresas enfocadas en voluntariado corporativo.</td></tr>
</tbody></table>

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

**Análisis competitivo — parte 3**

<table style="width:100%; border-collapse:collapse; font-size:8pt; table-layout:fixed;">
<thead><tr><th style="width:15%">Criterio</th><th style="width:17%">BlockVoluntariado</th><th>Idealist</th><th>HacesFalta</th><th>GoVolunteer</th><th>Catchafire</th></tr></thead><tbody>
<tr style="break-inside:avoid;page-break-inside:avoid;"><td><strong>Canales de distribución (Web y/o móvil)</strong></td><td>Landing Page en GitHub Pages (con descarga APK), App Android nativa (Firebase App Distribution) y App Flutter/iOS multiplataforma respaldadas por API REST en Render.</td><td>Principalmente sitio web y presencia en Facebook.</td><td>Sitio web principal, portales regionales en España y México y redes sociales.</td><td>Sitio web principal y alianzas con instituciones locales.</td><td>Sitio web principal con portales dedicados para empresas.</td></tr>
<tr style="break-inside:avoid;page-break-inside:avoid;"><td><strong>Fortalezas</strong></td><td>Enfoque móvil-primero con modo offline (Room3/sqflite), geolocalización sin costo propietario (OSM/Nominatim), asistencia QR, firma HMAC-SHA256 en certificados, interfaz bilingüe (`en_US`/`es_419`) y Flat UI accesible.</td><td>Reconocimiento mundial, gran volumen de ofertas y usuarios, variedad de empleos y voluntariados.</td><td>Reconocimiento y reputación en el sector social hispano y especialización en causas.</td><td>Fuerte respaldo local con apoyo de gobiernos municipales y empresas.</td><td>Enfoque especializado en voluntariado profesional y sólida relación corporativa.</td></tr>
<tr style="break-inside:avoid;page-break-inside:avoid;"><td><strong>Debilidades</strong></td><td>Marca emergente en etapa de lanzamiento inicial, requiere consolidar masa crítica de ONG verificadas y completar publicación en tiendas oficiales.</td><td>Enfoque centrado en voluntariados tradicionales y empleos largos; escasa innovación en experiencia móvil.</td><td>Menor alcance en Sudamérica, alta dependencia del portal web y baja presencia móvil moderna.</td><td>Alcance concentrado en Europa; limitada penetración fuera de socios locales.</td><td>Poco útil para estudiantes sin trayectoria profesional previa o que buscan actividades presenciales cortas.</td></tr>
</tbody></table>

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

**Análisis competitivo — parte 4**

<table style="width:100%; border-collapse:collapse; font-size:8pt; table-layout:fixed;">
<thead><tr><th style="width:15%">Criterio</th><th style="width:17%">BlockVoluntariado</th><th>Idealist</th><th>HacesFalta</th><th>GoVolunteer</th><th>Catchafire</th></tr></thead><tbody>
<tr style="break-inside:avoid;page-break-inside:avoid;"><td><strong>Oportunidades</strong></td><td>Integración directa con oficinas de responsabilidad social universitaria para convalidación de créditos extracurriculares mediante constancias HMAC-SHA256 verificables.</td><td>Incluir voluntariados cortos y sencillos, aplicaciones móviles atractivas y certificados digitales.</td><td>Atraer jóvenes con microvoluntariado, gamificación y aplicaciones móviles interactivas.</td><td>Ampliar alcance internacional y adoptar herramientas de verificación móvil en campo.</td><td>Ampliar su modelo hacia voluntariado universitario sencillo y gamificado.</td></tr>
<tr style="break-inside:avoid;page-break-inside:avoid;"><td><strong>Amenazas</strong></td><td>Adopción de soluciones similares por portales de empleo universitario o redes sociales institucionales consolidadas.</td><td>Plataformas y aplicaciones más modernas centradas en microvoluntariado para nuevas generaciones.</td><td>Plataformas globales que entren al mercado hispano con mejor experiencia móvil.</td><td>Competidores globales con mayor alcance tecnológico y móvil.</td><td>Plataformas que combinen microvoluntariado con voluntariado profesional y certificación.</td></tr>
</tbody></table>


### 2.1.2. Estrategias y tácticas frente a competidores

BlockVoluntariado busca diferenciarse de competidores consolidados como Idealist, Hacesfalta, GoVolunteer y Catchafire mediante una propuesta enfocada en voluntariados flexibles y accesibles para jóvenes universitarios. Una de las principales tácticas consiste en facilitar la búsqueda de oportunidades según causa, distrito, proximidad geográfica (Haversine) y duración, reduciendo el tiempo necesario para encontrar una actividad compatible con la rutina académica.

Como elemento adicional de diferenciación, la plataforma contempla mecanismos de reconocimiento como certificados digitales verificables (`SHA-256` + `HMAC-SHA256`), niveles de progreso e insignias, que permiten hacer visible el esfuerzo de los voluntarios y reforzar su motivación. También se plantea mostrar el historial de participación y el total de horas certificadas, de modo que el usuario pueda evidenciar su experiencia en futuras oportunidades académicas o profesionales.

Otra estrategia importante es establecer alianzas con universidades, ONG y fundaciones sociales. En el caso de las universidades, la plataforma puede facilitar el acceso de estudiantes a actividades que requieran horas de voluntariado o participación social. Para las ONG, BlockVoluntariado busca reducir la dependencia de canales dispersos como redes sociales, correos o grupos de mensajería, ofreciendo un espacio centralizado para publicar convocatorias y gestionar postulantes.

Asimismo, se prioriza la cercanía con el usuario mediante notificaciones y opciones de búsqueda que permitan encontrar oportunidades relevantes de manera rápida. De esta forma, BlockVoluntariado busca competir no solo por la cantidad de convocatorias disponibles, sino también por ofrecer una experiencia organizada, sencilla y orientada a las necesidades específicas de los voluntarios y de las organizaciones sociales.

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

## 2.2. Entrevistas
### 2.2.1. Diseño de entrevistas

Preguntas en general:
¿Cual es tu nombre?
¿Cuantos años tienes?
¿Qué estudias o que estudiaste?
¿En qué distrito vives?

Segmento 1 -  Jóvenes universitarios:

- ¿Qué tan importante es para ti realizar actividades de voluntariado durante tu etapa universitaria?

- ¿Prefieres voluntariados presenciales, virtuales o una combinación de ambos?

- ¿Qué tipo de causas sociales te motivan más (educación, medio ambiente, salud, inclusión, etc.)?

- ¿Qué tan relevante es para ti recibir certificados digitales o créditos sociales por tus horas de voluntariado?

- ¿Qué barreras encuentras actualmente para participar en voluntariados (tiempo, información, confianza)?

- ¿Qué características debería tener una app de voluntariado para que la uses frecuentemente?

- ¿Te motiva más un voluntariado de corta duración (microtareas) o de largo plazo? ¿Por qué?

- ¿Qué tanto influye en tu decisión de voluntariado el impacto en tu CV o perfil profesional?

- ¿Qué tan útil sería recibir notificaciones en tiempo real de oportunidades de voluntariado cerca de ti?

- ¿Qué te motivaría a recomendar la plataforma a tus amigos o compañeros de universidad?


Segmento 2 - ONG y fundaciones sociales:

- ¿Qué desafíos enfrentan actualmente para encontrar y gestionar voluntarios?

- ¿Prefieren voluntarios en modalidad presencial, virtual o híbrida?

- ¿Qué tareas consideran más difíciles de cubrir con voluntarios (campañas, capacitación)?

- ¿Qué tan importante es para ustedes contar con un sistema que permita verificar y dar seguimiento al historial de los voluntarios?

- ¿Qué herramientas digitales utilizan actualmente para coordinar voluntarios?

- ¿Qué tipo de apoyo esperan de una plataforma: reclutamiento, visibilidad, capacitación, gestión, medición de impacto?

- ¿Qué limitaciones económicas enfrentan al momento de acceder a servicios digitales para captar voluntarios?

- ¿Qué tan valioso sería contar con reportes sobre el impacto generado por los voluntarios en sus proyectos?

- ¿Qué elementos los harían confiar más en una nueva plataforma de voluntariado (referencias, certificaciones, seguridad)?

- ¿Qué servicios adicionales estarían dispuestos a pagar para mejorar la gestión de voluntarios (mayor visibilidad, informes de impacto, acceso prioritario)?

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

### 2.2.2. Registro de entrevistas

#### Segmento 1: Jóvenes universitarios

| N | Datos |Descripción |Imagen referencial
|--|--|--|--|
|1  | Nombre: Justino Garcia  <br>Edad: 20 <br>Distrito: Ate| Justino, estudiante de ingeniería de software de 20 años, prefiere voluntariados presenciales y de largo plazo enfocados en el medio ambiente y la educación. Le motivan ayudar a los demás y conseguir créditos extracurriculares y certificados para su CV. Su principal obstáculo es la falta de tiempo, por lo que busca una app con filtros horarios y alertas en tiempo real, y la recomendaría justamente por facilitar estos beneficios académicos y sociales. |<img src="assets/md-images-chapter1/s1-e1.png"> <br> enlace del video: https://www.youtube.com/watch?v=lcTBFkdGlVA
|2  | Nombre: Rosalia <br>Apellido: Maquera <br>Edad: 20<br>Distrito: Callao| Rosalía, estudiante de 20 años, prefiere voluntariados virtuales y de largo plazo enfocados en educación e inclusión para mejorar su CV y conseguir becas. Considera clave recibir certificados y que la app sea fácil de usar, incluya testimonios y filtre oportunidades por tiempo y lugar, ya que le frena la falta de información y confianza. |<img src="assets/md-images-chapter1/s1-e2.png"><br>link del video:<br>https://youtu.be/x08H55_hld8
|3  | Nombre: Richard <br>Apellido: Lozano <br>Edad: 20 <br>Distrito: San Martin de Porres |  Richard Lozano es un joven interesado en participar en actividades de voluntariado que le permitan ayudar a otras personas y, al mismo tiempo, adquirir nuevas experiencias. Busca una plataforma sencilla donde pueda encontrar oportunidades de acuerdo con sus intereses, disponibilidad de tiempo y ubicación, para así elegir un voluntariado que se adapte a sus necesidades. |<img  src="assets/md-images-chapter1/s1-e3.png"><br>Link del Video: https://youtu.be/wQHt7u7u8ME

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

#### Segmento 2: ONG y fundaciones sociales

| N | Datos |Descripción |Imagen referencial
|--|--|--|--|
|1  | Nombre: Eduardo <br>Apellido: Sullon <br>Edad: 22 <br>Distrito: Pachacamac | Eduardo, de una ONG, busca voluntarios presenciales o híbridos, siendo su mayor reto la falta de información para llegar a más gente y las capacitaciones iniciales. Necesita un sistema con historial y busca en una plataforma visibilidad y gestión, estando dispuesto a pagar por ello y por reportes de impacto.  |<img src="assets/md-images-chapter1/EntrevistaUnoONG.jpeg"><br>Link del video: https://youtu.be/vFKFP6NsK4U
|2  | Nombre:  Aldo Jesus <br>Apellido: Huaman  <br>Edad: 25 <br>Distrito: Manchay|Aldo Jesús Huamán es un trabajador con experiencia en ONG y fundaciones sociales, acostumbrado a participar en actividades orientadas al apoyo comunitario y la organización de iniciativas sociales. Debido a su experiencia, conoce de cerca las dificultades para coordinar voluntarios, mantener su compromiso y gestionar adecuadamente las actividades, por lo que valora herramientas que faciliten la comunicación, el seguimiento y la organización de los proyectos.  |<img src="assets/md-images-chapter1/s2-e3.png"><br>Link del Video:<br>https://youtu.be/o8zG31C2IJI

### 2.2.3. Análisis de entrevistas
Las entrevistas permitieron identificar patrones comunes entre los jóvenes universitarios. El principal obstáculo mencionado fue la falta de tiempo debido a la carga académica. Por ello, los entrevistados valoran especialmente que los voluntariados cuenten con horarios claros, opciones flexibles y filtros que permitan encontrar actividades compatibles con su disponibilidad.

También se observó una preferencia importante por recibir certificados digitales, créditos u otros reconocimientos que puedan servir como evidencia de la experiencia adquirida. Aunque las preferencias entre voluntariados presenciales, virtuales y de corta o larga duración varían según cada estudiante, existe coincidencia en que la plataforma debe ser fácil de usar, brindar información confiable y permitir conocer con claridad la ubicación, duración y características de cada oportunidad.

En el segmento de ONG y fundaciones sociales, las entrevistas mostraron que uno de los principales retos consiste en mantener el compromiso de los voluntarios y evitar que abandonen las actividades después de inscribirse. Las organizaciones también señalaron dificultades para cubrir tareas que requieren perfiles específicos o mayor especialización.

Otro hallazgo relevante es que muchas organizaciones todavía utilizan herramientas separadas como WhatsApp, correo electrónico y hojas de cálculo para coordinar a sus voluntarios. Esto genera un proceso poco centralizado y dificulta el seguimiento del historial, la asistencia y el desempeño. Por ello, se considera valioso contar con una plataforma que permita publicar convocatorias, revisar perfiles, gestionar postulantes y generar información sobre la participación e impacto de los voluntarios.

En conjunto, los resultados respaldan la necesidad de una solución que centralice oportunidades de voluntariado, facilite la búsqueda según las necesidades del estudiante y proporcione a las ONG herramientas de gestión y seguimiento más organizadas.

## 2.3. Needfinding
Con el objetivo de comprender mejor a los usuarios y el contexto en el que participan en actividades de voluntariado, se utilizaron técnicas de investigación y análisis centradas en sus necesidades. Inicialmente, el análisis del problema permitió identificar dificultades relacionadas con la falta de información centralizada, la disponibilidad de tiempo y la gestión de voluntarios.

Posteriormente, el proceso Lean UX permitió formular supuestos e hipótesis sobre la solución y contrastarlos mediante entrevistas. A partir de los resultados obtenidos se consolidaron dos segmentos principales para esta versión del proyecto: jóvenes universitarios y ONG o fundaciones sociales.

Los hallazgos obtenidos permiten concluir que existe la necesidad de una plataforma que facilite el acceso a oportunidades de voluntariado compatibles con el estilo de vida de los estudiantes y, al mismo tiempo, permita a las organizaciones gestionar convocatorias y voluntarios de manera más ordenada y confiable.

### 2.3.1. User Personas

## Segmento 1 - Jovenes universitarios

<img src="assets/md-images-chapter1/Justino García — Estudiante universitario.png">

## Segmento 2 - ONG

<img src="assets/md-images-chapter1/Eduardo Sullón — Coordinador de ONG y Fundación Social.png">

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

### 2.3.2. User Task Matrix

La matriz de tareas permite priorizar las acciones que cada segmento necesita realizar dentro de BlockVoluntariado.

**Jóvenes universitarios**

| Tarea del usuario | Frecuencia | Importancia |
|---|---|---|
| Filtrar voluntariados por horario | A menudo | Alta |
| Filtrar voluntariados por duración | A menudo | Alta |
| Recibir reconocimiento por su participación | Siempre | Alta |
| Filtrar por modalidad presencial o virtual | Siempre | Alta |
| Registrarse o postular a un voluntariado | Siempre | Alta |
| Buscar voluntariados por nombre | Siempre | Alta |
| Buscar por organización | A veces | Media |

**ONG y fundaciones sociales**

| Tarea del usuario | Frecuencia | Importancia |
|---|---|---|
| Hacer seguimiento al desempeño e historial de voluntarios | Ocasional | Alta |
| Registrar y gestionar perfiles de voluntarios | Frecuente | Alta |
| Asignar voluntarios a proyectos específicos | Ocasional | Alta |
| Capacitar a voluntarios | Ocasional | Alta |
| Comunicar novedades y actividades | Muy frecuente | Alta |
| Administrar modalidades de voluntariado | Ocasional | Alta |
| Publicar convocatorias | Frecuente | Alta |

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

### 2.3.3. User Journey Mapping
El User Journey Mapping permite representar el recorrido que siguen los usuarios desde que identifican una necesidad hasta que participan en una actividad de voluntariado y evalúan posteriormente su experiencia.

Para BlockVoluntariado se analizaron los recorridos correspondientes a los principales segmentos identificados durante el proceso de entrevistas y Needfinding.

#### a. Jóvenes universitarios

| Aspecto | Stage 1: Descubrimiento del problema | Stage 2: Búsqueda de información | Stage 3: Diagnóstico y análisis | Stage 4: Implementación | Stage 5: Seguimiento y evaluación |
|---|---|---|---|---|---|
| **Objectives** | Reconocer la falta de espacios donde organizar y encontrar oportunidades de voluntariado. | Investigar qué voluntariados existen y cómo puede participar. | Evaluar qué voluntariado encaja mejor con sus intereses, horarios y disponibilidad. | Inscribirse y empezar a colaborar en el voluntariado seleccionado. | Ver los resultados de su participación y decidir si desea continuar participando en nuevos voluntariados. |
| **Needs** | Identificar voluntariados cercanos en los cuales pueda participar. | Encontrar plataformas claras y confiables que centralicen las oportunidades. | Comparar de manera sencilla diferentes proyectos, horarios y beneficios. | Contar con un proceso de registro rápido, simple y con información clara. | Recibir feedback de su participación, constancias, reconocimientos y certificados. |
| **Feelings** | Desea ayudar, pero siente confusión al no saber por dónde comenzar. | Siente motivación y curiosidad al descubrir diferentes oportunidades. | Siente expectativa, entusiasmo y algunas dudas antes de tomar una decisión. | Siente emoción y orgullo al comenzar su primera experiencia de voluntariado. | Siente satisfacción y motivación al observar los resultados de su participación. |
| **Barriers** | Falta de información sobre oportunidades disponibles. | Información dispersa y poco organizada en redes sociales u otros medios. | Falta de tiempo debido a los estudios y poca flexibilidad en los horarios. | Falta de seguimiento por parte de las organizaciones y dificultad para conciliar el voluntariado con sus actividades académicas. | Falta de reconocimiento formal por la participación realizada. |


---

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

#### b. ONG y fundaciones sociales
| Aspecto | Stage 1: Descubrimiento del problema | Stage 2: Búsqueda de información | Stage 3: Diagnóstico y análisis | Stage 4: Implementación | Stage 5: Seguimiento y evaluación |
|---|---|---|---|---|---|
| **Objectives** | Identificar las dificultades para captar y retener voluntarios. | Explorar plataformas y canales donde puedan encontrar voluntarios de manera más rápida. | Evaluar si BlockVoluntariado puede convertirse en una alternativa adecuada para captar voluntarios. | Publicar convocatorias y gestionar voluntarios utilizando la plataforma. | Medir el impacto generado mediante la participación de los voluntarios. |
| **Needs** | Acceder a una base de voluntarios motivados y confiables. | Encontrar información clara sobre el funcionamiento de la plataforma. | Contar con evidencias de éxito como casos de uso, métricas o experiencias de otras organizaciones. | Utilizar herramientas de publicación, gestión y comunicación con los voluntarios. | Obtener reportes de participación, estadísticas de impacto social y datos relacionados con la permanencia de los voluntarios. |
| **Feelings** | Siente frustración y desconfianza debido a las dificultades para encontrar voluntarios constantes. | Siente expectativa y curiosidad frente a nuevas herramientas digitales. | Siente interés, aunque mantiene cierta cautela antes de adoptar una nueva plataforma. | Siente alivio al reducir parte de la carga operativa relacionada con la gestión de voluntarios. | Siente orgullo y motivación al observar resultados positivos en sus proyectos. |
| **Barriers** | Escasez de recursos para realizar campañas de captación de voluntarios. | Desconfianza hacia nuevas herramientas tecnológicas. | Presupuesto limitado para adoptar nuevas soluciones. | Resistencia al cambio por parte de algunos miembros de la organización. | Falta de indicadores claros y poca personalización en los reportes. |

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

### 2.3.4. Empathy Mapping
El Empathy Mapping permite comprender las necesidades, motivaciones, preocupaciones y comportamientos de los segmentos objetivo de BlockVoluntariado. Para elaborar los mapas se sintetizaron los hallazgos de las entrevistas descritas en la sección 2.2 y del proceso de Needfinding. Las afirmaciones de los mapas son interpretaciones del equipo, no citas textuales de los participantes.

### 2.3.4.1. Mapa de empatía: jóvenes universitarios
Este mapa representa a estudiantes que desean participar en actividades sociales mientras compatibilizan sus horarios académicos. Los hallazgos resaltan la necesidad de convocatorias confiables, búsqueda por disponibilidad y reconocimiento de la participación.
<div style="break-inside: avoid; page-break-inside: avoid; text-align: center;">
  <img src="assets/md-images-chapter1/empathy-estudiantes.png" alt="Mapa de empatía de jóvenes universitarios" style="width: 100%; max-width: 900px; height: auto;" />
  <p><em>Figura 2.3.4.1. Mapa de empatía del segmento jóvenes universitarios. Elaboración propia a partir del análisis de entrevistas.</em></p>
</div>

Hallazgos para el diseño: se priorizan filtros por tipo de causa, búsqueda por distrito o palabra clave, cercanía geográfica por GPS y mapa abierto; información clara de las organizaciones con reseñas; un proceso de postulación sencillo; y un historial de participación con certificados verificables cuando corresponda. Estas necesidades se relacionan con las historias `HU01`–`HU04`, `HU19`, `HU21` y `HU24`.
<div style="break-before: page; page-break-before: always;"></div>

### 2.3.4.2. Mapa de empatía: ONG y fundaciones sociales
Este mapa sintetiza los problemas de las organizaciones para convocar, seleccionar, coordinar y dar seguimiento a voluntarios. Se evidencia la importancia de centralizar información y reducir el trabajo manual.
<div style="break-inside: avoid; page-break-inside: avoid; text-align: center;">
  <img src="assets/md-images-chapter1/empathy-ong.png" alt="Mapa de empatía de ONG y fundaciones sociales" style="width: 100%; max-width: 900px; height: auto;" />
  <p><em>Figura 2.3.4.2. Mapa de empatía del segmento ONG y fundaciones sociales. Elaboración propia a partir del análisis de entrevistas.</em></p>
</div>

Hallazgos para el diseño: las organizaciones necesitan publicar y actualizar convocatorias, revisar postulantes, registrar asistencia en campo y supervisar el estado de vacantes y participantes de cada proyecto. Estas necesidades se relacionan con las historias `HU35`–`HU39`, `HU41`–`HU42`, `HU44`–`HU45` y `HU48`–`HU49`.
Síntesis: ambos mapas respaldan una plataforma que conecta oportunidades con estudiantes y facilita la gestión de las organizaciones. Los hallazgos constituyen insumos para validar prioridades, no resultados de pruebas de usabilidad ni evidencia de funcionalidades ya implementadas.

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

### 2.3.5. Big Picture EventStorming
El **Big Picture EventStorming** es un taller de modelado colaborativo rápido y visual que reúne a los integrantes del equipo para explorar y comprender el dominio completo del negocio de **BlockVoluntariado**, descubriendo eventos significativos, dependencias, roles y puntos críticos sin sesgos tecnológicos prematuros.

Para la ejecución del proceso se siguió la guía práctica canónica (*Step-by-Step Guide for Big Picture EventStorming* - [bpes-guide](https://bit.ly/bpes-guide)), estructurada en las siguientes etapas consecutivas:

1. **Paso 1: Generación Caótica de Eventos de Dominio (Domain Events):** Cada integrante redactó en post-its de color naranja todos los eventos relevantes que ocurren en el ciclo de vida del voluntariado, formulados estrictamente en tiempo pasado (ej. `Convocatoria Publicada`, `Postulación Enviada`, `Asistencia Registrada`).

<div align="center" style="break-inside: avoid;">
  <img src="assets/md-images-chapter2/event-storming-paso1-caotico.jpg" alt="Paso 1: Generación Caótica de Eventos de Dominio" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.3.5.1. Borrador inicial en Miro (Hito AV1/TB1): Big Picture EventStorming - Paso 1: Generación Caótica de Eventos de Dominio, posteriormente refinado hacia la arquitectura final TB2.</em></p>
</div>

2. **Paso 2: Línea de Tiempo y Ordenamiento Temporal (Timeline):** Se eliminaron duplicados y se organizaron los eventos en un eje temporal secuencial de izquierda a derecha, estableciendo bifurcaciones paralelas y caminos alternativos (ej. `Postulación Aceptada` vs `Postulación Rechazada`).
3. **Paso 3: Eventos Pivote (Pivotal Events):** Se identificaron los eventos de mayor relevancia y cambio de estado dentro del negocio que marcan fronteras naturales entre fases: `UsuarioRegistrado` (Identidad), `ConvocatoriaPublicada` (Publicación), `PostulacionAceptada` (Admisión) y `CertificadoGenerado` (Reconocimiento).
4. **Paso 4: Disparadores de Eventos (Commands y Actores):** Se asociaron los comandos (post-its azules, en modo imperativo) que provocan los eventos y los roles de usuario (post-its amarillos) que los ejecutan: `Estudiante Universitario` ejecutando `Enviar Postulación`, y `Coordinador de ONG` ejecutando `Publicar Convocatoria`, `Aceptar Postulante` y `Registrar Asistencia`.

<div align="center" style="break-inside: avoid;">
  <img src="assets/md-images-chapter2/event-storming-paso2-triggers.jpg" alt="Paso 2: Disparadores de Eventos (Commands y Actores)" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.3.5.2. Borrador inicial en Miro (Hito AV1/TB1): Big Picture EventStorming - Paso 4: Disparadores de Eventos (Commands y Actores), posteriormente refinado hacia la arquitectura final TB2.</em></p>
</div>

5. **Paso 5: Puntos Críticos y Preguntas Abiertas (Hotspots):** Se colocaron post-its rojos/rosados sobre las zonas de incertidumbre o fricción del negocio: validación de horas reales en campo, prevención de postulaciones duplicadas y criterios de emisión de constancias verificables.
6. **Paso 6: Oportunidades y Políticas de Negocio (Policies / Read Models):** Se establecieron las reglas automáticas reactivas (post-its lilas): *«Siempre que una postulación sea aceptada, notificar al estudiante y actualizar vacantes disponibles»*.

<div align="center" style="break-inside: avoid;">
  <img src="assets/md-images-chapter2/event-storming-paso3-bounded-contexts.jpg" alt="Paso Final: Separación de posibles Bounded Contexts" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.3.5.3. Borrador inicial en Miro (Hito AV1/TB1): Delimitación preliminar de Bounded Contexts en Miro, posteriormente refinada hacia los 8 Bounded Contexts definitivos en PlantUML (TB2).</em></p>
</div>

> **Nota de trazabilidad (TB1 → TB2):** Las capturas anteriores en Miro corresponden al taller exploratorio inicial realizado en AV1/TB1; durante la fase TB2 dicho análisis evolucionó hacia los diagramas formales en PlantUML, incorporando el Bounded Context `Organization Management`, la política de cancelación (`PostulacionCancelada`) con liberación de vacantes y retirando integraciones externas fuera de alcance (verificación externa de identidad).

A continuación, se listan los eventos de dominio consolidados y vigentes en el alcance final por área funcional:

* **Gestión de Identidad y Perfil:** `UsuarioRegistrado`, `PerfilVoluntarioActualizado`, `PerfilOrganizacionActualizado`, `SesiónIniciada`.
* **Ciclo de Convocatorias:** `ConvocatoriaPublicada`, `ConvocatoriaActualizada`, `ConvocatoriaEliminada`, `ConvocatoriaCerrada`.
* **Proceso de Postulación:** `PostulacionEnviada`, `VacanteReservada`, `PostulacionAceptada`, `PostulacionRechazada`, `PostulacionCancelada`, `VacanteLiberada`.
* **Ejecución y Asistencia en Campo:** `ActividadIniciada`, `AsistenciaRegistrada`, `CheckInQRValidado`, `HorasEfectivasAcreditadas`.
* **Reconocimiento, Evaluación y Notificaciones:** `CertificadoGenerado`, `InsigniaDesbloqueada`, `OrganizacionCalificada`, `VoluntarioEvaluado`, `NotificacionGenerada`.

<div style="page-break-before: always;"></div>

### 2.3.6. Ubiquitous Language

El **Ubiquitous Language** (Lenguaje Ubicuo) establece los términos canónicos en inglés utilizados directamente en el código fuente del backend (`Blockvoluntariado-platform`), los modelos de persistencia y los contratos OpenAPI 3.1, junto con su equivalencia funcional en español para eliminar ambigüedades entre negocio e ingeniería.

| Canonical English Term | Equivalente funcional | Definición en el dominio de BlockVoluntariado |
|---|---|---|
| **Volunteer (`ROLE_STUDENT`)** | Voluntario / Estudiante Universitario | Usuario universitario registrado con perfil académico y documental (DNI, universidad, ciclo, carrera, distrito y teléfono) que busca y participa en convocatorias. |
| **Organization (`ROLE_ORGANIZATION`)** | ONG / Organización | Entidad social sin fines de lucro registrada en la plataforma que publica y administra convocatorias de voluntariado y evalúa la participación de los voluntarios. |
| **Convocatoria (`VolunteeringOpportunity`)** | Convocatoria | Publicación de oportunidad de voluntariado creada por una organización, con título, descripción, causa, ubicación geográfica (distrito, dirección, coordenadas), fecha de inicio, horario, horas estimadas y límite de vacantes (`status`: `OPEN`, `CLOSED`, `FINISHED`). |
| **DistrictLocation (`District`)** | Ubicación / Distrito | Entidad geográfica normalizada con departamento, provincia, distrito y coordenadas (`latitude`, `longitude`) utilizada para posicionamiento en mapa abierto y filtro espacial (`Haversine`). |
| **Postulacion (`Application`)** | Postulación | Solicitud formal enviada por un estudiante a una convocatoria abierta, la cual reserva automáticamente un cupo y transita por los estados `PENDING`, `ACCEPTED`, `REJECTED` o `CANCELLED`. |
| **Applicant / Participant** | Postulante / Participante | Estudiante cuya postulación se encuentra en revisión (`PENDING`) o ha sido aceptada (`ACCEPTED`) dentro de una convocatoria. |
| **VolunteerProfile / OrganizationProfile** | Perfil | Información extendida de cada actor en la plataforma (`Volunteer Management` y `Organization Management`) asociada mediante `userId`. |
| **Attendance** | Asistencia en Campo | Registro de participación efectiva (`PRESENT` / `ABSENT` / `PENDING`) validado por la organización o mediante código QR en campo, acompañado de `hoursAttended`. |
| **DigitalCertificate** | Certificado Digital | Constancia verificable emitida automáticamente para un estudiante tras registrar asistencia efectiva (`status = PRESENT` y `hoursAttended > 0`), compuesta por `certificateCode`, hash `SHA-256` (`documentHash`), firma `HMAC-SHA256` (`digitalSignature`) y URL de verificación QR. |
| **VolunteerLevel & Badge** | Nivel e Insignia | Indicadores de progreso calculados a partir de las horas certificadas (`Iniciado`, `Activo`, `Comprometido`, `Líder Social`) y logros desbloqueables (`bronze`, `silver`, `gold`, `platinum`). |
| **Evaluation (`Evaluacion`)** | Evaluación | Calificación bidireccional (puntuación numérica de 1 a 5 y comentario) realizada entre la organización y el voluntario tras culminar una experiencia. |
| **Notification** | Notificación In-App | Aviso persistido en base de datos y entregado al cliente móvil mediante polling sobre postulaciones, cambios de estado y emisión de certificados (`unread` / `read`). |

<div style="page-break-before: always;"></div>

## 2.4. Requirements specification
### 2.4.1. User Stories, Technical Stories & Spike Stories
Para especificar los requisitos funcionales de BlockVoluntariado se emplearon **50 User Stories funcionales (`HU01`–`HU50`)** implementadas íntegramente en el ecosistema final, organizadas en 12 épicas (`EP01`–`EP12`) y acotadas estrictamente a los dos actores reales del sistema: **Estudiantes universitarios (`ROLE_STUDENT`)** y **ONG o fundaciones sociales (`ROLE_ORGANIZATION`)** (además del actor transversal autenticado `Usuario`). Adicionalmente, según los estándares de ingeniería ágil de la rúbrica, se documentan **5 Technical Stories (`TS01`–`TS05`)** asignadas al rol **`Developer`** y **3 Spike Stories (`SPK01`–`SPK03`)** que respaldan las decisiones de arquitectura e interoperabilidad móvil.

Cada User Story sigue la estructura estándar: **Como [tipo de usuario], quiero [acción o necesidad], para [beneficio esperado]**.

| Story ID | Epic ID | Usuario | Título | Descripción |
|:---:|:---:|---|---|---|
| HU01 | EP01 | Estudiante | Catálogo de oportunidades activas | Como estudiante, quiero explorar el catálogo actualizado de convocatorias publicadas con su causa, distrito y vacantes, para descubrir oportunidades reales de voluntariado. |
| HU02 | EP01 | Estudiante | Filtro por tipo de causa | Como estudiante, quiero filtrar las convocatorias por tipo de causa social (Educación, Medio Ambiente, Comunidad, entre otras), para enfocar mi búsqueda en temas que me motiven. |
| HU03 | EP01 | Estudiante | Búsqueda por palabra clave y distrito | Como estudiante, quiero buscar convocatorias ingresando palabras clave de título, descripción, causa o distrito, para localizar rápidamente actividades relevantes. |
| HU04 | EP01 | Estudiante | Ordenamiento por proximidad GPS (Haversine) | Como estudiante, quiero ordenar las convocatorias según la distancia calculada desde mi ubicación GPS actual mediante la fórmula Haversine (`Near me`), para priorizar voluntariados cercanos. |
| HU05 | EP01 | Estudiante | Visualización en mapa OpenStreetMap | Como estudiante, quiero visualizar las convocatorias geolocalizadas en un mapa abierto basado en OpenStreetMap, para ubicar geográficamente el punto de encuentro sin depender de APIs propietarias de pago. |
| HU06 | EP01 | Organización | Geocodificación de direcciones con Nominatim | Como organización, quiero convertir una dirección o distrito en coordenadas geográficas mediante Nominatim (OpenStreetMap) al crear o editar una convocatoria, para posicionarla automáticamente en el mapa. |
| HU07 | EP02 | Estudiante | Registro de estudiante con términos éticos | Como estudiante universitario, quiero registrarme como `ROLE_STUDENT` aceptando expresamente los Términos del Servicio (ACM/IEEE, CIP y Ley 29733), para acceder a postulaciones y certificaciones. |
| HU08 | EP02 | Organización | Registro de organización social | Como organización, quiero registrarme como `ROLE_ORGANIZATION` con mis credenciales institucionales, para habilitar la publicación y administración de convocatorias de voluntariado. |
| HU09 | EP02 | Usuario | Inicio de sesión con token JWT | Como usuario registrado, quiero iniciar sesión con mi correo y contraseña obteniendo un token JWT persistido localmente, para operar de forma autenticada en los clientes móviles. |
| HU10 | EP02 | Usuario | Onboarding guiado y cierre de sesión seguro | Como usuario, quiero recorrer un onboarding introductorio al abrir la aplicación por primera vez y cerrar sesión con confirmación explícita, para comprender el flujo del producto y proteger mi cuenta. |
| HU11 | EP02 | Usuario | Alternancia de idioma (`en_US`/`es_419`) y tema visual | Como usuario, quiero alternar en tiempo real el idioma de la interfaz (inglés por defecto `en_US` o español `es_419`) y el modo visual Claro/Oscuro, para adaptar la lectura a mi preferencia. |
| HU12 | EP03 | Estudiante | Consulta y edición de perfil universitario | Como estudiante voluntario, quiero consultar y actualizar mi perfil (`firstName`, `lastName`, `dniDocument`, `universityName`, `studentCode`, `phoneNumber`, `causes`, `availability` y `preferredModality`), para mantener completos mis datos ante las ONG. |
| HU13 | EP03 | Estudiante | Historial de participación en voluntariados | Como estudiante, quiero consultar mi historial de voluntariados completados con fechas y horas acreditadas, para llevar un registro verificable de mi trayectoria social. |
| HU14 | EP03 | Usuario | Catálogo normalizado de distritos del Perú | Como usuario, quiero seleccionar mi departamento, provincia o distrito desde el catálogo estructurado del Perú (`PeruDistricts`), para estandarizar ubicaciones al editar perfiles o crear convocatorias. |
| HU15 | EP03 | Estudiante | Preferencias de causas de interés | Como estudiante, quiero configurar y actualizar mis causas de interés en mi perfil (`preferences`), para reflejar mis áreas de afinidad social dentro de la plataforma. |
| HU16 | EP03 | Estudiante | Consulta offline de catálogo y favoritos | Como estudiante, quiero consultar las convocatorias y favoritos sincronizados localmente (`Room3` en Android y `sqflite` en Flutter/iOS), para revisar información relevante aun sin conexión temporal. |
| HU17 | EP04 | Estudiante | Nivel de progreso y horas certificadas | Como estudiante voluntario, quiero visualizar mi nivel acumulado (`Iniciado`, `Activo`, `Comprometido`, `Líder Social`) y total de horas acreditadas, para monitorear mi avance de impacto social. |
| HU18 | EP04 | Estudiante | Insignias digitales por horas acumuladas | Como voluntario, quiero desbloquear insignias digitales (`bronze`, `silver`, `gold`, `platinum`) conforme incremento mis horas verificadas, para obtener reconocimiento visible por mi constancia. |
| HU19 | EP04 | Estudiante | Certificado digital verificable SHA-256 + HMAC-SHA256 | Como estudiante, quiero consultar los certificados digitales emitidos tras acreditar mi asistencia (`verificationHash` SHA-256, firma `issuerSignature` HMAC-SHA256 e `integrityVerified`), para sustentar mi participación ante terceros. |
| HU20 | EP04 | Usuario | Generación y escaneo QR de verificación | Como usuario, quiero visualizar el código QR del certificado y escanear códigos QR con la cámara móvil (`CameraX + ML Kit / ZXing` en Android y `mobile_scanner` en iOS) contra `/api/v1/certificados/verificar/{hash}`, para validar su autenticidad al instante. |
| HU21 | EP05 | Estudiante | Postulación con reserva automática de vacante | Como estudiante, quiero postularme a una convocatoria abierta con validación previa de disponibilidad y reserva automática de cupo, para asegurar mi vacante sin sobreinscripciones (`HTTP 409`). |
| HU22 | EP05 | Estudiante | Seguimiento de estado de mis postulaciones | Como estudiante, quiero visualizar el listado actualizado de mis postulaciones enviadas y su estado (`PENDIENTE`, `ACEPTADA`, `RECHAZADA`, `CANCELADA`), para saber si fui admitido en cada proyecto. |
| HU23 | EP05 | Estudiante | Cancelación de postulación y liberación de cupo | Como estudiante, quiero cancelar una postulación activa cuando no pueda asistir, para liberar automáticamente la vacante reservada a favor de otro participante. |
| HU24 | EP05 | Estudiante | Detalle completo de la convocatoria | Como estudiante, quiero revisar la información completa de una convocatoria (descripción, causa, fecha de inicio, horario, horas calculadas, distrito, mapa OSM, vacantes y reseñas), para decidir con certeza antes de postular. |
| HU25 | EP06 | Estudiante | Filtro rápido de oportunidades guardadas | Como estudiante, quiero filtrar el catálogo móvil por la pestaña o chip `Saved / Favoritos`, para acceder directamente a las convocatorias que guardé previamente. |
| HU26 | EP06 | Organización | Cálculo automático de horas desde horario | Como organización, quiero ingresar fecha y rango horario mediante selectores visuales calculando automáticamente las horas efectivas de la convocatoria, para evitar errores manuales de duración. |
| HU27 | EP06 | Estudiante | Guardado local persistente de favoritos | Como estudiante, quiero marcar y desmarcar convocatorias como favoritas persistiendo dicha selección en la base local (`Room3` / `sqflite`), para conservar mi lista de interés entre sesiones. |
| HU28 | EP07 | Usuario | Bandeja de notificaciones con polling y alerta sonora | Como usuario autenticado, quiero recibir notificaciones automáticas in-app mediante polling periódico (20 s) con alerta sonora nativa (`.ogg`/`.caf`), para enterarme oportunamente de postulaciones y certificados emitidos. |
| HU29 | EP07 | Usuario | Marcado de lectura individual y masivo | Como usuario, quiero marcar una notificación específica o toda mi bandeja como leída, para mantener ordenada mi bandeja de entrada. |
| HU30 | EP07 | Usuario | Filtro de notificaciones no leídas | Como usuario, quiero alternar la vista de la bandeja de notificaciones entre todas y únicamente no leídas, para priorizar alertas pendientes de revisión. |
| HU31 | EP07 | Usuario | Configuración de preferencias de notificación | Como usuario, quiero consultar y guardar mis preferencias de notificación por tipo de evento, para controlar qué avisos in-app deseo mantener activos. |
| HU32 | EP08 | Estudiante | Comentario sobre experiencia con ONG | Como estudiante, quiero redactar un comentario descriptivo tras completar una actividad, para compartir retroalimentación constructiva sobre la organización responsable. |
| HU33 | EP08 | Estudiante | Calificación cuantitativa a la organización | Como estudiante, quiero calificar con puntuación de 1 a 5 estrellas a la organización organizadora de una actividad, para reflejar la calidad de la experiencia vivida. |
| HU34 | EP08 | Usuario | Consulta de calificación y reseñas de la ONG | Como usuario, quiero visualizar la puntuación promedio y las reseñas históricas de una organización antes de postular o revisar un perfil, para tomar decisiones informadas. |
| HU35 | EP09 | Organización | Creación de convocatorias geolocalizadas | Como organización, quiero crear una convocatoria indicando título, descripción, causa, distrito, dirección, coordenadas, horario y límite de vacantes, para reclutar voluntarios universitarios. |
| HU36 | EP09 | Organización | Edición de convocatorias publicadas | Como organización, quiero editar los datos generales, horarios, ubicación o vacantes de una convocatoria existente, para mantener actualizada su información operativa. |
| HU37 | EP09 | Organización | Publicación y cierre de convocatorias | Como organización, quiero cambiar el estado de una convocatoria entre publicada (`PUBLICADA`) y cerrada (`CERRADA`), para habilitar o detener la recepción de nuevas postulaciones. |
| HU38 | EP09 | Organización | Gestión consolidada de proyectos propios (`My Projects`) | Como organización, quiero visualizar en una vista dedicada todas las convocatorias publicadas por mi organización, para administrar su estado e incidencias desde un mismo lugar. |
| HU39 | EP09 | Organización | Visualización de postulantes por convocatoria | Como organización, quiero listar los postulantes registrados en una convocatoria con su estado actual (`PENDIENTE`, `ACEPTADA`, `RECHAZADA`, `CANCELADA`), para iniciar la evaluación de candidatos. |
| HU40 | EP09 | Organización | Gestión del perfil institucional de la ONG | Como organización, quiero consultar y editar mi perfil institucional persistido (`GET/PUT /api/v1/organizations/me`: `organizationName`, `ruc`, `phoneNumber`, `district`, `address`, `description` y `website`), para mostrar datos verídicos a los estudiantes. |
| HU41 | EP10 | Organización | Aceptación de postulantes con notificación | Como organización, quiero aceptar la postulación de un estudiante confirmando su incorporación oficial y disparando una notificación automática in-app, para conformar el equipo de voluntarios. |
| HU42 | EP10 | Organización | Rechazo de postulantes con liberación de cupo | Como organización, quiero rechazar una postulación que no cumpla los criterios de la actividad liberando automáticamente la vacante reservada, para habilitar dicho cupo a otros estudiantes. |
| HU43 | EP10 | Organización | Consulta de perfil de postulante y avisos | Como organización, quiero inspeccionar los datos de perfil de los postulantes vinculados y enviar avisos informativos específicos a participantes, para coordinar detalles previos a la jornada. |
| HU44 | EP11 | Organización | Gestión del ciclo de vida de actividades en campo | Como organización, quiero crear actividades operativas vinculadas a una convocatoria e iniciarlas o finalizarlas (`PATCH /iniciar`, `PATCH /finalizar`), para ordenar la ejecución en campo. |
| HU45 | EP11 | Organización | Registro de asistencia efectiva y horas acreditadas | Como organización, quiero registrar la asistencia (`isPresent`: `true`/`false`) y las horas acreditadas (`certifiedHours`) de cada participante aceptado, para dejar evidencia auditable y habilitar su certificado. |
| HU46 | EP11 | Organización | Evaluación de desempeño de voluntarios | Como organización, quiero calificar (1 a 5 estrellas) y comentar el desempeño de los voluntarios al concluir una actividad, para consolidar referencias sobre su participación. |
| HU47 | EP11 | Organización | Historial de evaluaciones de participantes por proyecto | Como organización, quiero consultar las evaluaciones acumuladas de los participantes vinculados a una convocatoria, para revisar su trayectoria antes de futuras coordinaciones. |
| HU48 | EP12 | Usuario | Seguimiento de participantes y estado de asistencia | Como usuario vinculado, quiero consultar la lista de participantes aceptados y su estado de asistencia por actividad (`MisActividades` / `OrganizationActivities`), para verificar la conformación operativa de la jornada. |
| HU49 | EP12 | Organización | Supervisión operativa de cupos por proyecto | Como organización, quiero visualizar de forma comparativa vacantes disponibles, ocupadas y resumen de estado en cada proyecto (`ManageProject`), para monitorear el llenado de mis convocatorias. |
| HU50 | EP12 | Usuario | Información pública y descarga móvil en Landing Page | Como estudiante u organización visitante, quiero consultar en la Landing Page bilingüe (`en`/`es`) la propuesta de BlockVoluntariado y acceder al enlace directo de descarga móvil Android, para incorporarme al ecosistema. |

#### Especificación Gherkin de Historias Nucleares (Criterios de Aceptación)

A continuación, se formalizan los criterios de aceptación bajo la sintaxis **Given-When-Then (Gherkin)** verificados en los flujos implementados del backend y clientes móviles:

```gherkin
Feature: Registro Ético y Autenticación JWT (HU07, HU08, HU09)
  Scenario: Inicio de sesión exitoso con credenciales universitarias y emisión de JWT
    Given que el estudiante ha completado su registro aceptando los Términos ACM/IEEE, CIP y Ley 29733
    When ingresa su correo electrónico y contraseña en la pantalla de Login
    And pulsa el botón "Sign In" invocando POST /api/v1/auth/login
    Then el backend valida las credenciales BCrypt y retorna un token JWT firmado junto con el rol "ROLE_STUDENT"
    And la aplicación móvil almacena la sesión localmente y redirige al catálogo de oportunidades.

Feature: Descubrimiento y Filtrado por Causa y Proximidad GPS (HU01, HU02, HU03, HU04)
  Scenario: Filtrado por causa social y ordenamiento por distancia Haversine
    Given que el estudiante se encuentra autenticado en la pantalla principal de exploración
    And otorga permisos de ubicación GPS en su dispositivo móvil
    When selecciona la causa "Medio Ambiente" y activa el filtro de cercanía ("Near me")
    Then la aplicación consulta las convocatorias activas desde la API REST o caché local (Room3/sqflite)
    And ordena ascendentemente los resultados calculando la distancia en kilómetros con la fórmula Haversine.

Feature: Postulación con Reserva Automática y Cancelación de Vacante (HU21, HU23)
  Scenario: Reserva de cupo al postular y liberación al cancelar
    Given que el estudiante visualiza una convocatoria en estado "PUBLICADA" con 5 vacantes disponibles
    When presiona "Postular" invocando POST /api/v1/convocatorias/{id}/postulaciones
    Then el sistema crea la postulación con estado "PENDIENTE", descuenta a 4 vacantes disponibles y notifica a la ONG
    When posteriormente el estudiante cancela dicha postulación mediante PATCH /api/v1/postulaciones/{id}/cancelar
    Then el estado cambia a "CANCELADA" y el sistema restituye a 5 las vacantes disponibles.

Feature: Control de Asistencia Efectiva en Campo por ONG (HU44, HU45)
  Scenario: Registro de asistencia efectiva y habilitación de acreditación de horas
    Given que la organización ha iniciado una actividad vinculada a su convocatoria
    And accede a la vista de participantes aceptados en la jornada
    When marca al estudiante participante como presente ("isPresent = true") con 4 horas acreditadas mediante POST /api/v1/actividades/{id}/asistencias
    Then el backend persiste la asistencia auditada con marca de tiempo y actualiza las horas acreditadas del voluntario.

Feature: Emisión y Verificación Criptográfica QR + HMAC-SHA256 de Certificado (HU19, HU20)
  Scenario: Generación y validación de integridad de constancia digital
    Given que el estudiante cuenta con asistencia confirmada ("isPresent = true") y horas acreditadas mayores a cero
    When la plataforma emite el certificado mediante POST /api/v1/volunteers/{id}/certificados
    Then el backend calcula el hash "SHA-256" ("verificationHash") y la firma "HMAC-SHA256" ("issuerSignature")
    And al escanear el código QR desde Android o iOS contra GET /api/v1/certificados/verificar/{hash}, el sistema retorna "integrityVerified = true".
```

#### Technical Stories (`TS01`–`TS05` — Rol: `Developer`)

| Story ID | Usuario | Título | Descripción | Criterio Gherkin (Given / When / Then) |
|:---:|---|---|---|---|
| **TS01** | Developer | API REST DDD y Seguridad JWT/OpenAPI | Como `Developer`, quiero estructurar los servicios RESTful bajo arquitectura limpia DDD en Spring Boot `4.0.6` (Java 21) con autenticación JWT y especificación OpenAPI 3.1, para exponer endpoints seguros y documentados. | **Given** un endpoint protegido en `/api/v1/**` / **When** un cliente realiza una petición HTTP con `Authorization: Bearer <JWT>` / **Then** `WebSecurityConfiguration` valida el token sin estado y SpringDoc expone las `49` rutas (`57` operaciones) en Swagger UI. |
| **TS02** | Developer | Arquitectura Cliente Flutter/iOS Cupertino | Como `Developer`, quiero estructurar la aplicación Flutter/iOS con Clean Architecture, inyección mediante `get_it`, tema `Cupertino` Flat UI y consumo REST hacia Render, para mantener paridad multiplataforma con Android. | **Given** la configuración `ApiConfig` apuntando al entorno productivo / **When** la app inicia mediante `service_locator.dart` / **Then** resuelve repositorios e interfaces `Cupertino` sin errores y ejecuta la navegación completa iOS/Android. |
| **TS03** | Developer | Persistencia Cloud SSL y Despliegue Render | Como `Developer`, quiero provisionar la base de datos `Aiven for MySQL 8.4.11` con TLS/SSL y el contenedor Docker en Render (`eclipse-temurin:21-jre-noble`) junto a `DemoDataSeeder`, para operar en producción 24/7. | **Given** las variables de entorno JDBC SSL y credenciales JWT en Render / **When** arranca el perfil `prod` (`application-prod.properties`) / **Then** Hibernate sincroniza las `13` tablas y siembra los datos semilla idempotentes si la base está vacía. |
| **TS04** | Developer | Persistencia Local Offline-First Multiplataforma | Como `Developer`, quiero implementar almacenamiento SQLite local con `androidx.room3` (`AndroidSQLiteDriver`) en Android y `sqflite` en Flutter/iOS, para persistir convocatorias, perfiles y favoritos ante desconexiones. | **Given** respuesta exitosa de red en Android o iOS / **When** el repositorio almacena entidades en `Room3` (`3` tablas) o `sqflite` (`5` tablas) / **Then** una recarga sin conectividad muestra los datos cacheados sin fallos. |
| **TS05** | Developer | Pipelines CI/CD Firebase y Suites Automatizadas | Como `Developer`, quiero automatizar la compilación y distribución APK en Firebase App Distribution mediante GitHub Actions y validar suites reales JUnit 5/Cucumber, JUnit 4 y Flutter Test, para asegurar calidad continua. | **Given** un push hacia la rama principal de `platform`, `android` o `iOS` / **When** se ejecutan las pruebas locales y workflows de CI / **Then** pasan las `18` pruebas Backend, `19` pruebas Android y `20` pruebas Flutter/iOS generando el APK distribuible. |

#### Spike Stories (`SPK01`–`SPK03` — Investigación y Prueba de Concepto)

| Spike ID | Timebox | Pregunta Técnica / Hipótesis | Criterio de Aceptación / Definition of Done (Given / When / Then) | Resultado Técnico Adoptado |
|:---:|:---:|---|---|---|
| **SPK01** | 8 h | ¿Es viable reemplazar servicios propietarios de mapas de pago por OpenStreetMap (`osmdroid` / tiles estáticos OSM) + Nominatim garantizando geocodificación y cálculo de distancia Haversine en Android y Flutter? | **Given** direcciones urbanas de distritos del Perú / **When** se ejecuta la prueba de concepto contra Nominatim API y renderizado de tiles OSM / **Then** se obtienen coordenadas válidas sin clave de facturación y `DistanceCalculator` calcula distancias con precisión $< 1\%$. | Aprobado e implementado en Sprint 3 (`OsmMapView.kt`, `NominatimService.kt` y `LocationHelper.kt` / `location_service.dart`). |
| **SPK02** | 6 h | ¿Cómo unificar la persistencia local SQLite offline manteniendo compatibilidad con KSP/Kotlin 2.3 en Android (`androidx.room3` con `AndroidSQLiteDriver`) y Flutter (`sqflite`)? | **Given** el catálogo de convocatorias, favoritos y perfil de usuario / **When** se evalúa la compilación y consulta local en ambos clientes / **Then** se define el esquema relacional local mínimo sin bloqueos del hilo principal UI. | Aprobado e implementado en Sprint 3 (`AppDatabase.kt` en Room3 y `app_database.dart` en `sqflite`). |
| **SPK03** | 6 h | ¿Qué mecanismo criptográfico liviano y estándar permite validar la autenticidad de constancias sin infraestructura PKI externa y conectarlo al lector QR móvil? | **Given** los datos del estudiante, convocatoria y código de certificado / **When** se prueba el pipeline `SHA-256` (`documentHash`) + `HMAC-SHA256` (`issuerSignature`) codificado en payload QR / **Then** la cámara móvil (`CameraX+ML Kit`/`mobile_scanner`) verifica en `< 1 s` mediante `/api/v1/certificados/verificar/{hash}`. | Aprobado e implementado en Sprint 3 (`DigitalCertificate.java`, `QrCodeHelper.kt`, `QrPayloadParser.kt` y `qr_payload_parser.dart`). |

<div style="page-break-before: always;"></div>

### 2.4.2. Impact Mapping
 <img src="assets/md-images-chapter1/ImpactMapping_BlockVoluntariado.png">

### 2.4.3. Product Backlog

**Trazabilidad integral:** El Product Backlog consolida los **55 ítems entregables** implementados del producto (`50` User Stories funcionales `HU01`–`HU50` + `5` Technical Stories `TS01`–`TS05`), priorizados estrictamente por valor de negocio (sin iniciar por módulos de autenticación/seguridad) y asignados de manera unívoca a **Sprint 1 (`64 SP`)**, **Sprint 2 (`43 SP`)** y **Sprint 3 (`74 SP`)**, totalizando **181 Story Points** en concordancia exacta con las actas de Sprint Planning del Capítulo IV.

Cada elemento del backlog representa una funcionalidad o habilitador técnico verificable dentro del código fuente real del backend Spring Boot, Android Kotlin, Flutter/iOS o Landing Page. Los Story Points utilizan exclusivamente la escala Fibonacci (`2`, `3`, `5`) según complejidad relativa e integración entre capas.

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

| # Orden | Story ID | Tipo | Sprint | Descripción | Story Points |
|---:|:---:|:---:|:---:|---|---:|
| 1 | `HU01` | User Story | Sprint 1 | Como estudiante, quiero explorar el catálogo actualizado de convocatorias activas para descubrir oportunidades reales de voluntariado. | 5 |
| 2 | `HU24` | User Story | Sprint 1 | Como estudiante, quiero revisar el detalle completo de una convocatoria antes de postular para conocer requisitos, horario, mapa, vacantes y reseñas. | 3 |
| 3 | `HU02` | User Story | Sprint 1 | Como estudiante, quiero filtrar las convocatorias por tipo de causa social para enfocar mi búsqueda en temas que me motiven. | 3 |
| 4 | `HU03` | User Story | Sprint 1 | Como estudiante, quiero buscar convocatorias por palabra clave de título, descripción, causa o distrito para localizar actividades relevantes. | 3 |
| 5 | `HU21` | User Story | Sprint 1 | Como estudiante, quiero postularme a una convocatoria abierta con validación previa y reserva automática de cupo para asegurar mi participación. | 5 |
| 6 | `HU35` | User Story | Sprint 1 | Como ONG, quiero crear convocatorias geolocalizadas con causa, horario, distrito y límite de vacantes para reclutar voluntarios universitarios. | 5 |
| 7 | `HU38` | User Story | Sprint 1 | Como ONG, quiero consultar todas mis convocatorias publicadas en una vista de proyectos para administrarlas desde un solo lugar. | 3 |
| 8 | `HU39` | User Story | Sprint 1 | Como ONG, quiero visualizar los postulantes inscritos en una convocatoria junto a su estado actual para iniciar la selección. | 3 |
| 9 | `HU41` | User Story | Sprint 1 | Como ONG, quiero aceptar la postulación de un voluntario incorporándolo a la actividad y generando una notificación automática. | 3 |
| 10 | `HU42` | User Story | Sprint 1 | Como ONG, quiero rechazar una postulación liberando automáticamente la vacante reservada para reabrir dicho cupo a otros estudiantes. | 3 |
| 11 | `HU36` | User Story | Sprint 1 | Como ONG, quiero editar los datos, horarios, ubicación o vacantes de una convocatoria existente para mantener su información vigente. | 3 |
| 12 | `HU37` | User Story | Sprint 1 | Como ONG, quiero publicar o cerrar manualmente una convocatoria (`PUBLICADA`/`CERRADA`) para habilitar o detener la recepción de postulantes. | 2 |
| 13 | `HU45` | User Story | Sprint 1 | Como ONG, quiero registrar la asistencia efectiva (`isPresent`) y `certifiedHours` de los participantes aceptados para respaldar su participación. | 5 |
| 14 | `HU12` | User Story | Sprint 1 | Como estudiante, quiero consultar y editar mi perfil universitario (nombre, apellido, DNI, universidad, código, teléfono, causas y disponibilidad) ante las ONG. | 3 |
| 15 | `HU07` | User Story | Sprint 1 | Como estudiante, quiero registrarme como `ROLE_STUDENT` aceptando los Términos ACM/IEEE, CIP y Ley 29733 para acceder a la plataforma. | 3 |
| 16 | `HU08` | User Story | Sprint 1 | Como ONG, quiero registrarme como `ROLE_ORGANIZATION` para habilitar las funciones organizacionales en backend y clientes móviles. | 3 |
| 17 | `HU09` | User Story | Sprint 1 | Como usuario registrado, quiero iniciar sesión con correo y contraseña obteniendo un token JWT persistido localmente. | 3 |
| 18 | `HU50` | User Story | Sprint 1 | Como visitante (estudiante u ONG), quiero consultar la Landing Page bilingüe (`en`/`es`) y descargar la aplicación Android desde un canal oficial. | 3 |
| 19 | `TS01` | Technical | Sprint 1 | Como `Developer`, quiero estructurar la API REST DDD en Spring Boot `4.0.6` (Java 21) con seguridad JWT y OpenAPI 3.1 (`49` rutas / `57` operaciones). | 3 |
| 20 | `HU22` | User Story | Sprint 2 | Como estudiante, quiero consultar mis postulaciones enviadas y su estado (`PENDIENTE`, `ACEPTADA`, `RECHAZADA`, `CANCELADA`) para hacer seguimiento. | 3 |
| 21 | `HU10` | User Story | Sprint 2 | Como usuario, quiero recorrer un onboarding introductorio y cerrar sesión con confirmación explícita para proteger mi cuenta. | 2 |
| 22 | `HU15` | User Story | Sprint 2 | Como estudiante, quiero configurar y actualizar mis causas de interés en el perfil (`preferences`) para reflejar mis áreas de afinidad social. | 3 |
| 23 | `HU13` | User Story | Sprint 2 | Como estudiante, quiero consultar mi historial cronológico de voluntariados completados para llevar registro de mi participación. | 3 |
| 24 | `HU44` | User Story | Sprint 2 | Como ONG, quiero crear actividades operativas vinculadas a una convocatoria e iniciarlas o finalizarlas (`PATCH /iniciar`, `.../finalizar`). | 3 |
| 25 | `HU48` | User Story | Sprint 2 | Como usuario vinculado, quiero consultar la lista de participantes aceptados y su estado de asistencia por actividad (`MisActividades`). | 3 |
| 26 | `HU17` | User Story | Sprint 2 | Como estudiante, quiero visualizar mi nivel acumulado (`Iniciado`, `Activo`, `Comprometido`, `Líder Social`) y total de horas certificadas. | 3 |
| 27 | `HU18` | User Story | Sprint 2 | Como estudiante, quiero desbloquear insignias digitales (`bronze`, `silver`, `gold`, `platinum`) según mis horas acumuladas en actividades verificadas. | 3 |
| 28 | `HU29` | User Story | Sprint 2 | Como usuario, quiero marcar una notificación individual o toda la bandeja como leída para mantener ordenada mi bandeja de entrada. | 2 |
| 29 | `HU30` | User Story | Sprint 2 | Como usuario, quiero filtrar la bandeja de notificaciones entre todas y únicamente no leídas para priorizar avisos pendientes. | 2 |
| 30 | `HU31` | User Story | Sprint 2 | Como usuario, quiero consultar y guardar mis preferencias de notificación por tipo de evento desde mi bandeja de ajustes. | 2 |
| 31 | `HU32` | User Story | Sprint 2 | Como estudiante, quiero redactar un comentario descriptivo tras completar una actividad para brindar retroalimentación sobre la ONG. | 3 |
| 32 | `HU33` | User Story | Sprint 2 | Como estudiante, quiero calificar con puntuación de 1 a 5 estrellas a la organización responsable tras completar un voluntariado. | 3 |
| 33 | `HU43` | User Story | Sprint 2 | Como ONG, quiero consultar los datos de perfil de un postulante y emitir avisos informativos a participantes (`POST /api/v1/notificaciones/enviar`). | 2 |
| 34 | `HU46` | User Story | Sprint 2 | Como ONG, quiero calificar y comentar el desempeño de un voluntario al culminar una actividad para dejar referencia de su participación. | 3 |
| 35 | `TS02` | Technical | Sprint 2 | Como `Developer`, quiero estructurar la aplicación Flutter/iOS (`Clean Architecture` + `Cupertino Flat UI` + `get_it`) integrada a la API REST. | 3 |
| 36 | `HU19` | User Story | Sprint 3 | Como estudiante, quiero visualizar los certificados digitales emitidos tras mi asistencia (`verificationHash` SHA-256 y firma `issuerSignature` HMAC-SHA256). | 5 |
| 37 | `HU20` | User Story | Sprint 3 | Como usuario, quiero visualizar y escanear códigos QR (`CameraX + ML Kit / ZXing` y `mobile_scanner`) contra `/api/v1/certificados/verificar/{hash}` para validar autenticidad. | 5 |
| 38 | `HU04` | User Story | Sprint 3 | Como estudiante, quiero ordenar las convocatorias según mi distancia GPS actual mediante cálculo Haversine (`Near me`) para reducir traslados. | 5 |
| 39 | `HU05` | User Story | Sprint 3 | Como estudiante, quiero visualizar las convocatorias geolocalizadas sobre mapas abiertos de OpenStreetMap (`osmdroid` y vista OSM en iOS). | 5 |
| 40 | `HU06` | User Story | Sprint 3 | Como ONG, quiero geocodificar automáticamente direcciones mediante OpenStreetMap Nominatim al registrar la ubicación de una convocatoria. | 3 |
| 41 | `HU16` | User Story | Sprint 3 | Como estudiante, quiero consultar convocatorias y favoritos cacheados sin conexión mediante persistencia local (`Room3` en Android y `sqflite` en iOS). | 5 |
| 42 | `HU27` | User Story | Sprint 3 | Como estudiante, quiero guardar y retirar convocatorias en mi lista local persistida de favoritos entre sesiones. | 3 |
| 43 | `HU25` | User Story | Sprint 3 | Como estudiante, quiero filtrar rápidamente mi catálogo móvil mediante la vista `Saved / Favoritos`. | 2 |
| 44 | `HU23` | User Story | Sprint 3 | Como estudiante, quiero cancelar una postulación activa liberando automáticamente el cupo reservado para otros estudiantes. | 3 |
| 45 | `HU28` | User Story | Sprint 3 | Como usuario, quiero recibir notificaciones automáticas in-app vía polling (20 s) con alerta sonora nativa (`.ogg`/`.caf`). | 5 |
| 46 | `HU40` | User Story | Sprint 3 | Como ONG, quiero consultar y editar mi perfil institucional persistido (`GET/PUT /api/v1/organizations/me`: `organizationName`, `ruc`, `phoneNumber`, `district`, `address`, `description`, `website`). | 3 |
| 47 | `HU26` | User Story | Sprint 3 | Como ONG, quiero definir fechas y rangos horarios mediante selectores visuales calculando automáticamente las horas efectivas de la convocatoria. | 3 |
| 48 | `HU14` | User Story | Sprint 3 | Como usuario, quiero seleccionar ubicaciones desde el catálogo normalizado de distritos del Perú (`PeruDistricts`) para evitar errores de digitación. | 2 |
| 49 | `HU34` | User Story | Sprint 3 | Como usuario, quiero visualizar la puntuación promedio y reseñas históricas de una organización en el detalle o perfil de proyecto. | 3 |
| 50 | `HU47` | User Story | Sprint 3 | Como ONG, quiero consultar las evaluaciones acumuladas de los participantes vinculados a una convocatoria (`GET /api/v1/evaluaciones/convocatoria/{id}/participantes`). | 3 |
| 51 | `HU49` | User Story | Sprint 3 | Como ONG, quiero supervisar el estado operativo de vacantes disponibles, ocupadas y progreso en cada proyecto (`ManageProject`). | 3 |
| 52 | `HU11` | User Story | Sprint 3 | Como usuario, quiero alternar dinámicamente entre tema Claro/Oscuro y lenguaje bilingüe (`en_US` por defecto / `es_419`) en ambas apps móviles. | 3 |
| 53 | `TS03` | Technical | Sprint 3 | Como `Developer`, quiero desplegar el backend en Render (Docker `21-jre-noble`) conectado a `Aiven for MySQL 8.4.11` (SSL) con `DemoDataSeeder`. | 5 |
| 54 | `TS04` | Technical | Sprint 3 | Como `Developer`, quiero consolidar las bases locales `Room3` (`3` tablas) y `sqflite` (`5` tablas) con caché sin fallbacks simulados. | 5 |
| 55 | `TS05` | Technical | Sprint 3 | Como `Developer`, quiero automatizar los workflows de Firebase App Distribution y validar `18` tests Backend, `19` Android y `20` Flutter/iOS. | 3 |

| Sprint | Rango en Backlog | Cantidad de Ítems | Suma de Story Points | Estado al Cierre TB2 |
|---|---|:---:|:---:|:---:|
| **Sprint 1 (TB1)** | `#1` a `#19` (`18` HUs + `TS01`) | 19 | **64 SP** | `100% Done` |
| **Sprint 2 (AV2)** | `#20` a `#35` (`15` HUs + `TS02`) | 16 | **43 SP** | `100% Done` *(paridades Room3/Render consolidadas en Sprint 3)* |
| **Sprint 3 (TB2)** | `#36` a `#55` (`17` HUs + `TS03`–`TS05`) | 20 | **74 SP** | `100% Done` |
| **Total del Producto** | **`HU01`–`HU50` + `TS01`–`TS05`** | **55** | **181 SP** | **`100% Done` + 3 Spikes (`20 h`)** |

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

## 2.5. Strategic-Level Domain-Driven Design
El Strategic-Level Domain-Driven Design permite analizar el sistema desde una perspectiva de alto nivel, identificando las principales áreas funcionales del negocio y estableciendo límites claros entre ellas.

Para BlockVoluntariado, este análisis parte de los procesos principales identificados previamente mediante entrevistas, User Stories, Impact Mapping y Big Picture EventStorming.

El objetivo es reconocer las responsabilidades principales del sistema y determinar qué partes del dominio pueden ser agrupadas posteriormente en posibles Bounded Contexts.

De esta manera, se busca evitar que todas las funcionalidades del sistema se encuentren mezcladas dentro de un único modelo, permitiendo una mejor organización del dominio y facilitando el desarrollo futuro de la solución.

---

### 2.5.1. EventStorming
#### Procedimiento aplicado para la elaboración del EventStorming

El modelo recoge los eventos de negocio de BlockVoluntariado. A continuación se documentan las fases aplicadas durante la construcción del tablero de EventStorming del equipo:

1. **Definir el alcance y los participantes.** Delimitar el ciclo de vida de una convocatoria, desde su creación por una ONG hasta la certificación de la participación, considerando estudiantes y organizaciones.
2. **Descubrir eventos de dominio.** Escribir hechos relevantes en tiempo pasado, por ejemplo `Convocatoria publicada`, `Postulación enviada`, `Postulación aceptada` y `Asistencia registrada`.
3. **Ordenar los eventos temporalmente.** Organizar la secuencia principal, añadir ramificaciones como `Postulación rechazada` y detectar situaciones alternativas.
4. **Incorporar comandos y actores.** Asociar acciones que originan los eventos: `Publicar convocatoria` (ONG), `Enviar postulación` (estudiante), `Aceptar postulante` (ONG) y `Registrar asistencia` (ONG).
5. **Identificar reglas, políticas y agregados.** Describir restricciones, como no superar vacantes y no emitir certificados sin participación validada; asociarlas a `Convocatoria`, `Postulación` y `Participación`.
6. **Detectar puntos críticos y preguntas abiertas.** Determinar cómo se validan horas, quién aprueba certificados y cuándo se notifica un cambio; registrar decisiones pendientes sin presentarlas como reglas implementadas.
7. **Agrupar eventos por capacidad de negocio.** Detectar contextos candidatos y contrastar los límites con el lenguaje ubicuo y los casos de uso.
8. **Revisar y refinar el modelo.** Verificar consistencia con entrevistas, User Stories y el mapa de contextos, documentando los cambios.

**Secuencia de negocio validada:** `Convocatoria creada` → `Convocatoria publicada` → `Postulación enviada` → (`Postulación aceptada` o `Postulación rechazada`) → `Asistencia registrada` → `Voluntariado completado` → `Certificado generado`.

*La secuencia fue contrastada con el flujo implementado en los controladores de dominio y los Bounded Contexts.*

![EventStorming: tablero del proyecto](assets/md-images-chapter2/EventStorming.png)

*Figura 2.5.1. Borrador visual consolidado de EventStorming del proyecto en Miro (versión exploratoria inicial previa al refinamiento en 8 Bounded Contexts para TB2).*

#### 2.5.1.1. Candidate Context Discovery

A partir del EventStorming realizado para BlockVoluntariado se identificaron diferentes grupos de eventos, comandos y entidades que presentan responsabilidades relacionadas entre sí.

El objetivo del Candidate Context Discovery es detectar posibles límites dentro del dominio para separar las funcionalidades del sistema en áreas con responsabilidades específicas. Estos límites servirán posteriormente como base para definir los Bounded Contexts de la solución.

Para BlockVoluntariado se identificaron los siguientes candidatos:

| Candidate Context | Responsabilidad principal | Eventos relacionados |
|---|---|---|
| **Identity and Access Management** | Gestionar el registro, autenticación y acceso de los usuarios al sistema. | Estudiante registrado, ONG registrada, sesión iniciada, credenciales validadas. |
| **Volunteer Management** | Gestionar la información, DNI, universidad, intereses, habilidades y perfil de los voluntarios. | Perfil de voluntario actualizado, preferencias registradas, horas acumuladas consultadas. |
| **Organization Management** | Gestionar la identidad institucional, perfil público, RUC, distrito y datos de contacto de las organizaciones sociales (ONG). | Organización registrada, perfil institucional inicializado, perfil de ONG actualizado, nombre de organización resuelto. |
| **Volunteering Management** | Gestionar la creación, publicación, edición y cierre de oportunidades de voluntariado. | Convocatoria creada, requisitos definidos, voluntariado publicado, convocatoria actualizada, convocatoria cerrada. |
| **Application Management** | Gestionar las postulaciones realizadas por los estudiantes y la evaluación por parte de las ONG. | Postulación enviada, postulación revisada, postulación aceptada, postulación rechazada, postulación cancelada. |
| **Participation Management** | Gestionar la participación de los voluntarios durante el desarrollo de las actividades. | Participación confirmada, asistencia registrada, actividad iniciada, actividad finalizada. |
| **Recognition and Evaluation** | Gestionar las evaluaciones, certificados, horas registradas y reconocimiento de los participantes. | Voluntario evaluado, ONG calificada, horas registradas, certificado generado, firma verificada. |
| **Communication and Notifications** | Gestionar avisos, recordatorios y comunicaciones relacionadas con las actividades y postulaciones. | Resultado enviado al estudiante, recordatorio enviado, notificación generada, preferencia actualizada. |

Los candidatos identificados permiten organizar el dominio de BlockVoluntariado según las responsabilidades de cada proceso.

Esta división facilita que las funcionalidades relacionadas se mantengan agrupadas y reduce el acoplamiento entre diferentes partes del sistema.

Asimismo, los Candidate Contexts permiten establecer una primera aproximación a los Bounded Contexts que serán utilizados posteriormente en el diseño estratégico y táctico de la solución.

#### 2.5.1.1.1. Descripción de los Bounded Context identificados

A partir de la descomposición del dominio, del análisis estratégico y de la implementación real en el backend (`com.bv.platform.*`), se formalizan los **ocho Bounded Contexts** que estructuran la arquitectura de **BlockVoluntariado**:

**1. Identity and Access Management — Identidad y Acceso (Supporting Domain)**
* **Propósito:** Responsable del ciclo de registro, autenticación JWT sin estado y autorización para los dos roles operativos de alcance: estudiantes universitarios y ONG o fundaciones sociales.
* **Entidades y Agregados:** `User`, `Role` (`ROLE_STUDENT`, `ROLE_ORGANIZATION`), credenciales BCrypt y tokens Bearer JWT (`jjwt 0.12.6`).
* **Eventos Publicados:** `UserRegisteredEvent`, `UserAuthenticatedEvent`, `UserRoleAssignedEvent`.
* **Límites:** Gestiona la identidad y el token JWT de sesión sin estado mediante `WebSecurityConfiguration`; no administra la información de perfil personal de voluntarios ni los datos institucionales de cada ONG *(nota: la enumeración interna `Roles` del código conserva la constante legada `ROLE_ADMIN`, pero ninguna ruta REST ni flujo funcional vigente opera bajo dicho rol)*.

**2. Volunteer Management — Gestión de Voluntarios (Supporting Domain)**
* **Propósito:** Administra el perfil extendido del voluntario, registrando su documento DNI, universidad, código de estudiante, teléfono, intereses, disponibilidad horaria y horas acumuladas.
* **Entidades y Agregados:** `VolunteerProfile`, preferencias y disponibilidad de participación.
* **Eventos Publicados:** `VolunteerProfileUpdatedEvent`, `VolunteerPreferencesConfiguredEvent`.
* **Límites:** Suministra información del voluntario para procesos de emparejamiento y evaluación mediante `VolunteersContextFacade`; no decide la admisión a convocatorias ni emite reconocimientos.

**3. Organization Management — Gestión de Organizaciones (Supporting Domain)**
* **Propósito:** Administra la información institucional de las organizaciones sociales (ONG), inicializando automáticamente su perfil al registrarse y permitiendo su consulta y actualización (`organizationName`, `ruc`, `phoneNumber`, `district`, `address`, `description`, `website`).
* **Entidades y Agregados:** `OrganizationProfile` (Aggregate Root), `OrganizationProfileResource`, `UpdateOrganizationProfileResource`.
* **Integración y Servicios:** `OrganizationProfileService`, `OrganizationsController` (`/api/v1/organizations/me`, `/{userId}/profile`) y `OrganizationsContextFacade` (expone inicialización de perfil por defecto hacia `iam` y resuelve el nombre institucional hacia `Volunteering Management Core`).
* **Límites:** Protege los datos institucionales y valida la propiedad del perfil (`ROLE_ORGANIZATION`); no publica convocatorias ni administra postulaciones de estudiantes.

**4. Volunteering Management Core — Gestión de Convocatorias (Core Domain)**
* **Propósito:** Modela el corazón de la plataforma mediante la creación, configuración, publicación, actualización de cupos y cierre de oportunidades de voluntariado social.
* **Entidades y Agregados:** `Convocatoria` (Aggregate Root), `Horario`, `Ubicacion`, `EstadoConvocatoria` (`BORRADOR`, `PUBLICADA`, `CERRADA`).
* **Eventos Publicados:** `ConvocatoriaCreadaEvent`, `ConvocatoriaPublicadaEvent`, `VacantesAgotadasEvent`, `ConvocatoriaCerradaEvent`.
* **Límites:** Protege las invariantes de las convocatorias (fechas válidas, cupos no menores a ocupados, máquina de estados). No gestiona las solicitudes individuales de los postulantes.

**5. Application Management — Gestión de Postulaciones (Core Domain)**
* **Propósito:** Administra el flujo de admisión, emparejamiento y selección entre los voluntarios postulantes y las oportunidades activas de las organizaciones, reservando y liberando vacantes vía `VolunteeringContextFacade`.
* **Entidades y Agregados:** `Postulacion` (Aggregate Root), `EstadoPostulacion` (`PENDIENTE`, `ACEPTADA`, `RECHAZADA`, `CANCELADA`).
* **Eventos Publicados:** `PostulacionEnviadaEvent`, `PostulacionAceptadaEvent`, `PostulacionRechazadaEvent`, `PostulacionCanceladaEvent`.
* **Límites:** Controla que no existan postulaciones duplicadas y que solo la ONG propietaria de la convocatoria pueda decidir la admisión. La aceptación no certifica por sí misma la asistencia.

**6. Participation Management — Gestión de Participación y Asistencia (Supporting Domain)**
* **Propósito:** Supervisa la ejecución en campo de las actividades de voluntariado, sincronizando postulantes aceptados al iniciar, controlando el pase de asistencia individual o masivo y contabilizando las horas efectivas realizadas.
* **Entidades y Agregados:** `ActividadVoluntariado` (Aggregate Root), `AttendanceRecord`.
* **Eventos Publicados:** `ParticipacionIniciadaEvent`, `AsistenciaMarcadaEvent`, `HorasValidadasEvent`, `ActividadFinalizadaEvent`.
* **Límites:** Acredita formalmente el cumplimiento en campo de los voluntarios; proporciona la evidencia auditable que habilita la emisión posterior de certificados.

**7. Recognition & Evaluation — Evaluación y Reconocimiento (Supporting Domain)**
* **Propósito:** Gestiona las valoraciones recíprocas entre ONG y voluntarios y la generación de certificados digitales oficiales verificables con hash SHA-256 y firma HMAC-SHA256 del emisor.
* **Entidades y Agregados:** `DigitalCertificate` (Aggregate Root), `Evaluacion`.
* **Eventos Publicados:** `CertificadoGeneradoEvent`, `FeedbackRegistradoEvent`.
* **Límites:** Valida que exista evidencia de asistencia completada en el contexto de participación antes de firmar digitalmente cualquier certificado.

**8. Communication & Notifications — Comunicación y Notificaciones (Generic Domain)**
* **Propósito:** Gestiona el despacho reactivo de alertas in-app, preferencias de notificación, marcado de lectura y avisos automáticos ante cambios de estado de negocio.
* **Entidades y Agregados:** `Notification` (Aggregate Root), `NotificationPreference`.
* **Eventos Publicados:** `NotificacionEnviadaEvent`, `PreferenciasNotificacionActualizadasEvent`.
* **Límites:** Es un canal desacoplado que reacciona a invocaciones de otros contextos vía `NotificationsContextFacade`; no toma decisiones de negocio sobre convocatorias ni admisiones.

<div style="page-break-before: always;"></div>

#### 2.5.1.2. Domain Message Flow Modelling
La técnica de **Domain Message Flow Modelling** (siguiendo los lineamientos de [DDD Crew – Domain Message Flow Modelling](https://github.com/ddd-crew/domain-message-flow-modelling)) describe la coreografía de mensajes entre actores externos y Bounded Contexts, clasificando cada interacción en **Commands** (acciones imperativas), **Domain Events** (hechos ocurridos) y **Queries** (consultas de lectura).

Se modelan los tres escenarios operacionales nucleares vigentes en el backend y clientes móviles:

##### Escenario 1: Creación y Publicación de Convocatoria de Voluntariado
| N.º | Emisor | Tipo de Mensaje | Mensaje / Datos Clave | Contexto Receptor | Efecto en el Negocio |
|---:|---|---|---|---|---|
| 1 | Coordinador ONG | **Command** | `CreateConvocatoriaCommand` (título, fechas, horario, cupos, distrito, coordenadas) | Volunteering Management Core | Resuelve nombre institucional vía `OrganizationsContextFacade` y crea convocatoria en `BORRADOR` |
| 2 | Coordinador ONG | **Command** | `PublishConvocatoriaCommand` (`convocatoriaId`) | Volunteering Management Core | Activa el estado `PUBLICADA` habilitando visibilidad pública |
| 3 | Volunteering Core | **ACL / Call** | `NotificationsContextFacade.notifyAllStudents(...)` | Communication & Notifications | Persiste notificaciones in-app en MySQL (consultadas por los clientes mediante polling cada 20 s; sin servidor FCM externo) |

<div align="center" style="break-inside: avoid;">
  <img src="assets/diagramas/domain-message-flow-escenario-1.jpg" alt="Escenario 1: Creación y Publicación de Convocatoria" width="800" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.5.2.1. Borrador inicial en Miro (AV1/TB1): Domain Message Flow - Escenario 1, posteriormente refinado en el diagrama consolidado PlantUML (TB2) sustituyendo notificaciones FCM externas por notificaciones in-app e integrando <code>OrganizationsContextFacade</code>.</em></p>
</div>

##### Escenario 2: Búsqueda, Postulación, Reserva/Liberación de Vacantes y Selección
| N.º | Emisor | Tipo de Mensaje | Mensaje / Datos Clave | Contexto Receptor | Efecto en el Negocio |
|---:|---|---|---|---|---|
| 4 | Estudiante | **Query** | `GetFilteredConvocatoriasQuery` (`causa`, `distrito`, `estado`) | Volunteering Management Core | Retorna catálogo de oportunidades disponibles (complementado en cliente con búsqueda, favoritos y distancia Haversine) |
| 5 | Estudiante | **Command** | `CreatePostulacionCommand` (`convocatoriaId`, `volunteerId`, `motivationMessage`) | Application Management | Registra postulación `PENDIENTE`, verifica no duplicidad y invoca `VolunteeringContextFacade.reserveVacancy(...)` |
| 6 | Coordinador ONG | **Command** | `AcceptPostulacionCommand` / `RejectPostulacionCommand` | Application Management | Cambia estado a `ACEPTADA` o `RECHAZADA`; ante rechazo o cancelación (`CancelPostulacionCommand`) invoca `releaseVacancy(...)` |
| 7 | Application Mgmt | **ACL / Call** | `NotificationsContextFacade.createNotification(...)` | Communication & Notifications | Emite notificación in-app al coordinador de la ONG o al estudiante según la transición |

<div align="center" style="break-inside: avoid;">
  <img src="assets/diagramas/domain-message-flow-escenario-2.jpg" alt="Escenario 2: Búsqueda, Postulación y Selección de Voluntario" width="800" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.5.2.2. Borrador inicial en Miro (AV1/TB1): Domain Message Flow - Escenario 2, posteriormente refinado en PlantUML (TB2) incorporando reserva automática de cupo al postular y liberación en rechazo/cancelación.</em></p>
</div>

##### Escenario 3: Ejecución en Campo, Control de Asistencia y Certificación Verificable
| N.º | Emisor | Tipo de Mensaje | Mensaje / Datos Clave | Contexto Receptor | Efecto en el Negocio |
|---:|---|---|---|---|---|
| 8 | Coordinador ONG | **Command** | `RegisterAttendanceCommand` (`actividadId`, `volunteerId`, `isPresent`, `certifiedHours`) | Participation Management | Registra asistencia en campo (`asistencias`) con marca de tiempo y horas acreditadas |
| 9 | Estudiante / ONG | **Command** | `GenerateCertificateCommand` (`volunteerId`, `convocatoriaId`) | Recognition & Evaluation | Valida asistencia confirmada vía `Participation`, genera `verificationHash` (`SHA-256`) y firma `issuerSignature` (`HMAC-SHA256`) |
| 10 | Notifications | **ACL / Call** | `NotificationsContextFacade.createNotification(...)` | Communication & Notifications | Notifica al estudiante que su certificado digital verificable ha sido emitido |
| 11 | Estudiante / ONG | **Query** | `VerifyCertificateQuery` (`verificationHash`) | Recognition & Evaluation | Verifica integridad criptográfica desde la tarjeta o lector QR móvil (`integrityVerified = true`, sin descarga binaria PDF en servidor) |

<div align="center" style="break-inside: avoid;">
  <img src="assets/diagramas/domain-message-flow-escenario-3.jpg" alt="Escenario 3: Ejecución en Campo, Asistencia y Certificación" width="800" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.5.2.3. Borrador inicial en Miro (AV1/TB1): Domain Message Flow - Escenario 3, posteriormente refinado en PlantUML (TB2) reemplazando descarga PDF del servidor por verificación criptográfica <code>SHA-256 + HMAC-SHA256</code> y lectura QR.</em></p>
</div>

<div align="center" style="break-inside: avoid;">
  <img src="assets/diagramas/domain-message-flow.png" alt="Domain Message Flow Consolidado (Escenarios 1, 2 y 3) - BlockVoluntariado" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.5.2.4. Diagrama consolidado de Domain Message Flow (Escenarios 1, 2 y 3) renderizado desde PlantUML (código fuente en <code>assets/diagramas/plantuml/domain-message-flow.puml</code>).</em></p>
</div>

<div style="page-break-before: always;"></div>

#### 2.5.1.3. Bounded Context Canvases
El **Bounded Context Canvas** ([DDD Crew – Bounded Context Canvas](https://github.com/ddd-crew/bounded-context-canvas)) es un artefacto estructurado que formaliza el alcance, responsabilidades, modelo y contratos de cada contexto acotado.

> **Nota de evolución (TB1 → TB2):** Las capturas `Figura 2.5.3.1` a `Figura 2.5.3.4` reflejan los cuatro **Canvases iniciales elaborados en Miro** durante TB1; en el cierre técnico TB2 dichos contratos fueron actualizados (incorporando cancelación/liberación de vacantes y firma `HMAC-SHA256`) y completados con los **Canvases 5 al 8** para documentar los 8 Bounded Contexts implementados en código.

##### Canvas 1: Volunteering Management Core (Core Domain)
* **1. Name & Purpose:** `Volunteering Management Core`. Gobierna el ciclo de vida, configuración de vacantes, horarios y publicación de convocatorias de voluntariado social.
* **2. Strategic Classification:** *Core Domain*. Es el diferenciador estratégico del negocio que conecta la necesidad comunitaria con la oferta de participación universitaria.
* **3. Domain Roles:** Gestor del catálogo de oportunidades, regulador de vacantes y cálculo de duración horaria.
* **4. Inbound Communication:**
  * *Commands:* `CreateConvocatoriaCommand`, `UpdateConvocatoriaCommand`, `PublishConvocatoriaCommand`, `CloseConvocatoriaCommand`.
  * *Queries:* `GetFilteredConvocatoriasQuery`, `GetConvocatoriaByIdQuery`, `GetConvocatoriasByOrganizationIdQuery`.
* **5. Outbound Communication:**
  * *Events / Facades:* `ConvocatoriaCreadaEvent`, `ConvocatoriaPublicadaEvent`, `VacantesAgotadasEvent`, `ConvocatoriaCerradaEvent` (`VolunteeringContextFacade`).
* **6. Ubiquitous Language:** `Convocatoria`, `Horario`, `Ubicacion`, `Vacante`, `EstadoConvocatoria` (`BORRADOR`, `PUBLICADA`, `CERRADA`), Causa Social, Distrito.
* **7. Business Decisions & Invariants:**
  * Las transiciones permitidas respetan `BORRADOR` → `PUBLICADA` → `CERRADA`.
  * Una convocatoria cerrada no puede recibir nuevas postulaciones.
  * El cupo total (`totalVacancies`) debe ser positivo ($>0$) y no menor a `occupiedVacancies`.
* **8. Dependencies & Relationships:** Upstream respecto a `Application Management` y `Recognition & Evaluation` (*Customer/Supplier*); downstream de `Organization Management` para resolver el nombre institucional.

<div align="center" style="break-inside: avoid;">
  <img src="assets/md-images-chapter2/canvas-volunteering-management.jpg" alt="Bounded Context Canvas: Volunteering Management Core" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.5.3.1. Borrador inicial en Miro (TB1): Bounded Context Canvas - Volunteering Management Core, posteriormente actualizado hacia la especificación final TB2.</em></p>
</div>

##### Canvas 2: Application Management (Core Domain)
* **1. Name & Purpose:** `Application Management`. Administra las postulaciones de los estudiantes, la reserva/liberación automática de cupos y la decisión de admisión por parte de las organizaciones.
* **2. Strategic Classification:** *Core Domain*. Componente crítico de emparejamiento entre la demanda de voluntarios y la selección de la ONG.
* **3. Inbound Communication:**
  * *Commands:* `CreatePostulacionCommand`, `AcceptPostulacionCommand`, `RejectPostulacionCommand`, `CancelPostulacionCommand`.
  * *Queries:* `GetPostulacionesByConvocatoriaIdQuery`, `GetPostulacionesByVolunteerIdQuery`, `GetPostulacionByIdQuery`.
* **4. Outbound Communication:**
  * *Events / Facades:* `PostulacionEnviadaEvent`, `PostulacionAceptadaEvent`, `PostulacionRechazadaEvent`, `PostulacionCanceladaEvent`.
* **5. Ubiquitous Language:** `Postulacion`, Postulante, Admisión, Vacante Reservada, `EstadoPostulacion` (`PENDIENTE`, `ACEPTADA`, `RECHAZADA`, `CANCELADA`).
* **6. Business Decisions & Invariants:**
  * Un estudiante solo puede mantener una postulación activa por convocatoria (evita duplicidad y retorna conflicto `HTTP 409`).
  * Al postularse (`CreatePostulacionCommand`) se reserva automáticamente la vacante y se libera al rechazarse o cancelarse.
* **7. Dependencies & Relationships:** Downstream de `Volunteering Management Core` y `Volunteer Management`; Upstream de `Participation Management`.

<div align="center" style="break-inside: avoid;">
  <img src="assets/md-images-chapter2/canvas-application-management.jpg" alt="Bounded Context Canvas: Application Management" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.5.3.2. Borrador inicial en Miro (TB1): Bounded Context Canvas - Application Management, posteriormente refinado en TB2 con <code>CancelPostulacionCommand</code> y liberación de cupos.</em></p>
</div>

##### Canvas 3: Participation Management (Supporting Domain)
* **1. Name & Purpose:** `Participation Management`. Controla la ejecución operativa en campo de las actividades de voluntariado, el registro de asistencia (`isPresent`, `certifiedHours`) y el cómputo de horas auditables.
* **2. Strategic Classification:** *Supporting Domain*. Soporte operativo para verificar la participación efectiva de los voluntarios.
* **3. Inbound Communication:**
  * *Commands:* `CreateActividadCommand`, `StartActividadCommand`, `RegisterAttendanceCommand`, `FinishActividadCommand`.
  * *Queries:* `GetActividadByIdQuery`, `GetActividadesByConvocatoriaIdQuery`, `GetParticipantsByActividadQuery`.
* **4. Outbound Communication:**
  * *Events:* `ActividadIniciadaEvent`, `AsistenciaRegistradaEvent`, `HorasValidadasEvent`, `ActividadFinalizadaEvent`.
* **5. Dependencies & Relationships:** Downstream de `Application Management` y Upstream de `Recognition & Evaluation`.

<div align="center" style="break-inside: avoid;">
  <img src="assets/md-images-chapter2/canvas-participation-management.jpg" alt="Bounded Context Canvas: Participation Management" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.5.3.3. Borrador inicial en Miro (TB1): Bounded Context Canvas - Participation Management, posteriormente refinado hacia la implementación TB2.</em></p>
</div>

##### Canvas 4: Recognition and Evaluation (Supporting Domain)
* **1. Name & Purpose:** `Recognition and Evaluation`. Emisión de constancias digitales con hash `SHA-256` y firma `HMAC-SHA256` verificable vía QR, cálculo de gamificación (niveles e insignias) y evaluaciones recíprocas.
* **2. Strategic Classification:** *Supporting Domain*. Reconocimiento verificable del impacto social y trazabilidad académica.
* **3. Inbound Communication:**
  * *Commands:* `GenerateCertificateCommand`, `SubmitEvaluacionCommand`.
  * *Queries:* `VerifyCertificateByHashQuery`, `GetVolunteerCertificatesQuery`, `GetVolunteerAchievementsQuery`, `GetVolunteerHistoryQuery`, `GetEvaluacionesByTargetQuery`.
* **4. Outbound Communication:**
  * *Events:* `CertificadoGeneradoEvent`, `InsigniaDesbloqueadaEvent`, `EvaluacionRegistradaEvent`.
* **5. Dependencies & Relationships:** Downstream de `Participation Management` (exige asistencia efectiva `isPresent = true` y `certifiedHours > 0`), `Volunteering Management Core` y `Organization Management`.

<div align="center" style="break-inside: avoid;">
  <img src="assets/md-images-chapter2/canvas-recognition-evaluation.jpg" alt="Bounded Context Canvas: Recognition and Evaluation" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.5.3.4. Borrador inicial en Miro (TB1): Bounded Context Canvas - Recognition and Evaluation, posteriormente refinado en TB2 con firma <code>HMAC-SHA256</code> y reseñas bidireccionales.</em></p>
</div>

##### Canvases 5 al 8: Bounded Contexts Complementarios (Cierre TB2)
| Canvas | Bounded Context | Clasificación | Propósito y Contratos Clave (`Commands` / `Queries` / `ACL`) | Dependencias / Integración |
|:---:|---|---|---|---|
| **Canvas 5** | `Identity & Access Management (iam)` | Supporting Domain | Registro (`register/student`, `register/ong`), autenticación JWT (`login`), consulta de usuarios (`/me`, `/{id}`) e `IamContextFacade`. Roles vigentes: `ROLE_STUDENT`, `ROLE_ORGANIZATION`. | **OHS / Published Language (JWT)** hacia todo el sistema; invoca a `Organizations` y `Volunteers` al registrar cuentas. |
| **Canvas 6** | `Volunteer Management (volunteers)` | Supporting Domain | Gestión de `VolunteerProfile` (`dniDocument`, `universityName`, `studentCode`, `phoneNumber`, `accumulatedHours`, `causes`, `availability`, `preferredModality`) y `VolunteersContextFacade`. | Downstream de `IAM`; provee perfiles e intereses hacia `Application` y `Volunteering`. |
| **Canvas 7** | `Organization Management (organizations)` | Supporting Domain | Inicialización automática (`defaultForUser`) y actualización de `OrganizationProfile` (`organizationName`, `ruc`, `phoneNumber`, `district`, `address`, `description`, `website`) vía `/api/v1/organizations/me` y `OrganizationsContextFacade`. | Downstream de `IAM`; Upstream de `Volunteering Management Core` y `Recognition & Evaluation`. |
| **Canvas 8** | `Communication & Notifications (notifications)` | Generic Domain | Persistencia de `Notification` y `NotificationPreference`, marcado de lectura (`/leer`, `/leer-todas`), envío directo (`/enviar`) y `NotificationsContextFacade`. | **Event-Driven / ACL** invocado desde `Volunteering`, `Application`, `Participation` y `Recognition`; consultado vía polling de 20 s por las apps. |

<div style="page-break-before: always;"></div>

### 2.5.2. Context Mapping
El **Context Mapping** ([DDD Crew – Context Mapping](https://github.com/ddd-crew/context-mapping)) formaliza la topología de relaciones arquitectónicas y organizacionales entre los distintos Bounded Contexts, definiendo los patrones de integración y los acuerdos de gobernanza técnica.

<div align="center">
  <img src="assets/md-images-chapter2/context-mapping.png" alt="Context Map de BlockVoluntariado" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.5.4. Mapa de Contextos (Context Map) formal de los 8 Bounded Contexts de BlockVoluntariado con relaciones Upstream/Downstream renderizado desde PlantUML (código fuente en <code>assets/diagramas/plantuml/context-mapping.puml</code>).</em></p>
</div>

A continuación, se justifican técnicamente los patrones de integración empleados:

| Relación entre Contextos | Patrón DDD | Dirección | Justificación Técnica del Patrón |
|---|---|:---:|---|
| `Organization Management` $\rightarrow$ `Volunteering Management Core` | **Customer / Supplier (C/S)** | $U \rightarrow D$ | `Organization Management` provee vía `OrganizationsContextFacade` el nombre institucional (`organizationName`) y metadatos de la ONG al publicar o listar convocatorias en el núcleo. |
| `Volunteering Management Core` $\rightarrow$ `Application Management` | **Customer / Supplier (C/S)** | $U \rightarrow D$ | `Volunteering` actúa como proveedor (*Upstream*) exponiendo vigencia y cupos vía `VolunteeringContextFacade` (`reserveVacancy`/`releaseVacancy`); `Application` actúa como cliente (*Downstream*). |
| `Application Management` $\rightarrow$ `Participation Management` | **Customer / Supplier (C/S)** | $U \rightarrow D$ | La gestión de asistencia requiere la lista oficial de postulantes admitidos. `Application` expone los participantes `ACEPTADA` para sincronizar el pase de asistencia al iniciar una actividad. |
| `Participation Management` $\rightarrow$ `Recognition & Evaluation` | **Customer / Supplier (C/S)** | $U \rightarrow D$ | La emisión de certificados e insignias depende estrictamente de la confirmación auditable de asistencia efectiva (`isPresent = true` y `certifiedHours > 0`). |
| `Identity & Access Management` $\rightarrow$ Todos los Contextos | **Open Host Service / Published Language (OHS / PL)** | $U \rightarrow D$ | `IAM` publica un protocolo estándar basado en API REST y tokens **JSON Web Tokens (JWT)** (`Published Language`) junto a `IamContextFacade`; los contextos downstream validan identidad sin compartir lógica interna. |
| `Clientes Móviles / Negocio` $\rightarrow$ Servicios Externos (**OpenStreetMap & Nominatim**) | **Anticorruption Layer (ACL)** | $D \rightarrow U$ | Para evitar que los modelos de dominio se contaminen con respuestas externas de geocodificación y cartografía abierta, se implementan adaptadores específicos (`NominatimService.kt` y `OsmMapView`). |
| `Contextos de Negocio` $\rightarrow$ `Communication & Notifications` | **ACL / Desacoplamiento Reactivo (`NotificationsContextFacade`)** | $U \rightarrow D$ | Los contextos emisores invocan `NotificationsContextFacade` y persisten notificaciones in-app en MySQL (consultadas por las apps mediante polling cada 20 s) sin acoplar reglas de negocio ni depender de servidores push externos. |

<div style="page-break-before: always;"></div>

### 2.5.3. Software Architecture
#### 2.5.3.1. Software Architecture Context Level Diagrams

**Alcance Integral de la Solución:**  
El sistema de interés en el diagrama de **C4 Model Nivel 1 (Contexto de Sistema)** es la **Plataforma BlockVoluntariado** en su totalidad, entendida como una solución integrada compuesta por la aplicación móvil nativa (Android), la aplicación móvil multiplataforma (Flutter/iOS), la Landing Page web pública, la API de servicios backend (Spring Boot 4.0.6) y la base de datos relacional administrada (Aiven for MySQL).

El sistema permite la interacción coordinada entre los dos actores humanos finales definidos en el alcance (`1.3`, `2.3.6` y `2.4.1`) y los sistemas externos efectivamente integrados en producción:

1. **Actores Humanos:**
   * **Estudiante Universitario (`ROLE_STUDENT`):** Descubre voluntariados compatibles por causa, distrito y cercanía GPS, postula a convocatorias, registra participación y verifica certificados digitales con hash `SHA-256`, firma `HMAC-SHA256` y lectura QR.
   * **Coordinador de ONG (`ROLE_ORGANIZATION`):** Administra el perfil institucional de su organización, publica oportunidades sociales, evalúa postulantes, registra asistencia en campo (incluyendo lectura QR) y emite evaluaciones y constancias.
2. **Sistemas Externos Integrados:**
   * **OpenStreetMap & Nominatim:** Cartografía abierta (mosaicos de mapa `osmdroid` y mapas estáticos) junto con geocodificación y geocodificación inversa de direcciones sin llaves propietarias de pago.
   * **Firebase App Distribution:** Canal oficial de distribución de compilaciones de prueba para testers en Android y Flutter mediante workflows de GitHub Actions.

<div align="center">
  <img src="assets/diagramas/c4-contexto.png" alt="Diagrama de Contexto C4 - Plataforma BlockVoluntariado" width="800" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.5.5. Diagrama de Contexto de Arquitectura de Software C4 (Nivel 1) de la Plataforma BlockVoluntariado (código fuente PlantUML en <code>assets/diagramas/plantuml/c4-contexto.puml</code>). <strong>Nota de alcance:</strong> la imagen incluye un tercer nodo legado (<code>Administrador de Plataforma</code>) proveniente de versiones previas; conforme al cierre definitivo del alcance TB2, los únicos actores operativos del sistema son Estudiantes Universitarios (<code>ROLE_STUDENT</code>) y ONG/Fundaciones (<code>ROLE_ORGANIZATION</code>).</em></p>
</div>

<div style="page-break-before: always;"></div>

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

#### 2.5.3.2. Software Architecture Container Level Diagrams

En el nivel de contenedores (C4 Nivel 2), la solución integra cinco contenedores propios y dos sistemas externos:
1. **Landing Page Web (`BlockVoluntariado-website`):** Sitio estático HTML5/CSS3/ES6 alojado en **GitHub Pages**, con iconos SVG inline, traducción bilingüe EN/ES, enlaces a términos ACM/IEEE + CIP y sección de descarga del paquete Android (`Downloads/app-debug.apk`).
2. **Aplicación Móvil Nativa Android (`BlockVoluntariado-android`):** Desarrollada en **Kotlin 2.4.20** y **Jetpack Compose (Material 3)** con caché local **Room3 (`androidx.room3` `3.0.3` / KSP `2.3.6`)**, consumo REST vía **Retrofit 3.0.0 / OkHttp**, GPS (Haversine), **OpenStreetMap (`osmdroid`) + Nominatim** y escáner/generador QR (**CameraX + Google ML Kit + ZXing**).
3. **Aplicación Móvil Multiplataforma Flutter/iOS (`BlockVoluntariado-iOS`):** Desarrollada en **Flutter (Dart SDK `^3.13.5`)** con estética **Cupertino Flat UI**, inyección de dependencias **GetIt (`^8.0.2`)**, caché SQLite (**`sqflite ^2.4.1`**), **`geolocator`**, **`mobile_scanner`**, **`qr_flutter`** y alertas sonoras nativas `.caf`.
4. **Backend REST API (`Blockvoluntariado-platform`):** Servicio **Spring Boot 4.0.6 (Java 21)** estructurado bajo DDD con Spring Security JWT (`jjwt 0.12.6`), **49 rutas de API OpenAPI 3.1 (`57` operaciones HTTP REST + redirección `@Hidden GET /`)**, firma `HMAC-SHA256` e internacionalización (`en_US` / `es_419`).
5. **Base de Datos Relacional:** **Aiven for MySQL 8.4.11** (representada genéricamente como MySQL 8.0 en los diagramas C4 PlantUML) con conexión JDBC cifrada por SSL/TLS y pool **HikariCP**.

<div align="center">
  <img src="assets/md-images-chapter2/ContainerDiagram.png" alt="Diagrama de Contenedores C4 (Nivel 2) - Plataforma BlockVoluntariado" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.5.6. Diagrama de Contenedores C4 (Nivel 2) de la Plataforma BlockVoluntariado renderizado desde PlantUML (código fuente en <code>assets/diagramas/plantuml/c4-container.puml</code>).</em></p>
</div>

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

#### 2.5.3.3. Software Architecture Deployment Diagrams

La topología física de despliegue vigente para el **Trabajo Final (TB2)** distribuye cada componente sobre infraestructura administrada gratuita con cifrado TLS extremo a extremo:
* **Render Cloud (`blockvoluntariado-api.onrender.com`):** Ejecuta el contenedor Docker multi-etapa (`eclipse-temurin:21-jdk-noble` en build y `eclipse-temurin:21-jre-noble` en runtime — etiquetado genéricamente como `21-jre-alpine` en el borrador PlantUML — con `SPRING_PROFILES_ACTIVE=prod`, puerto `8080` y verificación de salud en `/v3/api-docs`).
* **Aiven Cloud (`Aiven for MySQL 8.4.11`):** Base de datos administrada (`defaultdb`) conectada obligatoriamente bajo SSL (`useSSL=true&requireSSL=true`).
* **GitHub Pages:** Sirve el sitio web estático y la sección de descarga del instalador APK.
* **GitHub Actions + Firebase App Distribution:** Compila y distribuye builds release de prueba al grupo `testers` mediante **Firebase App Distribution** en **Android** (`app-release.apk`) y **Flutter (`BlockVoluntariado-iOS`, artefacto Android `app-release.apk` compilandose en runner Ubuntu con JDK 17)**.
* **Dispositivos Físicos Móviles (Android e iOS/Flutter):** Consumen el API REST en Render y los servicios externos de **OpenStreetMap & Nominatim** por HTTPS.

<div align="center">
  <img src="assets/md-images-chapter2/DeploymentDiagram.png" alt="Diagrama de Despliegue C4 (Nivel 4) - Plataforma BlockVoluntariado" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.5.7. Diagrama de Despliegue C4 (Nivel 4) de la Plataforma BlockVoluntariado sobre Render, Aiven MySQL SSL, GitHub Pages y Firebase App Distribution renderizado desde PlantUML (código fuente en <code>assets/diagramas/plantuml/c4-deployment.puml</code>).</em></p>
</div>

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

## 2.6. Tactical-Level Domain-Driven Design

El diseño táctico de la plataforma materializa los **ocho Bounded Contexts** definidos en `2.5.1.1` dentro de `Blockvoluntariado-platform` (`com.bv.platform.*`: `iam`, `volunteers`, `organizations`, `volunteering`, `applications`, `participation`, `recognition` y `notifications`), estructurados en las capas `domain`, `application`, `infrastructure` e `interfaces`. A continuación se detalla en profundidad el núcleo principal (`Volunteering Management Core` junto con `Application Management`) en `2.6.1`, seguido de la especificación táctica de los seis Bounded Contexts complementarios (incluido `Organization Management`) en `2.6.2`.

### 2.6.1. Bounded Context: Volunteering Management Core
#### 2.6.1.1. Domain Layer

* **Aggregate Root 1: `Convocatoria`**
  * Atributos: `id` (`Long`), `organizationId` (`Long`), `title` (`String`), `description` (`String`), `causeType` (`String`), `totalVacancies` (`int`), `occupiedVacancies` (`int`), `horario` (`Horario` VO), `ubicacion` (`Ubicacion` VO), `status` (`EstadoConvocatoria`: `BORRADOR`, `PUBLICADA`, `CERRADA`).
  * Métodos de Dominio: `update(...)`, `publish()`, `close()`, `incrementOccupiedVacancies()`, `decrementOccupiedVacancies()`, `hasAvailableVacancies()`, `isOpen()`, `getRemainingVacancies()`.
* **Aggregate Root 2: `Postulacion`** (Bounded Context asociado *Application Management*)
  * Atributos: `id` (`Long`), `convocatoriaId` (`Long`), `volunteerId` (`Long`), `status` (`EstadoPostulacion`: `PENDIENTE`, `ACEPTADA`, `RECHAZADA`, `CANCELADA`), `motivationMessage` (`String`), `rejectionReason` (`String`), `appliedAt` (`LocalDateTime`).
  * Métodos de Dominio: `accept()`, `reject(reason)`, `cancel()`.
* **Value Objects (VOs):** `Horario` (`startDate`, `endDate`, `startTime`, `endTime`, `calculateDurationHours()`), `Ubicacion` (`district`, `addressLine`, `latitude`, `longitude`).
* **Domain Events & ACL Facades:** `VolunteeringContextFacade` (reserva/liberación de vacantes y cálculo de duración), `OrganizationsContextFacade` (resolución de nombre de ONG), `NotificationsContextFacade` (avisos al publicar o cambiar estado).
* **Repository Interfaces:** `ConvocatoriaRepository`, `PostulacionRepository`.

#### 2.6.1.2. Interface Layer

La capa de interfaces expone endpoints REST protegidos transversalmente mediante autenticación Bearer JWT sin estado (`WebSecurityConfiguration`, `.anyRequest().authenticated()` salvo rutas públicas `/api/v1/auth/**`, `/api/v1/authentication/**`, `/v3/api-docs/**` y `/swagger-ui/**`). En `OrganizationsController` se verifica adicionalmente la coincidencia del usuario autenticado (`authUserId.equals(userId)`) al actualizar el perfil de la organización; en el resto de los controladores de negocio las operaciones requieren sesión JWT autenticada sin anotaciones `@PreAuthorize` explícitas por método, gobernando la vista de cada rol desde las pantallas móviles y validaciones de aplicación.

* `ConvocatoriasController` (`/api/v1/convocatorias`):
  * `POST /api/v1/convocatorias`: Crear convocatoria (flujo `ROLE_ORGANIZATION`).
  * `GET /api/v1/convocatorias`: Catálogo de convocatorias con filtros (`causa`, `distrito`, `estado`; acepta además el parámetro opcional `duracion`, mientras el cálculo y ordenamiento horario efectivo se resuelve con `ScheduleDurationUtils` en cliente y dominio).
  * `GET /api/v1/convocatorias/{convocatoriaId}`: Detalle de la oportunidad.
  * `PUT /api/v1/convocatorias/{convocatoriaId}`: Actualizar convocatoria abierta.
  * `PATCH /api/v1/convocatorias/{convocatoriaId}/publicar`: Publicar convocatoria (`BORRADOR` $\rightarrow$ `PUBLICADA`).
  * `PATCH /api/v1/convocatorias/{convocatoriaId}/cerrar`: Cerrar convocatoria (`CERRADA`).
  * `GET /api/v1/convocatorias/organization/{organizationId}`: Listar convocatorias propias de la ONG.
* `PostulacionesController`:
  * `POST /api/v1/convocatorias/{convocatoriaId}/postulaciones`: Registrar postulación con mensaje de motivación y reserva automática de vacante (flujo `ROLE_STUDENT`).
  * `GET /api/v1/convocatorias/{convocatoriaId}/postulantes`: Listar postulantes de una convocatoria (flujo `ROLE_ORGANIZATION`).
  * `GET /api/v1/volunteers/{volunteerId}/postulaciones`: Listar postulaciones de un voluntario.
  * `GET /api/v1/postulaciones/{postulacionId}`: Consultar el detalle de una postulación específica.
  * `PATCH /api/v1/postulaciones/{postulacionId}/aceptar`: Aceptar voluntario.
  * `PATCH /api/v1/postulaciones/{postulacionId}/rechazar`: Rechazar postulación y liberar vacante.
  * `PATCH /api/v1/postulaciones/{postulacionId}/cancelar`: Cancelar postulación y liberar vacante.

#### 2.6.1.3. Application Layer

* **Commands:** `CreateConvocatoriaCommand`, `UpdateConvocatoriaCommand`, `PublishConvocatoriaCommand`, `CloseConvocatoriaCommand`, `CreatePostulacionCommand`, `AcceptPostulacionCommand`, `RejectPostulacionCommand`, `CancelPostulacionCommand`.
* **Services:** `ConvocatoriaCommandServiceImpl`, `ConvocatoriaQueryServiceImpl`, `PostulacionCommandServiceImpl`, `PostulacionQueryServiceImpl`.
* **Queries:** `GetFilteredConvocatoriasQuery`, `GetConvocatoriaByIdQuery`, `GetConvocatoriasByOrganizationIdQuery`, `GetPostulacionesByConvocatoriaIdQuery`, `GetPostulacionesByVolunteerIdQuery`.

#### 2.6.1.4. Infrastructure Layer

* **Entidades JPA:** `ConvocatoriaPersistenceEntity`, `PostulacionPersistenceEntity`.
* **Repositorios Spring Data:** `ConvocatoriaPersistenceRepository`, `PostulacionPersistenceRepository`.
* **Adaptadores y Assemblers:** `ConvocatoriaRepositoryImpl`, `ConvocatoriaPersistenceAssembler`, `PostulacionRepositoryImpl`, `PostulacionPersistenceAssembler`.

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

#### 2.6.1.5. Bounded Context Software Architecture Component Level Diagrams
<div align="center">
  <img src="assets/md-images-chapter2/BC1-ComponentDiagram.png" alt="Diagrama de Componentes C4 (Nivel 3) - Volunteering Management Core" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.6.1. Diagrama de Componentes C4 (Nivel 3) del Bounded Context Volunteering Management Core renderizado desde PlantUML (código fuente en <code>assets/diagramas/plantuml/bc-volunteering-component.puml</code>).</em></p>
</div>

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

#### 2.6.1.6. Bounded Context Software Architecture Code Level Diagrams

En esta sección se detallan los diagramas de nivel de código correspondientes al núcleo *Volunteering Management Core*, desagregados en el modelo de clases de la capa de dominio (`2.6.1.6.1`) y el diseño físico de tablas relacionales (`2.6.1.6.2`).
<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

##### 2.6.1.6.1. Bounded Context Domain Layer Class Diagrams
<div align="center">
  <img src="assets/md-images-chapter2/BC1DomainLayerClassDiagram.png" alt="Diagrama de Clases de Capa de Dominio - Volunteering y Applications Core" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.6.2. Diagrama de clases de la capa de dominio en UML (Volunteering y Applications Core) renderizado desde PlantUML (código fuente en <code>assets/diagramas/plantuml/bc-volunteering-domain-class.puml</code>).</em></p>
</div>

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

##### 2.6.1.6.2. Bounded Context Database Design Diagram
<div align="center">
  <img src="assets/md-images-chapter2/BC1DatabaseDesignDiagram.png" alt="Diagrama Entidad-Relación de Base de Datos MySQL 8.4.11 / Aiven SSL" width="850" style="max-width:100%; height:auto;" />
  <p><em>Figura 2.6.3. Diagrama entidad-relación de las <strong>13 tablas</strong> relacionales en Aiven for MySQL 8.4.11 SSL renderizado desde PlantUML (código fuente en <code>assets/diagramas/plantuml/database-schema-er.puml</code>): <code>users</code>, <code>roles</code>, <code>user_roles</code>, <code>volunteer_profiles</code>, <code>organization_profiles</code>, <code>convocatorias</code>, <code>postulaciones</code>, <code>actividades</code>, <code>asistencias</code>, <code>certificados_digitales</code>, <code>evaluaciones</code>, <code>notificaciones</code> y <code>notification_preferences</code>.</em></p>
</div>

> **Conciliación exacta con las entidades JPA reales y almacenamiento local móvil (TB2):**
> * **Backend MySQL / Hibernate (`*PersistenceEntity.java`):** El diagrama ER sintetiza las columnas de negocio de las 13 tablas, mientras que en el código Java real **12 de las 13 tablas** (todas excepto `roles`) heredan de `AuditableAbstractPersistenceEntity`, añadiendo columnas automáticas de auditoría (`created_at`, `updated_at`); asimismo, las longitudes exactas declaradas en `@Column(length = ...)` incluyen `users.username (150)`, `users.password (120)`, `volunteer_profiles.dni_document (15)`, `student_code (20)`, `phone_number (20)`, `organization_profiles.description (1000)` y `convocatorias.cause_type (80)`.
> * **Caché Offline Android (`Room3` `androidx.room3` `3.0.3` / `AppDatabase.kt`):** Persiste **3 tablas locales** SQLite (`convocatorias`, `favorite_convocatorias`, `volunteer_profiles`).
> * **Caché Offline Flutter/iOS (`sqflite ^2.4.1` / `app_database.dart`):** Persiste **5 tablas locales** SQLite (`convocatorias`, `favorites`, `user_favorites`, `volunteer_profile`, `applications`).

### 2.6.2. Bounded Contexts Complementarios Implementados en el Ecosistema

Para cubrir los **ocho Bounded Contexts** implementados en el código Java del backend (`com.bv.platform.*`), el diseño táctico de `2.6.1` (*Volunteering Management Core* junto con *Application Management*) se complementa con los seis Bounded Contexts siguientes:
* **Identity & Access Management (`iam`):** Agregado `User`, entidad `Role` (operando en alcance con `ROLE_STUDENT` y `ROLE_ORGANIZATION`), hashing BCrypt, tokens Bearer JWT (`jjwt 0.12.6`), `IamContextFacade` y controladores `AuthController` (`/register/student`, `/register/ong`, `/login`, `/password-recovery` que verifica existencia de cuenta sin despacho SMTP externo), `AuthenticationController` (`/sign-in`, `/sign-up`), `RolesController` y `UsersController` (`/`, `/{id}`, `/me`).
* **Volunteer Management (`volunteers`):** Agregado `VolunteerProfile` (incluyendo `firstName`, `lastName`, `dniDocument`, `universityName`, `studentCode`, `phoneNumber`, `accumulatedHours`, `causes`, `availability` y `preferredModality`), `VolunteersContextFacade` y `VolunteersController` (`/profile`, `/{volunteerId}/profile`, `/{volunteerId}/preferences`, `/by-user/{userId}`, `/me`).
* **Organization Management (`organizations`):**
  * **Domain Layer:** Agregado `OrganizationProfile` (`id`, `userId`, `organizationName`, `ruc`, `phoneNumber`, `district`, `address`, `description`, `website`) y puerto `OrganizationProfileRepository`.
  * **Application Layer:** `OrganizationProfileService` y `OrganizationProfileServiceImpl` (inicialización automática `defaultForUser` y actualización validada).
  * **Infrastructure Layer:** `OrganizationProfilePersistenceEntity`, `OrganizationProfilePersistenceRepository`, `OrganizationProfilePersistenceAssembler` y `OrganizationProfileRepositoryImpl`.
  * **Interfaces & ACL:** `OrganizationsController` (`/api/v1/organizations/me`, `/api/v1/organizations/{userId}/profile` con validación de propiedad `authUserId.equals(userId)`) y `OrganizationsContextFacade`.
* **Participation Management (`participation`):** Agregado `ActividadVoluntariado`, entidad `AttendanceRecord` (`isPresent`, `certifiedHours`, `checkInTime`, `supervisorNotes`), sincronización automática de postulantes aceptados al iniciar actividad (`PATCH /iniciar`), registro individual o masivo de asistencia y finalización (`PATCH /finalizar`) mediante `ActividadesController`.
* **Recognition & Evaluation (`recognition`):** Agregados `DigitalCertificate` (`verificationHash` SHA-256 + `issuerSignature` HMAC-SHA256, `accreditedHours`, ruta lógica de metadato `pdfDownloadUrl` y verificación obligatoria de asistencia completada, sin endpoint de descarga binaria PDF en servidor), `Evaluacion` (reseñas bidireccionales ONG $\leftrightarrow$ Voluntario con `tipoEvaluador`) y gamificación (`GamificationQueryServiceImpl`: niveles `Iniciado`, `Activo`, `Comprometido`, `Líder Social`; insignias `bronze`, `silver`, `gold`, `platinum`), expuestos en `CertificadosController` y `EvaluacionesController`.
* **Communication & Notifications (`notifications`):** Agregados `Notification` y `NotificationPreference`, despachados reactivamente vía `NotificationsContextFacade` en eventos de publicación, postulación, actividad, certificación y evaluación, expuestos en `NotificationsController`: `GET /api/v1/usuarios/{userId}/notificaciones`, `PATCH /api/v1/notificaciones/{notificacionId}/leer`, `PATCH /api/v1/usuarios/{userId}/notificaciones/leer-todas`, `GET/PUT /api/v1/usuarios/{userId}/preferencias-notificaciones` y `POST /api/v1/notificaciones/enviar`.

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

# Capítulo III: Solution UI/UX Design

## 3.1. Product design

### 3.1.1. Style Guidelines

#### 3.1.1.1. General Style Guidelines

El diseño visual de BlockVoluntariado busca facilitar la interacción de estudiantes universitarios y organizaciones sociales. Como punto de partida en TB1 se elaboraron 27 pantallas exploratorias en Figma que ilustraron los flujos iniciales de autenticación, perfil, descubrimiento, postulaciones, asistencia y reconocimiento; dichas pantallas constituyeron **borradores visuales iniciales** posteriormente refinados hacia la implementación final **Flat UI (TB2)**.

**Identidad y comunicación.** El onboarding utiliza una ilustración de colaboración y el mensaje «Conecta tu talento con causas que importan», asociando el producto con participación social. Los textos de las interfaces son breves y orientados a acciones concretas como «Empezar», «Entrar», «Crear nueva convocatoria», «Postularme ahora» y «Guardar asistencia». Se busca un tono cercano para el voluntario y claro para las tareas administrativas de las ONG.

<div align="center">
    <img
        src="assets/figma-tb1/01_onboarding.png"
        width="240"
    />
</div>

*Figura 3.1. Borrador inicial en Figma (TB1): propuesta preliminar de onboarding de BlockVoluntariado. Fuente: diseño exploratorio del equipo en Figma.*

**Colores.** Partiendo de los bocetos en Figma, el sistema visual definitivo TB2 consolidó una paleta institucional de alto contraste especificada en el **Anexo A**: azul institucional (`#014F92`), naranja de acción (`#FE6802`), acento informativo (`#0866C6`), fondo neutro claro (`#F5F7FA`), superficies en tarjetas blancas (`#FFFFFF`) y texto principal oscuro (`#111827`) con soporte de modo oscuro (`#0F172A` / `#1E293B`), además de verde (`#16A34A`) y rojo (`#DC2626`) para estados de aceptación, asistencia y cancelación/rechazo.

**Tipografía.** El diseño final unifica la jerarquía tipográfica mediante familias nativas sans-serif optimizadas para legibilidad móvil (`Roboto / Sans` en Android Jetpack Compose y `SF Pro / Cupertino` en Flutter/iOS; `Plus Jakarta Sans / system-ui` en Web), diferenciando encabezados en seminegrita (`18–22 sp`), etiquetas de formulario (`13–14 sp`) y cuerpo legible (`14–16 sp`).

**Componentes y espaciado.** Se emplean tarjetas planas sin elevación excesiva con esquinas redondeadas (`12 dp`), retícula base de `8 dp`, campos de formulario con etiqueta visible, chips filtrables, listas agrupadas y barra inferior de navegación. Esta estandarización reemplazó el prototipo preliminar por componentes reutilizables verificables en `BvUi.kt` (Android), `ui_components.dart` / `theme.dart` (Flutter/iOS) y `css/` (Landing Page).

<div align="center">
    <img
        src="assets/figma-tb1/05_perfil_editar_datos.png"
        width="240"
    />
</div>

*Figura 3.2. Borrador inicial en Figma (TB1): uso preliminar de campos, etiquetas y botón de acción en el perfil. Fuente: diseño exploratorio del equipo en Figma.*

**Accesibilidad y coherencia.** En la versión final se estandarizaron los estilos hacia una línea **Flat UI sin emojis**, unificando la paleta institucional (`#014F92`, `#FE6802`, `#F5F7FA`), la iconografía vectorial monocromática (`Material Icons` en Android, `CupertinoIcons` en Flutter iOS y SVG inline en Web), contraste accesible y etiquetas semánticas (`contentDescription` / `Semantics` / `aria-label`).

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

### 3.1.2. Information Architecture

La arquitectura de información de **BlockVoluntariado** organiza de forma coherente el contenido de la **Landing Page** (`BlockVoluntariado-website`), la aplicación nativa **Android** (`BlockVoluntariado-android`) y el cliente multiplataforma **Flutter/iOS** (`BlockVoluntariado-iOS`), siguiendo lineamientos de diseño centrado en sostenibilidad y usabilidad móvil (Tancredi et al., 2025).

#### 3.1.2.1. Organization Systems

El contenido se estructura combinando esquemas organizacionales y visuales adaptados al flujo de cada usuario:
* **Organización visual jerárquica:** Presente en el perfil de usuario y organización (`ProfileHomeScreen` / `ProfilePage`), centro de notificaciones y detalle de certificados digitales, priorizando identidad, horas acumuladas y acciones clave.
* **Organización visual secuencial (*step-by-step*):** Aplicada en el registro con validación obligatoria de Términos Éticos (ACM/IEEE y CIP), en el formulario de creación de convocatorias (título, causa, fechas y horarios, ubicación y vacantes) y en el flujo de asistencia en campo hacia la emisión de certificado.
* **Organización de catálogo / matricial:** Aplicada en la exploración de oportunidades (`HomeScreen` / `DiscoveryPage`) y en la sección `#oportunidades` de la Landing Page mediante tarjetas planas con causa, distrito, fecha, vacantes disponibles y distancia GPS.
* **Esquemas de categorización de contenido:**
  * *Por audiencia (roles):* Menús diferenciados entre **Estudiante (`ROLE_STUDENT`)** y **Organización / ONG (`ROLE_ORGANIZATION`)**.
  * *Por tópicos (causas sociales):* *Environment*, *Education*, *Social Inclusion*, *Health*, *Technology* y *Community*.
  * *Por orden cronológico y geográfico:* Notificaciones y postulaciones ordenadas por fecha reciente, y oportunidades ordenadas por proximidad Haversine o filtradas por los distritos oficiales del Perú (`PeruDistricts`).

#### 3.1.2.2. Labelling Systems

Las etiquetas fueron estandarizadas en **inglés (`en_US`) como idioma predeterminado** y **español latinoamericano (`es_419`)** como idioma alternable (con algunas etiquetas secundarias de registro/actividades en español integradas progresivamente al conmutador global), eliminando emojis informales y empleando iconografía vectorial monocromática (`Material Icons`, `CupertinoIcons` y SVG inline):

| Producto | Módulos / Destinos de Navegación | Etiquetas Principales (EN / ES) |
|---|---|---|
| **Landing Page** | Encabezado y secciones `#inicio`, `#oportunidades`, `#como-funciona`, `#impacto`, `#ongs`, `#nosotros`, `#faq`, `#contacto`, `#about-the-product`, `#about-the-team` | *Home / Inicio*, *Opportunities / Oportunidades*, *How it works / Cómo funciona*, *Impact / Impacto*, *NGOs / ONGs*, *About us / Nosotros*, *Download App / Descargar App*, *Terms & Conditions*, *Privacy Policy* |
| **App Android (`NavigationItem.kt`)** | Barra inferior de 4 destinos por rol (certificados e insignias integrados dentro de *Perfil*) y top bar con campana de notificaciones | Estudiante: *Explore / Explorar*, *Applications / Postulaciones*, *Activities / Actividades*, *Profile / Perfil*.<br>ONG: *Explore / Explorar*, *My Projects / Mis Proyectos*, *Activities / Actividades*, *Profile / Perfil*. |
| **App Flutter/iOS (`main_page.dart`)** | Barra inferior Cupertino (4 destinos para Estudiante, 5 para ONG con pestaña directa *Verify*) y cabecera `BvIosHeader` | Estudiante: *Explore / Explorar*, *Applied / Postulaciones*, *Verify / Certificados*, *Profile / Perfil*.<br>ONG: *Explore / Explorar*, *My Projects / Mis Proyectos*, *Activities / Actividades*, *Verify / Verificar*, *Profile / Perfil*. |

#### 3.1.2.3. SEO Tags and Meta Tags

En la experiencia web (`BlockVoluntariado-website/index.html`) y en los metadatos de empaquetado móvil (ASO — *App Store Optimization*), se encuentran implementados y configurados en producción los siguientes elementos:

* **SEO Tags y Meta Tags implementados en la Landing Page (`index.html`):**
  * `<title>`: `BlockVoluntariado | Your time can change a story`
  * `<meta name="description">`: `"BlockVoluntariado connects students, volunteers and organizations with flexible, verified opportunities that create real impact."`
  * `<meta name="viewport">`: `"width=device-width, initial-scale=1.0"`
  * `<meta name="keywords">`: `"university volunteering, NGO Peru, digital certificates, HMAC-SHA256 verification, student impact"`
  * `<meta name="author">`: `"BlockVoluntariado Team (AlmasEnAccion - UPC)"`
  * *Atributos de accesibilidad web:* `lang="en"` dinámico con `js/i18n.js`, `aria-label` en navegación y selector de tema, y etiquetas semánticas `<header>`, `<section>`, `<article>` y `<footer>`.
* **Elementos ASO de Aplicaciones Móviles (`AndroidManifest.xml`, `strings.xml`, `pubspec.yaml`, `Info.plist`):**
  * **App Title (`app_name` / `CFBundleDisplayName`):** `BlockVoluntariado`
  * **App Subtitle (ASO):** *University Volunteering & Verified Digital Certificates*
  * **App Description (`pubspec.yaml`):** `"BlockVoluntariado - University Volunteering & Verified Digital Certificates."`
  * **App Keywords (ASO):** `volunteering, university, ngo, social impact, qr attendance, verified certificates, openstreetmap`
  * **Declaración ética de permisos en iOS (`Info.plist`) y Android (`AndroidManifest.xml`):** Descripciones explícitas de propósito para `NSCameraUsageDescription` / `CAMERA` (escaneo QR de certificados y asistencia) y `NSLocationWhenInUseUsageDescription` / `ACCESS_FINE_LOCATION` (descubrimiento de convocatorias cercanas).

#### 3.1.2.4. Searching Systems

Cada interfaz provee mecanismos concretos de búsqueda y filtrado adaptados al contexto de uso:
* **Landing Page (`js/search.js`):** Barra de búsqueda interactiva (`#searchInput`) con filtrado en tiempo real por título, causa o distrito y chips rápidos (`All / Todo`, `Near me / Cerca de mí`, `Under 2 h / Menos de 2 h`, `My degree / Mi carrera`, `Environment / Ambiente`, `In person / Presencial`).
* **Apps Móviles (Android e iOS/Flutter):**
  * Búsqueda reactiva por texto libre sobre título, descripción, causa social y distrito.
  * Filtros por **tipo de causa social** y oportunidades guardadas como **favoritas (`Saved`)**.
  * Filtro geográfico **cercano por GPS (`Near me`)** mediante distancia euclidiana esférica **Haversine** (`DistanceCalculator` / `LocationService`), apoyado por visualización de ubicación en **OpenStreetMap** (`osmdroid` en Android y mapa estático OSM en Flutter/iOS), geocodificación con **Nominatim** y selector normalizado de distritos del Perú (`PeruDistricts`) en perfiles y creación/edición de proyectos.
  * **Verificación de certificados:** Búsqueda directa por hash `SHA-256` o escaneo instantáneo de código **QR** con **CameraX + ML Kit / ZXing** (Android) y **`mobile_scanner`** (Flutter/iOS).

#### 3.1.2.5. Navigation Systems

La navegación se ha estructurado en los tres productos para garantizar transiciones predecibles y accesibles:
* **Landing Page:** Barra superior fija (`#header`) con anclas suaves a cada sección, menú colapsable móvil (`#menuBtn`), selector de tema claro/oscuro (`#themeBtn`), selector de idioma EN/ES (`#langBtn`), botones de descarga directa de `Downloads/app-debug.apk` y enlaces legales en pie de página hacia `html/terms.html` y `html/privacy.html`.
* **Aplicación Android (`DiscoveryNavGraph` + `MainNavigationBar`):** Barra inferior de 4 destinos por rol (`Explore`, `Applications`/`My Projects`, `Activities`, `Profile`), botón de campana superior para abrir `NotificationsInboxScreen`, selector `AppearanceControls` (`EN`/`ES` y tema Claro/Oscuro), flecha de retorno estándar y acceso a certificados/logros e historial desde Perfil.
* **Aplicación Flutter/iOS (`Mainpage` + `BvIosHeader`):** Barra inferior Cupertino (`CupertinoTabBar` / navegación adaptada por rol: 4 pestañas para Estudiante y 5 para ONG con pestaña directa *Verify*), encabezados estilo Cupertino con botón de retorno inline (`<` chevron) y selector EN/ES/tema, listas `InsetGrouped` y navegación sin emojis respetando `SafeArea`.

<div align="center">
    <img
        src="assets/figma-tb1/08_discovery_lista.png"
        width="240"
    />
</div>

*Figura 3.3. Borrador inicial en Figma (TB1): pantalla preliminar de descubrimiento de voluntariados. Fuente: diseño exploratorio del equipo en Figma.*

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>
<div align="center">
    <img
        src="assets/figma-tb1/11_nueva_convocatoria_paso_1.png"
        width="240"
    />
</div>

*Figura 3.4. Borrador inicial en Figma (TB1): formulario secuencial preliminar para crear una convocatoria. Fuente: diseño exploratorio del equipo en Figma.*

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

### 3.1.3. Landing Page UI Design
#### 3.1.3.1. Landing Page Wireframe
Los wireframes de la Landing Page de BlockVoluntariado representan la estructura preliminar de la interfaz web, definiendo la distribución de los contenidos, la jerarquía visual y los mecanismos de navegación que orientan a los visitantes hacia las principales funcionalidades de la plataforma.
La propuesta se organiza en frames que, en conjunto, representan el recorrido de la Landing Page para navegadores de escritorio.

##### 3.1.3.1.1. Landing Page Desktop Wireframe

La versión de escritorio organiza los contenidos en una grilla estructurada de doce columnas, facilitando la visualización simultánea de convocatorias destacadas, métricas de impacto y accesos directos de registro.

<div align="center" style="break-inside: avoid;">
    <img src="assets/landing-tb1/LandingBoceto.png" alt="Wireframe de escritorio de la Landing Page" width="600" />
    <p><em>Figura 3.5. Wireframe de escritorio de la Landing Page de BlockVoluntariado.</em></p>
    <p><small><em>Nota.</em> Elaboración propia (2026). Estructura modular de la versión web de escritorio.</small></p>
</div>

##### 3.1.3.1.2. Landing Page Mobile Wireframe

La versión móvil prioriza la jerarquía vertical y controles accesibles para interacción táctil, adaptando los bloques de búsqueda y presentación de beneficios a viewport de dispositivos móviles.

<div align="center" style="break-inside: avoid;">
    <img src="assets/landing-tb1/LandingBocetoPhone.png" alt="Wireframe móvil de la Landing Page" width="300" />
    <p><em>Figura 3.6. Wireframe móvil de la Landing Page de BlockVoluntariado.</em></p>
    <p><small><em>Nota.</em> Elaboración propia (2026). Estructura adaptativa para pantallas táctiles de smartphone.</small></p>
</div>

Los wireframes de la Landing Page de BlockVoluntariado presentan la distribución estructural de sus versiones para escritorio y dispositivos móviles, priorizando una navegación intuitiva, organizada y adaptable. Ambos diseños incluyen secciones de presentación, búsqueda de oportunidades, beneficios del voluntariado, seguimiento del impacto, certificados, herramientas para ONG, testimonios y preguntas frecuentes. Mientras que la versión de escritorio utiliza una distribución horizontal con múltiples columnas, la versión móvil reorganiza los contenidos verticalmente y simplifica la navegación mediante controles adaptados a pantallas pequeñas. Esta propuesta aplica principios de jerarquía visual, consistencia, diseño inclusivo y arquitectura de información, facilitando el acceso a las funcionalidades según el dispositivo utilizado.

#### 3.1.3.2. Landing Page Mock-up

Los mock-ups iniciales elaborados durante TB1 (`Figura 3.7.01` a `Figura 3.7.19`) sirvieron como borrador visual preliminar de la Landing Page antes del cierre definitivo TB2; en la versión final publicada (`BlockVoluntariado-website/index.html`) se refinaron los iconos hacia SVG Flat UI, se unificaron las metas del informe y se retiró la sección preliminar de bienestar/psicología.

##### 3.1.3.2.1. Landing Page Desktop Mock-up

<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing01.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.01 Diseño visual de escritorio de la Landing Page.</em></p>
</div>
<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing02.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.02 Diseño visual de escritorio de la Landing Page.</em></p>
</div>
<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing03.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.03 Diseño visual de escritorio de la Landing Page.</em></p>
</div>
<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing04.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.04 Diseño visual de escritorio de la Landing Page.</em></p>
</div>
<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing05.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.05 Diseño visual de escritorio de la Landing Page.</em></p>
</div>
<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing06.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.06 Diseño visual de escritorio de la Landing Page.</em></p>
</div>
<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing07.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.07 Diseño visual de escritorio de la Landing Page.</em></p>
</div>
<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing08.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.08 Diseño visual de escritorio de la Landing Page.</em></p>
</div>
<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing09.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.09 Diseño visual de escritorio de la Landing Page.</em></p>
</div>
<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing10.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.10 Diseño visual de escritorio de la Landing Page.</em></p>
</div>
<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing11.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.11 Diseño visual de escritorio de la Landing Page.</em></p>
</div>
<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing12.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.12 Diseño visual de escritorio de la Landing Page.</em></p>
</div>
<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing13.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.13 Diseño visual de escritorio de la Landing Page.</em></p>
</div>
<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/Landing14.png"
        alt="Mock-up de escritorio de BlockVoluntariado"
        width="450"
    />
    <p><em>Figura 3.7.14 Diseño visual de escritorio de la Landing Page.</em></p>
</div>

##### 3.1.3.2.2. Landing Page Mobile Mock-up

<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/LandingPhoneIMG1.png"
        alt="Mock-up móvil de BlockVoluntariado"
        width="550"
    />
    <p><em>Figura 3.7.15 Diseño visual móvil de la Landing Page.</em></p>
</div>

<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/LandingPhoneIMG2.png"
        alt="Mock-up móvil de BlockVoluntariado"
        width="550"
    />
    <p><em>Figura 3.7.16 Diseño visual móvil de la Landing Page.</em></p>
</div>

<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/LandingPhoneIMG3.png"
        alt="Mock-up móvil de BlockVoluntariado"
        width="550"
    />
    <p><em>Figura 3.7.17 Diseño visual móvil de la Landing Page.</em></p>
</div>

<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/LandingPhoneIMG4.png"
        alt="Mock-up móvil de BlockVoluntariado"
        width="550"
    />
    <p><em>Figura 3.7.18. Borrador Figma (TB1): diseño visual móvil de la Landing Page.</em></p>
</div>

<div align="center" style="break-inside: avoid;">
    <img
        src="assets/landing-tb1/LandingPhoneIMG5.png"
        alt="Mock-up móvil de BlockVoluntariado"
        width="550"
    />
    <p><em>Figura 3.7.19. Borrador Figma (TB1): diseño visual móvil de la Landing Page.</em></p>
</div>

Los mock-ups de la Landing Page de BlockVoluntariado representan la propuesta visual para navegadores de escritorio y dispositivos móviles, aplicando una identidad gráfica basada en tonos azul oscuro, naranja y blanco. Ambos diseños presentan las principales secciones de la plataforma mediante una jerarquía tipográfica clara, tarjetas informativas, iconografía y botones de llamada a la acción. La versión de escritorio distribuye los contenidos en múltiples columnas, mientras que la versión móvil adapta los componentes a una disposición vertical para favorecer la lectura y navegación. Estas decisiones buscan mantener la consistencia del sistema visual, facilitar la identificación de funcionalidades y considerar principios de diseño inclusivo y arquitectura de información.

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

### 3.1.4. Mobile Applications UX/UI Design
El equipo dispone de un conjunto preliminar de 27 mock-ups de la experiencia móvil de BlockVoluntariado. Las pantallas cubren los recorridos de voluntarios y representantes de ONG, estructurados en wireframes, wireflows, user flows y prototipado interactivo en Figma.

#### 3.1.4.1. Mobile Applications Wireframes

Los wireframes de la Mobile Application de BlockVoluntariado representan la estructura preliminar de la interfaz de usuario, definiendo la distribución de los contenidos y la jerarquía visual de la plataforma en baja fidelidad.

<div align="center" style="break-inside: avoid;">
    <img src="assets/figma-tb1/AppPhoneBoceto.png" alt="Wireframe de la aplicación móvil" width="600" />
    <p><em>Figura 3.8. Wireframe panorámico de la aplicación móvil BlockVoluntariado.</em></p>
    <p><small><em>Nota.</em> Elaboración propia (2026). Arquitectura visual y esquematización de pantallas mobile.</small></p>
</div>

#### 3.1.4.2. Mobile Applications Wireflow Diagrams

Los wireflows diagrams de la Mobile Application de BlockVoluntariado muestran la relación entre las principales interfaces y las decisiones que puede realizar el usuario durante su interacción con la aplicación, conectando el registro, búsqueda de voluntariados, postulación, seguimiento y control de asistencia.

<div align="center" style="break-inside: avoid;">
    <img src="assets/figma-tb1/AppPhoneWireflow.png" alt="Wireflow de la aplicación móvil" width="600" />
    <p><em>Figura 3.9. Wireflow diagram de la aplicación móvil BlockVoluntariado.</em></p>
    <p><small><em>Nota.</em> Elaboración propia (2026). Rutas de navegación y árbol de decisiones entre interfaces.</small></p>
</div>


#### 3.1.4.3. Mobile Applications Mock-ups

Los mock-ups de BlockVoluntariado (`Figura 3.10` a `Figura 3.17`) corresponden al conjunto exploratorio inicial elaborado en Figma durante TB1 para estudiantes universitarios y representantes de ONG. Su diseño sirvió de base para las aplicaciones implementadas en **TB2**, en las cuales se consolidó la estética **Flat UI sin emojis**, el inicio de sesión por credenciales JWT (retirando el botón externo de Google), la verificación criptográfica QR y las vistas de actividades en tarjetas de estado (en lugar de una vista de calendario en grilla).

**Registro e inicio de sesión**

Se presentan las pantallas preliminares de bienvenida, selección del tipo de usuario e inicio de sesión (`Figura 3.10`). Estas vistas ilustran la diferenciación inicial entre estudiante voluntario y representante de ONG antes del flujo JWT definitivo (`AuthController`).

<div align="center">
    <img
        src="assets/figma-tb1/AppPhoneIMG1.png"
        width="440"
    />
</div>

*Figura 3.10. Borrador Figma (TB1): Mock-ups de bienvenida, registro e inicio de sesión.*

**Gestión del perfil y disponibilidad**

Los diseños muestran la propuesta inicial de perfil académico, habilidades, intereses y disponibilidad horaria (`Figura 3.11`), refinada luego hacia `VolunteerProfile` y `OrganizationProfile` en TB2.

<div align="center">
    <img
        src="assets/figma-tb1/AppPhoneIMG2.png"
        width="440"
    />
</div>

*Figura 3.11. Borrador Figma (TB1): Mock-ups de gestión del perfil, intereses y disponibilidad.*

**Exploración y gestión de convocatorias**

Estas pantallas muestran el borrador inicial de búsqueda de oportunidades, consulta de detalles y creación de convocatorias por parte de las organizaciones (`Figura 3.12`), posteriormente complementado con cálculo de distancia GPS Haversine, OpenStreetMap y Nominatim en TB2.

<div align="center">
    <img
        src="assets/figma-tb1/AppPhoneIMG3.png"
        width="440"
    />
</div>

*Figura 3.12. Borrador Figma (TB1): Mock-ups de exploración de voluntariados y gestión de convocatorias.*

**Postulaciones y evaluación de candidatos**

Se presentan las interfaces preliminares de envío de solicitudes, seguimiento de postulaciones y revisión de candidatos (`Figura 3.13`), adaptadas luego al flujo real `PENDIENTE` / `ACEPTADA` / `RECHAZADA` / `CANCELADA` con reserva y liberación automática de vacantes.

<div align="center">
    <img
        src="assets/figma-tb1/AppPhoneIMG4.png"
        width="440"
    />
</div>

*Figura 3.13. Borrador Figma (TB1): Mock-ups de postulaciones y gestión de candidatos.*

**Agenda y actividades**

En este borrador inicial en Figma (`Figura 3.14`) se concibió una vista exploratoria tipo agenda/calendario; en la implementación móvil final TB2 (`MisActividadesScreen` y `OrganizationActivitiesPage`) se optó por listas de actividades operativas con estados (`CREADA` / `EN_CURSO` / `FINALIZADA`) y control de horario.

<div align="center">
    <img
        src="assets/figma-tb1/AppPhoneIMG5.png"
        width="440"
    />
</div>

*Figura 3.14. Borrador Figma (TB1): Mock-ups preliminares de agenda y actividades.*

**Registro y control de asistencia**

Los diseños incluyen la lista de participantes, el escaneo de códigos QR y la confirmación de asistencia (`Figura 3.15`). Se utilizan indicadores de estado y mensajes de retroalimentación implementados posteriormente en `AsistenciaScreen` y `QrScannerPage`.

<div align="center">
    <img
        src="assets/figma-tb1/AppPhoneIMG6.png"
        width="440"
    />
</div>

*Figura 3.15. Borrador Figma (TB1): Mock-ups de registro y control de asistencia.*

**Logros, certificados y evaluaciones**

Las interfaces presentan el historial de participación, las insignias obtenidas, los certificados verificables y los formularios de evaluación (`Figura 3.16`), consolidados en TB2 con firma `HMAC-SHA256` y lector QR.

<div align="center">
    <img
        src="assets/figma-tb1/AppPhoneIMG7.png"
        width="440"
    />
</div>

*Figura 3.16. Borrador Figma (TB1): Mock-ups de reconocimientos y evaluaciones.*

**Notificaciones y configuración**

Finalmente, se presentan las pantallas preliminares de notificaciones y preferencias (`Figura 3.17`), materializadas en TB2 como centro de notificaciones in-app con polling cada 20 s y alertas sonoras `.ogg`/`.caf`.

<div align="center">
    <img
        src="assets/figma-tb1/AppPhoneIMG8.png"
        width="440"
    />
</div>

*Figura 3.17. Borrador Figma (TB1): Mock-ups de notificaciones y configuración.*

En conjunto, los mock-ups reflejan el punto de partida visual previo a la ejecución y validación documentada en la sección `4.3` del Capítulo IV.

#### 3.1.4.4. Mobile Applications User Flow Diagrams

El Mobile Applications User Flow Diagram representa la secuencia de navegación preliminar diseñada en Figma para BlockVoluntariado, mostrando cómo estudiantes y organizaciones recorren autenticación, perfil, descubrimiento, postulación, seguimiento y logros.

<div align="center">
    <img
        src="assets/figma-tb1/AppPhoneFlowDiagram.png"
        width="440"
    />
</div>

*Figura 3.18. Borrador Figma (TB1): User Flow Diagrams.*

#### 3.1.4.5. Mobile Applications Prototyping

El Mobile Applications Prototyping presenta las conexiones de navegación del prototipo interactivo inicial en Figma de BlockVoluntariado entre pantallas de autenticación, perfil, descubrimiento, actividades, evaluaciones y gestión para ONG.

<div align="center">
    <img
        src="assets/figma-tb1/AppPhonePrototyping.png"
        width="440"
    />
</div>

*Figura 3.19. Borrador Figma (TB1): Mobile Applications Prototyping.*

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>


# Capítulo IV: Product Implementation & Validation

## 4. Product Implementation & Validation

En este capítulo se documenta el proceso de implementación, configuración, despliegue y validación de los productos digitales que conforman la solución **BlockVoluntariado**.

La solución está compuesta por cuatro productos integrados: una **Landing Page** orientada a presentar la propuesta de valor y facilitar el descubrimiento de la plataforma (`BlockVoluntariado-website`); una **aplicación móvil nativa para Android** (`BlockVoluntariado-android`); una **aplicación móvil multiplataforma Flutter/iOS** (`BlockVoluntariado-iOS`); y un conjunto de **servicios RESTful en Spring Boot** (`Blockvoluntariado-platform`) conectados a **Aiven for MySQL (SSL)** y desplegados en **Render**.

Durante esta sección se presentan las herramientas utilizadas por el equipo, la estrategia de control de versiones, las convenciones aplicadas al código fuente y la configuración utilizada para el despliegue de los diferentes productos, seguidas por la evolución incremental de los Sprints 1, 2 y 3 (Trabajo Final TB2).

## 4.1. Software Configuration Management

Para el desarrollo de BlockVoluntariado se establecieron herramientas, convenciones y prácticas de configuración orientadas a mantener la consistencia del proyecto y facilitar el trabajo colaborativo entre los integrantes del equipo.

La gestión de configuración comprende los entornos empleados para diseño, desarrollo, pruebas y despliegue; el control de versiones mediante Git y GitHub; las convenciones aplicadas al código fuente; y los procedimientos utilizados para publicar los diferentes productos que componen la solución.

Las siguientes secciones documentan las herramientas y configuraciones utilizadas durante el desarrollo del proyecto.

### 4.1.1. Software Development Environment Configuration

Para el desarrollo de BlockVoluntariado se utilizan diferentes herramientas de software que permiten cubrir las actividades relacionadas con el diseño UX/UI, desarrollo web, desarrollo móvil nativo y multiplataforma, implementación de servicios RESTful, gestión de base de datos, control de versiones, pruebas automatizadas, documentación y despliegue continuo.

A continuación, se describen las principales herramientas utilizadas, indicando su propósito dentro del proyecto y su ruta de referencia o descarga.

| Actividad | Producto / Tecnología | Tipo | Propósito en BlockVoluntariado | Ruta de referencia / descarga |
|---|---|---|---|---|
| Product UX/UI Design | Figma | SaaS | Diseño de wireframes, mock-ups, wireflows, user flows y prototipos de la aplicación móvil. | https://www.figma.com/ |
| Software Development - Landing Page | WebStorm | Desktop | Desarrollo y mantenimiento de los archivos HTML, CSS y JavaScript de la Landing Page. | https://www.jetbrains.com/webstorm/ |
| Software Development - Landing Page | HTML5 / CSS3 / ES6 | Tecnología web | Estructura semántica accesible (`aria-*`), sistema visual Flat UI con SVG inline e i18n EN/ES. | https://developer.mozilla.org/ |
| Software Development - Android | Android Studio | Desktop | IDE utilizado para desarrollar, compilar, ejecutar y depurar la aplicación móvil nativa para Android. | https://developer.android.com/studio |
| Software Development - Android | Kotlin + Jetpack Compose + Material 3 | Lenguaje / Framework UI | Construcción declarativa de pantallas, gestión reactiva con `StateFlow`, persistencia **Room3**, **osmdroid** y **CameraX + ML Kit + ZXing**. | https://developer.android.com/compose |
| Software Development - Flutter/iOS | Flutter + Dart | Framework / Lenguaje | Desarrollo multiplataforma con estética **Cupertino Flat UI**, caché SQLite (**`sqflite`**), **`get_it`**, **`geolocator`** y **`mobile_scanner`**. | https://flutter.dev/ |
| Software Development - Backend | IntelliJ IDEA | Desktop | IDE utilizado para desarrollar y mantener los servicios backend de BlockVoluntariado. | https://www.jetbrains.com/idea/ |
| Software Development - Backend | Spring Boot + Java | Framework / Lenguaje | Implementación de servicios RESTful DDD (`49` rutas / `57` operaciones HTTP REST + `GET /`), Spring Security JWT, firma HMAC-SHA256, i18n y Cucumber BDD. | https://spring.io/projects/spring-boot |
| Build Management | Maven / Gradle | Desktop / CLI | Empaquetado y pruebas del backend (`./mvnw.cmd test`) y compilación/pruebas móviles (`./gradlew`). | https://maven.apache.org/ / https://gradle.org/ |
| Data Management | Aiven for MySQL 8.4.11 / H2 | DBaaS / Testing DB | Persistencia productiva cifrada por SSL (`defaultdb`) en Aiven y base en memoria H2 para pruebas automatizadas. | https://aiven.io/mysql |
| Source Code Management | Git / GitHub | Desktop / SaaS | Control de versiones distribuido, Pull Requests y GitHub Actions CI/CD. | https://github.com/ |
| Software Testing / API Documentation | Swagger / OpenAPI 3.1 + JUnit + Cucumber | Estándar / Suite de Pruebas | Documentación viva en `/swagger-ui.html` (`/v3/api-docs`) y ejecución de suites JUnit 4/5 y BDD. | https://swagger.io/ |
| Software Deployment - Web | GitHub Pages | SaaS | Publicación y alojamiento de la Landing Page de BlockVoluntariado con HTTPS. | https://pages.github.com/ |
| Software Deployment - Backend | Render Cloud (Docker) | PaaS / Cloud | Ejecución productiva en contenedor Docker del backend (`blockvoluntariado-api.onrender.com`). | https://render.com/ |
| Software Deployment - Mobile | Firebase App Distribution | SaaS / CI/CD | Distribución automática de compilaciones release hacia grupos de testers mediante GitHub Actions (`app-release.apk`). | https://firebase.google.com/docs/app-distribution |
| Containerization | Docker | Desktop / CLI | Empaquetado reproducible multinivel del backend (`eclipse-temurin:21-jdk-noble` build / `21-jre-noble` runtime). | https://www.docker.com/ |
| Software Documentation | Markdown / PlantUML | Formato / DSL | Elaboración colaborativa del informe técnico y diagramas arquitectónicos como código. | https://www.markdownguide.org/ |

La Landing Page se encuentra publicada en: `https://upc-pre-202620-1acc0238-4945-bv.github.io/BlockVoluntariado-website/` y la API REST pública en: `https://blockvoluntariado-api.onrender.com/swagger-ui.html`.

##### Especificación Técnica de los Entornos de Desarrollo

| Componente | Especificación Técnica | Versión / Entorno | Responsable de Configuración |
|---|---|---|---|
| Lenguaje Backend | Java SE Development Kit (OpenJDK 21 / JBR 25.0.3 verificación local) | Java 21 target (`pom.xml`) | Sebastian Tavara |
| Framework Backend | Spring Boot (WebMVC, Data JPA, Validation, Security) | 4.0.6 (OpenAPI `springdoc` 3.0.3, `jjwt` 0.12.6, Cucumber 8.1.0) | Sebastian Tavara / Diego Cabrejos |
| Gestor de Construcción Backend | Apache Maven Wrapper | Maven Wrapper (`./mvnw.cmd`) | Sebastian Tavara |
| Base de Datos Productiva / Pruebas | Aiven for MySQL 8.4.11 (SSL obligatorio) / H2 (`MODE=MySQL`) | MySQL 8.4.11 SSL / H2 Test | Sebastian Tavara |
| Lenguaje y Build Android | Kotlin + AGP + Gradle Wrapper + KSP | Kotlin 2.4.20 / AGP 9.3.3 / Gradle 9.5.0 / KSP 2.3.6 | Ghorghet Tuncar / Sebastian Tavara |
| Framework UI y Persistencia Android | Jetpack Compose + Material 3 + Room3 + Hilt + Retrofit | Compose BOM 2026.09.00 / Room 3.0.3 / Hilt 2.60.1 / Retrofit 3.0.0 | Diego Cabrejos / Sebastian Tavara |
| Mapas, GPS y QR Android | `osmdroid-android` + CameraX + Google ML Kit + ZXing | osmdroid 6.1.20 / CameraX 1.4.1 / ML Kit 17.3.0 / ZXing 3.5.3 | Ghorghet Tuncar |
| Target & Min SDK Android | Android SDK | Compile/Target API 37 / Min SDK 24 | Sebastian Tavara / Ghorghet Tuncar |
| Framework Multiplataforma iOS | Flutter + Dart SDK (`Cupertino`, `sqflite`, `get_it`, `geolocator`, `mobile_scanner`) | Dart `^3.13.5` / AGP 9.3.1 / Gradle 9.5.0 / JDK 17 (CI APK) | Ghorghet Tuncar / Sebastian Tavara |
| Despliegue Cloud y Distribución | Render Web Service (`render.yaml`) + Firebase App Distribution | Docker (`eclipse-temurin:21-jre-noble`) + GitHub Actions | Sebastian Tavara |
| Sistema Operativo de Desarrollo | Microsoft Windows 11 Pro 64-bit | Versión 23H2+ | Equipo de Desarrollo |

#### 4.1.2. Source Code Management

BlockVoluntariado gestiona el ciclo de vida del código fuente mediante una organización colaborativa en GitHub fundamentada en el flujo de trabajo **GitFlow** y la especificación de **Conventional Commits**. Esta estructura garantiza la trazabilidad entre los requisitos funcionales, las ramas de trabajo y los incrementos de software desplegados.

| Producto | Repositorio Oficial | Rama de Producción (`main`) | Rama de Integración (`develop`) | Estrategia de Ramificación |
|---|---|---|---|---|
| Informe del Proyecto | [BlockVoluntariado-report](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-report) | `main` | `develop` | Ramas personales `dev/<integrante>`, integración mediante Pull Requests revisados. |
| Landing Page | [BlockVoluntariado-website](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-website) | `main` | `main` (publicación directa) | Integración en `main` con despliegue continuo en GitHub Pages. |
| Backend REST API | [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `develop` | Ramas `feature/<bounded-context>`, validación Maven + Cucumber BDD y despliegue Render en `main`. |
| Aplicación Android | [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `main` | `develop` | Ramas `feature/<modulo>`, compilación Gradle 9.5.0 y workflow Firebase App Distribution. |
| Aplicación Flutter / iOS | [BlockVoluntariado-iOS](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-iOS) | `main` | `develop` | Ramas `feature/<modulo>`, pruebas Flutter y workflow Firebase App Distribution. |

##### Convenciones de Ramificación y Commits

1. **Ramas Principales:**
   - `main`: Almacena exclusivamente versiones estables, probadas y candidatas a liberación (*releases*).
   - `develop`: Rama troncal de integración continua donde convergen las características terminadas.
2. **Ramas de Soporte:**
   - `feature/<nombre-historia>`: Ramas derivadas de `develop` para la construcción de User Stories específicas.
   - `release/<version>`: Ramas de estabilización previa a la entrega académica.
   - `hotfix/<descripcion>`: Correcciones críticas generadas directamente sobre `main`.
3. **Formato de Mensajes de Commit (Conventional Commits v1.0.0):**
   - `<tipo>(<alcance opcional>): <descripción imperativa breve>`
   - Tipos válidos: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `perf`, `build`, `ci` y `chore`.
4. **Versionado Semántico (SemVer 2.0.0):**
   - Se utiliza el formato `MAJOR.MINOR.PATCH` (e.g., `v1.0.0` para AV1, `v2.0.0` para TB1, `v3.1.0` para TB2).

#### 4.1.3. Source Code Style Guide & Conventions

Para mejorar la legibilidad y facilitar la colaboración, el equipo emplea nomenclatura en idioma inglés y convenciones estandarizadas conforme a cada lenguaje:

| Producto | Convenciones Documentadas y Aplicadas |
|---|---|
| HTML5 | Etiquetas semánticas (`<header>`, `<main>`, `<section>`, `<footer>`), atributos `alt` y `aria-*`, indentación consistente. |
| CSS3 | Variables CSS para paleta institucional (`--bv-blue`, `--bv-orange`), soporte tema claro/oscuro y diseño adaptable sin emojis. |
| JavaScript | Nomenclatura `camelCase` para variables y funciones, constantes en `UPPER_SNAKE_CASE`, carga modular por dominio (`i18n.js`, `search.js`, `videos.js`). |
| Kotlin / Android | Nomenclatura `PascalCase` para Composables y clases, `camelCase` para funciones y propiedades, inyección Hilt y arquitectura MVVM + Clean Architecture. |
| Dart / Flutter iOS | Archivos en `snake_case.dart`, clases/widgets en `PascalCase`, inyección con `GetIt`, capas `domain` / `application` / `infrastructure` / `presentation` y widgets Cupertino. |
| Java / Spring Boot | Nomenclatura `PascalCase` para clases y controladores, `camelCase` para métodos, manejo global de excepciones con `@RestControllerAdvice` y arquitectura DDD. |
| Pruebas BDD | Escenarios Gherkin en inglés con estructura formal `Given`, `When` y `Then`. |

#### 4.1.4. Software Deployment Configuration

El despliegue de las soluciones digitales de BlockVoluntariado se encuentra orquestado conforme a la naturaleza tecnológica de cada artefacto:

1. **Landing Page (Frontend Web Informativo):**
   - **Repositorio:** `BlockVoluntariado-website`
   - **Plataforma de Hosting:** GitHub Pages (`main`)
   - **URL Pública Oficial:** `https://upc-pre-202620-1acc0238-4945-bv.github.io/BlockVoluntariado-website/`
   - **Procedimiento:** Sincronización de archivos estáticos (`index.html`, `css/`, `js/`, `html/terms.html`, `html/privacy.html`, `Downloads/app-debug.apk`) con HTTPS habilitado.

2. **Backend REST API (Plataforma de Servicios en Producción):**
   - **Repositorio:** `Blockvoluntariado-platform` (rama `main`)
   - **Entorno de Despliegue:** **Render Web Service (Docker)** configurado mediante [render.yaml](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform/blob/main/render.yaml) y conectado a **Aiven for MySQL 8.4.11** con SSL obligatorio (`application-prod.properties`).
   - **URL Pública / Base:** `https://blockvoluntariado-api.onrender.com`
   - **Documentación Swagger / OpenAPI:** `https://blockvoluntariado-api.onrender.com/swagger-ui.html` (esquema JSON en `/v3/api-docs`, usado también como `healthCheckPath`).
   - **Procedimiento de Empaquetado (`Dockerfile` multinivel):**
     ```dockerfile
     FROM eclipse-temurin:21-jdk-noble AS builder
     WORKDIR /build
     COPY .mvn/ .mvn/
     COPY mvnw pom.xml ./
     RUN chmod +x ./mvnw && ./mvnw dependency:go-offline -B || true
     COPY src/ src/
     RUN ./mvnw clean package -DskipTests -B

     FROM eclipse-temurin:21-jre-noble
     WORKDIR /app
     RUN addgroup --system spring && adduser --system spring --ingroup spring
     USER spring:spring
     COPY --from=builder /build/target/platform-0.0.1-SNAPSHOT.jar app.jar
     EXPOSE 8080
     ENV SPRING_PROFILES_ACTIVE=prod
     ENV PORT=8080
     ENTRYPOINT ["java", "-XX:+UseContainerSupport", "-XX:MaxRAMPercentage=75.0", "-Djava.security.egd=file:/dev/./urandom", "-jar", "app.jar"]
     ```
   - **Variables de Entorno en Render:** `SPRING_PROFILES_ACTIVE=prod`, `DATABASE_URL`, `DATABASE_PORT`, `DATABASE_NAME=defaultdb`, `DATABASE_USER=avnadmin`, `DATABASE_PASSWORD`, `JWT_SECRET`, `CERT_HMAC_SECRET`.

3. **Aplicación Móvil Android:**
   - **Repositorio:** `BlockVoluntariado-android` (`main`)
   - **Endpoint Configurado:** `BuildConfig.API_BASE_URL` = `"https://blockvoluntariado-api.onrender.com/api/"` (sobrescribible con `-PAPI_BASE_URL=...`).
   - **Mecanismos de Distribución:**
     - **Firebase App Distribution (CI/CD):** Workflow manual `.github/workflows/firebase-distribution.yml` en GitHub Actions que ejecuta `./gradlew testDebugUnitTest`, `./gradlew assembleRelease` y publica `app-release.apk` al grupo `testers`.
     - **Descarga directa desde Landing Page:** Compilación `./gradlew assembleDebug` publicada en `BlockVoluntariado-website/Downloads/app-debug.apk`.

4. **Aplicación Móvil Flutter / iOS:**
   - **Repositorio:** `BlockVoluntariado-iOS` (`main`)
   - **Endpoint Configurado:** `ApiConfig.baseUrl` (`String.fromEnvironment('API_BASE_URL', defaultValue: 'https://blockvoluntariado-api.onrender.com/api')`).
   - **Mecanismo de Distribución:** Workflow `.github/workflows/firebase-distribution.yml` en GitHub Actions (runner Ubuntu con JDK 17) que ejecuta `flutter test`, configura mirror Maven Central, compila `flutter build apk --release --dart-define=API_BASE_URL=...` (`app-release.apk`) y distribuye mediante **Firebase App Distribution** al grupo `testers`, manteniendo compatibilidad nativa iOS (`ios/Runner/Info.plist` y `AppDelegate.swift` con audio `.caf`).

---

### 4.2. Landing Page & Mobile Application Implementation

La sección presenta los incrementos del Sprint 1, el Sprint 2 y el Sprint 3 documentados a partir de las actividades registradas en el gestor del proyecto y en los cinco repositorios oficiales de la organización:

- Website: [https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-website](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-website/commits/main)
- Android: [https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android/commits/main)
- Flutter / iOS: [https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-iOS](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-iOS/commits/main)
- Platform: [https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform/commits/main)
- Report: [https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-report](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-report/commits/main)

#### 4.2.1. Sprint 1

El Sprint 1 se orientó a obtener un primer incremento observable de BlockVoluntariado y sentar las bases de integración entre Landing Page, backend y experiencia móvil.

##### 4.2.1.1. Sprint Planning 1


| Campo | Información                                                                                                                                                                                                                                                                                                                                               |
|---|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Sprint | Sprint 1                                                                                                                                                                                                                                                                                                                                                  |
| Fecha | 07-10-2026                                                                                                                                                                                                                                                                                                                                                |
| Hora | 12:00 pm                                                                                                                                                                                                                                                                                                                                                  |
| Modalidad / lugar | Reunión virtual mediante WhatsApp y coordinación por GitHub                                                                                                                                                                                                                                                                                               |
| Preparado por | Cabrejos Chocco, Diego Alexander                                                                                                                                                                                                                                                          |
| Participantes | Cabrejos Chocco, Diego Alexander; Tavara Correa, Sebastian Oswaldo; Tuncar Vila, Ghorghet Saul                                                                                                                                                                                            |
| Sprint 0 Review Summary | No aplica. Corresponde al primer Sprint del proyecto.                                                                                                                                                                                                                                                                                                     |
| Sprint 0 Retrospective Summary | No aplica. No existe un Sprint anterior.                                                                                                                                                                                                                                                                                                                  |
| Sprint Goal | Proporcionar a estudiantes universitarios y organizaciones sociales una primera experiencia digital de BlockVoluntariado mediante una Landing Page pública y adaptable, estableciendo las capacidades iniciales de la plataforma de servicios y la aplicación Android para facilitar el descubrimiento y futura gestión de oportunidades de voluntariado. |
| Meta 1: Landing Page | Completar y publicar el 100 % de las secciones previstas de la Landing Page, incluyendo navegación, diseño adaptable para escritorio y móvil y presentación de los beneficios de BlockVoluntariado.                                                                                                                                                       |
| Meta 2: Backend | Alcanzar al menos el 70 % del alcance funcional comprometido para los servicios RESTful y desplegar el backend, documentando las operaciones implementadas mediante OpenAPI/Swagger.                                                                                                                                                                      |
| Meta 3: Aplicación Android | Implementar y demostrar las pantallas core priorizadas de la aplicación Android. El equipo establece como meta interna avanzar aproximadamente el 70 % del alcance móvil planificado para esta etapa.                                                                                                                                                     |
| Meta 4: Diseño UI/UX | Completar los artefactos del Capítulo III: Style Guidelines, Information Architecture, wireframes, mock-ups, wireflows, user flows y prototipos correspondientes al alcance definido.                                                                                                                                                                     |
| Meta 5: Gestión y documentación | Documentar el Sprint 1 en el Capítulo IV, incluyendo configuración del entorno, control de versiones, Sprint Backlog, evidencias de desarrollo, pruebas, ejecución, despliegue y colaboración.                                                                                                                                                            |
| Meta 6: Mejoras de AV1 | Revisar y corregir los artefactos de análisis, requisitos y arquitectura elaborados durante AV1, incorporando las observaciones del docente.                                                                                                                                                                                                              |
| Métrica de cumplimiento | Landing Page: 100 % de secciones comprometidas publicadas y verificadas. Backend: mínimo 70 % del alcance comprometido implementado y desplegado. Android: pantallas core demostrables y seguimiento de la meta interna de avance. Documentación: secciones y evidencias requeridas completadas y revisadas.                                              |
| Sprint 1 Velocity | **64 Story Points** (`19` ítems completados: `18` HUs + `TS01`, conciliados con Product Backlog `2.4.3`). |
| Sum of Story Points | **64 Story Points** (`#1` a `#19` de `2.4.3`). |

##### 4.2.1.2. Aspect Leaders and Collaborators

La matriz LACX asigna al líder (`L`) y los colaboradores (`C`) por aspecto técnico del Sprint 1, coherente con las ramas, commits y entregables reportados.

| Integrante y GitHub username                        | Landing Page | Backend | Android | UX/UI y prototipos | Pruebas / despliegue |
|-----------------------------------------------------|:---:|:---:|:---:|:---:|:---:|
| Cabrejos Chocco, Diego Alexander — `MOTOX-357`      | **L** | C | C | **L** | C |
| Tavara Correa, Sebastian Oswaldo — `SebastianTavara` | C | **L** | C | C | **L** |
| Tuncar Vila, Ghorghet Saul — `Ghorghet`            | C | C | **L** | C | C |

##### 4.2.1.3. Sprint Backlog 1

El Sprint Backlog descompone las User Stories priorizadas en tareas técnicas específicas asignadas a cada miembro del equipo, con estimación en horas hombre, responsables y seguimiento de estado durante el Sprint 1. A efectos de trazabilidad con el catálogo general de la sección `2.4.1`, los identificadores operativos del Sprint 1 (`US01`–`US09`) corresponden a las siguientes historias oficiales:

| ID Sprint 1 | Historia(s) Oficial(es) (`2.4.1` / `2.4.3`) | Alcance Trazado |
|:---:|:---:|---|
| `US01` | `HU01`, `HU02`, `HU03`, `HU24` | Descubrimiento y detalle de convocatorias por causa y búsqueda |
| `US02` | `HU07`, `HU08`, `HU09` | Registro ético e inicio de sesión de estudiantes (`ROLE_STUDENT`) y ONG (`ROLE_ORGANIZATION`) con JWT |
| `US03` | `HU35`, `HU36`, `HU37`, `HU38` | Creación, edición, publicación/cierre y listado de convocatorias propias |
| `US04` | `HU21`, `HU39`, `HU41`, `HU42` | Postulación de estudiantes, lista de postulantes y aceptación/rechazo por ONG |
| `US05` | `HU45` | Registro inicial de asistencia efectiva y horas acreditadas (`actividades`/`asistencias`) |
| `US06` | `HU12` | Consulta y edición del perfil de estudiante voluntario |
| `US07` | Base `SHA-256` (`CertificadosController`) | Generación inicial de huella SHA-256 y verificación en servidor (ampliada con `HMAC-SHA256` + QR en `HU19` / `HU20` en Sprint 3) |
| `US08` | Base inbox (`NotificationsController`) | Bandeja y preferencias REST iniciales de notificaciones (polling + sonido en `HU28`–`HU31` en Sprint 2/3) |
| `US09` | `HU50`, `TS01` | Landing Page bilingüe con descarga Android y arquitectura REST DDD Spring Boot `4.0.6` (`49` rutas OpenAPI) |

**Tablero del Sprint 1 (GitHub Projects):** https://github.com/orgs/upc-pre-202620-1ACC0238-4945-BV/projects/1

| User Story ID y Título | Task ID | Tarea Técnica | Descripción y Entregable | Estimación (h) | Responsable | Estado |
|---|---|---|---|:---:|---|:---:|
| US01: Exploración de Oportunidades | TSK-01 | Diseño de pantalla de Discovery (`HomeScreen`) | Composables `HomeScreen` / `ConvocatoriaList` con filtros por causa social y buscador reactivo. | 6 | Ghorghet Tuncar | Done |
| US01: Exploración de Oportunidades | TSK-02 | Endpoints de consulta de convocatorias | Endpoint `GET /api/v1/convocatorias` con filtros por `causa`, `distrito` y `estado`. | 5 | Sebastian Tavara | Done |
| US02: Registro e Inicio de Sesión | TSK-03 | Módulo de autenticación móvil | Vistas de `OnboardingScreen`, `LoginScreen` y `RegisterScreen` con validación de formularios y tokens JWT. | 8 | Sebastian Tavara | Done |
| US02: Registro e Inicio de Sesión | TSK-04 | Servicios IAM de autenticación | Endpoints `POST /api/v1/auth/register/*` y `POST /api/v1/auth/login` con Spring Security y hashing BCrypt. | 7 | Sebastian Tavara | Done |
| US03: Publicación de Convocatorias | TSK-05 | Formulario secuencial de convocatoria | Pantalla `CreateConvocatoriaDialog` para creación con causa, fechas y vacantes. | 6 | Diego Cabrejos | Done |
| US03: Publicación de Convocatorias | TSK-06 | Lógica de negocio de convocatorias | Endpoints `POST /api/v1/convocatorias` y transiciones `BORRADOR` → `PUBLICADA` / `CERRADA` (`PATCH /publicar`). | 6 | Diego Cabrejos | Done |
| US04: Envío y Gestión de Postulaciones | TSK-07 | Pantalla de mis postulaciones (`MisPostulacionesScreen`) | Listado de postulaciones del voluntario con estados (`PENDIENTE`, `ACEPTADA`, `RECHAZADA`, `CANCELADA`). | 5 | Sebastian Tavara | Done |
| US04: Envío y Gestión de Postulaciones | TSK-08 | Workflow de selección de candidatos | Endpoints `POST /postulaciones` y `PATCH /postulaciones/{id}/aceptar` / `rechazar` con control de cupos. | 7 | Sebastian Tavara | Done |
| US05: Control de Asistencia | TSK-09 | Checklist de participantes (`AsistenciaScreen`) | Vista para coordinadores de ONG con marcado de asistencia (`isPresent`) y `certifiedHours`. | 6 | Diego Cabrejos | Done |
| US05: Control de Asistencia | TSK-10 | Endpoint de registro de asistencia | Endpoint `POST /api/v1/actividades/{id}/asistencias` con cómputo de horas acreditadas. | 5 | Diego Cabrejos | Done |
| US06: Perfil del Voluntario | TSK-11 | Gestión de perfil y preferencias (`ProfileHomeScreen`) | Pantallas de edición de datos del voluntario, intereses y disponibilidad. | 6 | Ghorghet Tuncar | Done |
| US07: Certificados Digitales | TSK-12 | Generación de resumen SHA-256 | Cálculo determinístico de huella `SHA-256` en `DigitalCertificate` y endpoint de verificación (`/verificar/{hash}`, reforzado en Sprint 3 con `HMAC-SHA256`). | 6 | Sebastian Tavara | Done |
| US08: Notificaciones In-App | TSK-13 | Centro de notificaciones (`NotificationsInboxScreen`) | Inbox de alertas del sistema, filtro por no leídas y actualización mediante `PATCH /leer`. | 5 | Sebastian Tavara | Done |
| US09: Landing Page Pública | TSK-14 | Construcción y despliegue web | Sitio responsive en HTML5/CSS3/JS publicado en GitHub Pages con descarga APK. | 8 | Diego Cabrejos | Done |

##### 4.2.1.4. Development Evidence for Sprint Review

Las evidencias de desarrollo vinculan directamente las ramas, commits reales verificados en Git y entregables de código fuente elaborados durante el Sprint 1 a través de los repositorios del proyecto:

| Repositorio | Rama | Commit ID | Mensaje de Commit (Conventional Commits / Git Real) | Fecha | Autor |
|---|---|:---:|---|:---:|---|
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `develop` | `fca5d01` | `Merge branch 'feature/notifications' into develop` | 2026-10-09 | Sebastian Tavara |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `feature/notifications` | `aa1b2fc` | `feat(notifications): implement Bounded Context Communication & Notifications with in-app inbox, unread filtering, and preferences configuration` | 2026-10-09 | Sebastian Tavara |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `feature/gamificationFeedback` | `389d817` | `feat(recognition): implement Bounded Context Recognition & Evaluation with SHA-256 digital certificate verification, gamification badges, CV history, and reciprocal reviews` | 2026-10-09 | Diego Cabrejos |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `feature/participationTracking` | `374ae67` | `feat(participation): implement Bounded Context Participation Management with activity execution, field attendance checklist, and hours accreditation` | 2026-10-09 | Diego Cabrejos |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `feature/application` | `9a1ba0e` | `feat(application): implement application flow, my applications screen with status badges, and PostulacionesController integration` | 2026-10-09 | Sebastian Tavara |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `feature/authOnboarding` | `af9f47e` | `feat(iam): implement Onboarding, Login, Register and Password Recovery with AuthController integration` | 2026-10-09 | Sebastian Tavara |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `develop` | `247de6c` | `feat(core): setup network interceptor, token manager and standardize convocatoria remote DTOs` | 2026-10-09 | Sebastian Tavara |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `feature/volunteerProfile` | `c96a737` | `feat: implement volunteer profile management feature and update navigation` | 2026-10-09 | Ghorghet Tuncar |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `feature/discoveryVolunteering` | `d61ac62` | `fix: add domain` | 2026-10-08 | Ghorghet Tuncar |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `7bab7fb` | `feat(web): add root redirect controller to swagger and permit public root path` | 2026-10-09 | Ghorghet Tuncar |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `bd27849` | `feat(deploy): add production configuration, dockerfile, and deployment assets for azure` | 2026-10-08 | Ghorghet Tuncar |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `b60f0cc` | `feat(volunteering): implement volunteering management bounded context with convocatorias catalog, lifecycle, and filters` | 2026-10-07 | Sebastian Tavara |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `95ff5b9` | `feat(applications): implement application management bounded context with matchflow, vacancy check, and review endpoints` | 2026-10-07 | Ghorghet Tuncar |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `13f66f5` | `feat(recognition): implement recognition and evaluation bounded context with sha-256 digital certificates, gamification, and reviews` | 2026-10-07 | Sebastian Tavara |
| [BlockVoluntariado-website](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-website) | `main` | `eff22a6` | `Fix: Update the landing page` | 2026-10-05 | Diego Cabrejos |
| [BlockVoluntariado-website](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-website) | `main` | `13a9122` | `fix: fix code sections and solve bug` | 2026-10-05 | Diego Cabrejos |
| [BlockVoluntariado-website](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-website) | `main` | `a29fc22` | `Fix: all code order` | 2026-10-05 | Diego Cabrejos |
| [BlockVoluntariado-website](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-website) | `main` | `5d08680` | `Fix: Add apk` | 2026-10-10 | Diego Cabrejos |
| [BlockVoluntariado-report](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-report) | `develop` | `3799df3` | `Merge pull request #17 from upc-pre-202620-1ACC0238-4945-BV/dev/diego` | 2026-10-09 | Diego Cabrejos |
| [BlockVoluntariado-report](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-report) | `dev/diego` | `3848a9b` | `Fix: Add 4.2.1.1` | 2026-10-09 | Diego Cabrejos |
| [BlockVoluntariado-report](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-report) | `dev/diego` | `25665ff` | `Feat: Add 4.1.1` | 2026-10-09 | Diego Cabrejos |

##### 4.2.1.5. Testing Suite Evidence for Sprint Review

Durante el Sprint 1 se ejecutaron comprobaciones funcionales y unitarias preliminares sobre los casos iniciales (`TS-01` a `TS-06`), sin haber archivado reportes Surefire/JUnit XML en el repositorio en ese corte. Para subsanar la diferencia detectada en AV2, en el Sprint 3 (`4.2.3.5`) dichas validaciones se formalizaron en suites ejecutables reproducibles con Maven (`ConvocatoriaDomainTest`, `PostulacionDomainTest`, `DigitalCertificateIntegrityTest`, `AuthAndVolunteeringIntegrationTest`, `ApplicationAndRecognitionIntegrationTest` y `RunCucumberTest`). A continuación se consigna la matriz de trazabilidad histórica del Sprint 1:

| ID de Prueba | Tipo de Prueba | Componente / Endpoint Evaluado | User Story Asociada | Criterio de Aceptación Verificado | Estado Histórico / Reemplazo TB2 |
|---|---|---|---|---|:---:|
| TS-01 | Unitaria (preliminar) | Reglas de `Convocatoria` | US03 (`HU35`) | Verifica que una convocatoria no pueda publicarse si la fecha de fin es anterior a la fecha de inicio o si los cupos son menores a 1. | Verificada en corte inicial; automatizada en `ConvocatoriaDomainTest` (`4.2.3.5`) |
| TS-02 | Unitaria (preliminar) | Máquina de estados de `Postulacion` | US04 (`HU41`, `HU42`) | Valida que las transiciones de estado de postulación sigan la máquina de estados estricta (`PENDIENTE` $\rightarrow$ `ACEPTADA` / `RECHAZADA`). | Verificada en corte inicial; automatizada en `PostulacionDomainTest` (`4.2.3.5`) |
| TS-03 | Unitaria (preliminar) | Resumen SHA-256 en certificados | US07 (`HU19`) | Comprueba que el cálculo del hash SHA-256 sea determinístico sobre los datos del voluntario y actividad; en Sprint 3 se incorporó la firma `issuerSignature` HMAC-SHA256 del servidor. | Verificada en corte inicial; automatizada en `DigitalCertificateIntegrityTest` (`4.2.3.5`) |
| TS-04 | Integración (preliminar) | Flujo de autenticación JWT (`AuthenticationController`) | US02 (`HU07`, `HU09`) | Prueba el flujo completo de registro y generación de token JWT, comprobando respuesta HTTP 200 y cabecera `Authorization`. | Verificada en corte inicial; automatizada en `AuthAndVolunteeringIntegrationTest` (`4.2.3.5`) |
| TS-05 | Integración (preliminar) | Catálogo y persistencia (`ConvocatoriasController`) | US01, US03 (`HU01`, `HU35`) | Verifica la persistencia en base de datos MySQL y la recuperación de convocatorias mediante `GET /api/v1/convocatorias`. | Verificada en corte inicial; automatizada en `AuthAndVolunteeringIntegrationTest` (`4.2.3.5`) |
| TS-06 | Integración (preliminar) | Prevención de duplicados (`PostulacionesController`) | US04 (`HU21`) | Comprueba que un voluntario no pueda postular dos veces a la misma convocatoria activa. | Verificada en corte inicial; automatizada en `ApplicationAndRecognitionIntegrationTest` (`4.2.3.5`) |

##### 4.2.1.6. Execution Evidence for Sprint Review

El diseño presentado en Figma y el sitio web publicado permiten ilustrar la experiencia propuesta. Sin embargo, cada imagen debe clasificarse correctamente según su origen.

**Evidencia visual de la Landing Page en escritorio:**

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/capitulo4/landing-escritorio.png" alt="Captura facilitada de la Landing Page en escritorio" width="610" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.1. Vista de la Landing Page de BlockVoluntariado en navegador de escritorio. Fuente: captura compartida por el equipo.</em></p>
</div>

**Evidencia visual de la Landing Page en móvil:**

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/capitulo4/landing-movil.png" alt="Capturas facilitadas de la Landing Page en móvil" width="560" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.2. Adaptación móvil del sitio publicada por el equipo. Fuente: capturas compartidas por el equipo.</em></p>
</div>

**Aplicación Android:** La aplicación móvil cuenta con sus pantallas core implementadas en Jetpack Compose (`LoginScreen`, `HomeScreen`, `MisPostulacionesScreen`, `MisActividadesScreen`, `LogrosCertificadosScreen`), comunicadas con el backend RESTful mediante la capa de servicios de Retrofit. Las capturas de ejecución se integran directamente desde las pruebas en emulador y dispositivos físicos (`4.2.3.6`).

##### 4.2.1.7. Services Documentation Evidence for Sprint Review

El backend de BlockVoluntariado expone una API RESTful documentada mediante OpenAPI 3.1 y Swagger UI, accesible localmente y en el entorno cloud en `/swagger-ui.html`. A continuación se detallan las operaciones representativas implementadas durante el Sprint 1 con los nombres reales de los atributos JSON de respuesta:

| Método HTTP | Endpoint | Bounded Context | Propósito y Parámetros Principales | Código HTTP / Respuesta de Ejemplo | Estado |
|:---:|---|---|---|---|:---:|
| `POST` | `/api/v1/auth/register/student` | IAM | Registro de nuevo estudiante voluntario (`email`, `password`). | `201 Created` — `{"id": 1, "username": "estudiante@upc.edu.pe", "roles": ["ROLE_STUDENT"]}` | Implementado |
| `POST` | `/api/v1/auth/login` | IAM | Autenticación de credenciales y expedición de Bearer JWT token. | `200 OK` — `{"id": 1, "username": "estudiante@upc.edu.pe", "token": "eyJhbGciOi...", "roles": ["ROLE_STUDENT"], "volunteerId": 1}` | Implementado |
| `GET` | `/api/v1/convocatorias` | Volunteering | Catálogo de convocatorias con filtros (`causa`, `distrito`, `estado`). | `200 OK` — `[{"id": 1, "title": "Reforestación Lomas", "remainingVacancies": 15, "status": "PUBLICADA"}]` | Implementado |
| `POST` | `/api/v1/convocatorias` | Volunteering | Creación de nueva oportunidad de voluntariado por parte de una ONG. | `201 Created` — `{"id": 2, "status": "BORRADOR", "title": "Apoyo Escolar"}` | Implementado |
| `PATCH` | `/api/v1/convocatorias/{id}/publicar` | Volunteering | Cambio de estado de convocatoria de borrador a publicada. | `200 OK` — `{"id": 2, "status": "PUBLICADA"}` | Implementado |
| `POST` | `/api/v1/convocatorias/{id}/postulaciones` | Applications | Envío de postulación de estudiante a una convocatoria abierta con reserva de cupo. | `201 Created` — `{"id": 501, "convocatoriaId": 2, "status": "PENDIENTE", "appliedAt": "2026-10-09T14:20:00"}` | Implementado |
| `GET` | `/api/v1/convocatorias/{id}/postulantes` | Applications | Consulta de aspirantes por parte del coordinador de la ONG organizadora. | `200 OK` — `[{"id": 501, "volunteerId": 1, "volunteerName": "Sebastian Tavara", "status": "PENDIENTE"}]` | Implementado |
| `PATCH` | `/api/v1/postulaciones/{id}/aceptar` | Applications | Aceptación oficial del postulante. | `200 OK` — `{"id": 501, "status": "ACEPTADA"}` | Implementado |
| `POST` | `/api/v1/actividades` | Participation | Creación de jornada de voluntariado vinculada a una convocatoria. | `201 Created` — `{"id": 201, "convocatoriaId": 2, "titulo": "Jornada Sábado", "fechaActividad": "2026-10-15"}` | Implementado |
| `POST` | `/api/v1/actividades/{id}/asistencias` | Participation | Registro de asistencia de voluntario en campo (`isPresent`, `certifiedHours`). | `200 OK` — `{"id": 801, "volunteerId": 1, "isPresent": true, "certifiedHours": 5}` | Implementado |
| `POST` | `/api/v1/volunteers/{id}/certificados` | Recognition | Emisión de certificado digital con huella SHA-256 (`issuerSignature` HMAC-SHA256 incorporada en Sprint 3). | `201 Created` — `{"id": 901, "verificationHash": "a8f5c9e2b1...", "accreditedHours": 5}` | Implementado |
| `GET` | `/api/v1/certificados/verificar/{hash}` | Recognition | Consulta pública e inmutable de autenticidad de constancia de voluntariado. | `200 OK` — `{"integrityVerified": true, "volunteerName": "Sebastian Tavara", "organizationName": "TECHO Perú"}` | Implementado |
| `GET` | `/api/v1/usuarios/{id}/notificaciones` | Communication | Bandeja de notificaciones in-app del usuario autenticado. | `200 OK` — `[{"id": 401, "title": "Postulación", "message": "Tu postulación fue aceptada", "isRead": false}]` | Implementado |
| `GET` | `/api/v1/volunteers/{id}/profile` | Volunteers | Obtención del perfil integral, datos académicos e intereses del voluntario. | `200 OK` — `{"id": 1, "universityName": "UPC", "accumulatedHours": 25}` | Implementado |

##### 4.2.1.8. Software Deployment Evidence for Sprint Review

Se documenta la infraestructura y evidencias de despliegue operacional de las soluciones de BlockVoluntariado durante el Sprint 1 (corte TB1):

| Producto | Entorno / Plataforma | URL / Identificador de Acceso | Evidencia Operativa y Verificación | Estado |
|---|---|---|---|:---:|
| **Landing Page** | GitHub Pages (CDN global con HTTPS) | `https://upc-pre-202620-1acc0238-4945-bv.github.io/BlockVoluntariado-website/` | Sitio web publicado, navegable de forma responsive desde navegadores de escritorio y móviles. | Desplegado 100 % |
| **Backend API** | Azure App Service *(corte inicial TB1; migrado a Render + Aiven MySQL SSL en Sprint 3)* | `https://blockvoluntariado-api.azurewebsites.net/swagger-ui.html` *(histórico TB1)* | Contenedor **Spring Boot 4.0.6** ejecutando sobre JDK 21 con controladores REST DDD y conexión MySQL inicial. Más del 70 % de endpoints core implementados y documentados en el corte TB1. | Desplegado > 70 % (migrado a Render en `4.2.3.8`) |
| **Aplicación Android** | Dispositivo móvil Android físico y Emulador | Compilación APK Debug (`app-debug.apk`) | Arquitectura MVVM con Jetpack Compose (`Gradle 9.5.0`). Módulos de Auth, Discovery, Postulaciones y Certificados integrados con la API. | Ejecución Verificada |

##### 4.2.1.9. Team Collaboration Insights during Sprint

Durante el Sprint 1, el equipo aplicó un flujo de trabajo altamente sincronizado mediante GitHub Projects y GitFlow, distribuyendo responsabilidades de acuerdo a la matriz LACX:

| Integrante | Rol Principal en Sprint 1 | Contribuciones y Entregables Clave | Repositorios Impactados |
|---|---|---|---|
| **Cabrejos Chocco, Diego Alexander** | Líder de UI/UX y Landing Page | - Diseño integral del Design System, wireframes y mock-ups en Figma.<br>- Maquetación, estilos CSS responsive y despliegue de la Landing Page en GitHub Pages.<br>- Implementación de vistas móviles de Convocatorias y Asistencia en Jetpack Compose.<br>- Estructuración y consolidación del informe académico conforme a la rúbrica de evaluación. | `BlockVoluntariado-website`, `BlockVoluntariado-android`, `BlockVoluntariado-report` |
| **Tavara Correa, Sebastian Oswaldo** | Líder de Backend y Arquitectura REST | - Implementación de la capa de seguridad IAM con autenticación JWT y roles.<br>- Desarrollo de controladores y servicios para `Applications`, `Recognition` (certificados SHA-256) y `Communication`.<br>- Configuración del `Dockerfile`, integración continua y despliegue en Azure App Service.<br>- Integración del cliente de red Retrofit y TokenManager en la app Android. | `Blockvoluntariado-platform`, `BlockVoluntariado-android`, `BlockVoluntariado-report` |
| **Tuncar Vila, Ghorghet Saul** | Líder de Desarrollo Móvil Android | - Configuración del proyecto base Android con Jetpack Compose y Gradle Kotlin DSL.<br>- Implementación de la pantalla de exploración de convocatorias (`DiscoveryScreen`) y filtros.<br>- Construcción del módulo de perfil de voluntario (`ProfileScreen`) y disponibilidad horaria.<br>- Pruebas funcionales de interfaz en emulador y validación de componentes visuales Material 3. | `BlockVoluntariado-android`, `BlockVoluntariado-report` |

### 4.2.2. Sprint 2

##### 4.2.2.1. Sprint Planning 2

La planificación del Sprint 2 se desarrolló considerando las mejoras pendientes al finalizar el TB1 y los entregables exigidos en el AV2. A diferencia del primer Sprint, en esta iteración se priorizó completar el alcance Android acordado y construir la primera versión de Flutter/iOS.

| Campo | Información |
|---|---|
| Sprint | Sprint 2 — AV2 Sprint Review |
| Fecha | Del 07-11-2026 al 12-11-2026 |
| Hora | 19:00 |
| Modalidad / lugar | Reunión virtual por Google Meet y seguimiento continuo por WhatsApp, GitHub y Trello |
| Preparado por | Cabrejos Chocco, Diego Alexander (consolidación del informe) |
| Participantes | Cabrejos Chocco, Diego Alexander; Tavara Correa, Sebastian Oswaldo; Tuncar Vila, Ghorghet Saul |
| Sprint 1 Review Summary | Tras la entrega TB1, la Landing Page quedó publicada y se contaba con los servicios RESTful iniciales. Se identificó la necesidad de consolidar los flujos de Android, iniciar la aplicación multiplataforma en Flutter/iOS y ampliar las evidencias del `README.md`. |
| Sprint 1 Retrospective Summary | El equipo acordó concentrar el esfuerzo del Sprint 2 en la experiencia móvil (Android y primera versión Flutter/iOS) y mantener sincronizada la trazabilidad documental del informe. |
| Sprint Goal | **Presentar la primera versión navegable de la aplicación Flutter/iOS, consolidar las pantallas principales de Android con ajuste de navegación/sesión y actualizar la documentación técnica del proyecto hacia AV2**. |
| Meta 1: Aplicación Android | Revisar y consolidar pantallas de autenticación, catálogo, postulaciones, perfil, participación, certificados y notificaciones bajo liderazgo de Sebastian Tavara y aportes de Diego Cabrejos; la migración definitiva de repositorios `InMemory` a `Room3` + Render se planificó para cierre en Sprint 3. |
| Meta 2: Flutter / iOS | Construir la primera versión navegable de la aplicación Flutter/iOS (`OnboardingPage`, `AuthPage`, `RegisterPage`, `DiscoveryPage`, `MainPage` y formulario de creación de voluntariados), bajo liderazgo de Ghorghet Tuncar. |
| Meta 3: Backend y Swagger | Mantener operativa la arquitectura REST DDD y la configuración OpenAPI/Swagger iniciada en plataforma, preparando la migración posterior hacia Render + Aiven MySQL SSL para Sprint 3. |
| Meta 4: Documentación | Actualizar integralmente el `README.md`, el Capítulo IV, el Registro de Versiones, el Student Outcome 7, la trazabilidad US/HU y las conclusiones, bajo liderazgo de Diego Cabrejos. |
| Meta 5: Videos AV2 | Definir el alcance inicial de los videos de validación, About-the-Product y About-the-Team, cuya producción definitiva se trasladó al cierre del trabajo final (TB2). |
| Meta 6: Landing Page | Mantener disponible el sitio de BlockVoluntariado en GitHub Pages sin modificaciones funcionales adicionales en esta iteración. |
| Métrica de cumplimiento | Flutter/iOS: flujos navegables de la primera versión implementados y capturados. Android: pantallas principales operativas en modo local/REST a la espera de persistencia Room3 y pruebas unitarias reales en Sprint 3. Documentación: Sprint 2 trazado contra historias `HU01–HU50`. |
| Carga estimada del Sprint 2 | 86 horas planificadas entre el 07 y el 12/11/2026. |
| Sprint 2 Velocity | **43 Story Points** comprometidos en Sprint 2 (`16` ítems en `2.4.3`: `15` HUs + `TS02` — cubre `19 SP` cerrados al corte AV2 en Flutter/iOS y documentación, más `24 SP` de paridad e integración móvil completados hacia el cierre TB2 en `4.2.3`). |
| Sum of Story Points | **43 Story Points** (`#20` a `#35` de `2.4.3`). |

**Alcance y estado del cierre:** Al finalizar el Sprint 2 el equipo entregó al **100 % la primera versión navegable de Flutter/iOS** (en modo DEBUG, documentada en `4.2.2.6`), mantuvo el sitio web operativo en GitHub Pages y avanzó el módulo móvil Android con pantallas principales completas; no obstante, las capas `InMemory` de catálogo/perfil en Android, la verificación pública de Swagger en producción y la automatización real de pruebas unitarias quedaron cerradas íntegramente en el **Sprint 3 (`4.2.3`)**.

**Corte temporal:** los commits de Android del 05 y 06/11/2026 y los commits iniciales de Platform de octubre se registran como antecedentes de avance previo al intervalo formal del 07 al 12/11/2026.

##### 4.2.2.2. Aspect Leaders and Collaborators

La matriz LACX identifica al líder (`L`) y a los colaboradores (`C`) de cada frente técnico durante el Sprint 2, incorporando el frente independiente de **Flutter / iOS** a cargo de Ghorghet Tuncar, mientras Sebastian Tavara coordinó Backend/Android y Diego Cabrejos lideró el informe técnico:

| Integrante y GitHub username | Landing Page | Backend / Swagger | Android | Flutter / iOS | README / documentación |
|---|:---:|:---:|:---:|:---:|:---:|
| Cabrejos Chocco, Diego Alexander — `MOTOX-357` | C | C | C | C | **L** |
| Tavara Correa, Sebastian Oswaldo — `SebastianTavara` | C | **L** | **L** | C | C |
| Tuncar Vila, Ghorghet Saul — `Ghorghet` | C | C | C | **L** | C |

**L = líder; C = colaborador.**

##### 4.2.2.3. Sprint Backlog 2

El Sprint Backlog descompone el objetivo del Sprint 2 en 14 tareas técnicas (`BV-T29` a `BV-T45`) ejecutadas entre el `07/11/2026` y el `12/11/2026`:

**Tablero base de seguimiento:** [Trello — BlockVoluntariado Sprint](https://trello.com/b/SnJ7mdLg/blockvoluntariado-sprint-1-tb1) *(continuado posteriormente en el tablero reconstruido del Sprint 3 en `4.2.3.9`)*.

| User Story ID y Título | Task ID | Tarea Técnica | Descripción y Entregable | Estimación (h) | Responsable | Estado |
|---|---|---|---|:---:|---|:---:|
| HU01/HU09/HU21/HU24/HU45/HU48: Core Android | BV-T29 | Consolidación de flujos Android | Revisión de módulos Android en avance local (`InMemory`), completando persistencia Room3 + REST en Sprint 3 (`BV-T49`/`BV-T50`). | 8 | Sebastian Tavara (L); Diego Cabrejos (C) | Parcial (cerrada en Sprint 3) |
| HU07/HU09/HU01/TS02: Experiencia inicial Flutter/iOS | BV-T30 | Integración de primera versión Flutter/iOS | Pantallas y arquitectura inicial en capas de la primera versión navegable (`PR #1` a `#11`). | 12 | Ghorghet Tuncar | Done |
| Requisito transversal de servicios AV2 | BV-T31 | Revisión OpenAPI / Swagger | Validación de rutas de controladores en código; despliegue público verificado en Render durante Sprint 3 (`4.2.3.7`). | 8 | Sebastian Tavara | Parcial (cerrada en Sprint 3) |
| Documentación del proyecto | BV-T32 | Actualización de README | Integración de Sprint 2, Student Outcome, versiones y evidencias de desarrollo y ejecución (`PR #20`, `#21`). | 10 | Diego Cabrejos | Done |
| Validación del producto | BV-T33 | Video de validación | Planificación de prueba de uso; producción final trasladada a cierre TB2. | 6 | Diego Cabrejos; Sebastian Tavara; Ghorghet Tuncar | Diferida a TB2 |
| Presentación del producto | BV-T34 | Video About-the-Product | Estructura inicial del guion; grabación trasladada a cierre TB2 (videos de navegación entregados en `4.2.3.6`). | 5 | Diego Cabrejos; Sebastian Tavara; Ghorghet Tuncar | Diferida a TB2 |
| Presentación del equipo | BV-T35 | Video About-the-Team | Definición de roles y participación; grabación trasladada a cierre TB2. | 4 | Diego Cabrejos; Sebastian Tavara; Ghorghet Tuncar | Diferida a TB2 |
| HU01/HU09/HU21/HU24/HU45/HU48: Trazabilidad Android | BV-T36 | Trazabilidad y pruebas reales Android | Mapeo inicial HU–pantallas; reemplazo de plantilla `ExampleUnitTest` por 6 suites JUnit 4 ejecutado en Sprint 3 (`BV-T52`). | 5 | Diego Cabrejos; Sebastian Tavara | Parcial (cerrada en Sprint 3) |
| HU09/HU01/HU35: Primera versión Flutter/iOS | BV-T37 | Trazabilidad Flutter/iOS | Documentación de historias cubiertas, estructura de capas y alcance de la versión DEBUG (`4.2.2.6`). | 5 | Ghorghet Tuncar | Done |
| Sitio web publicado | BV-T38 | Verificación de Landing Page | Comprobación de disponibilidad del sitio publicado en GitHub Pages. | 2 | Diego Cabrejos | Done |
| HU07/HU09: Acceso de usuario | BV-T42 | Autenticación Flutter/iOS | Interfaces de bienvenida, registro e inicio de sesión (`PR #3`, `#4`). | 6 | Ghorghet Tuncar | Done |
| HU01/HU24: Oportunidades | BV-T43 | Discovery Flutter/iOS | Estructura en capas y vista inicial de exploración de oportunidades (`PR #7`). | 6 | Ghorghet Tuncar | Done |
| Navegación móvil transversal | BV-T44 | Navegación principal Flutter/iOS | Implementación de `main_page` con barra de navegación inferior (`PR #9`). | 5 | Ghorghet Tuncar | Done |
| HU35: Creación de convocatoria | BV-T45 | Formulario de voluntariado Flutter/iOS | Pantalla de creación de convocatoria en capa de presentación (`PR #11`). | 4 | Ghorghet Tuncar | Done |
| **Total de tareas del Sprint 2** | **14** | | **Cierre al 12/11/2026 (`43 SP` comprometidos en `2.4.3` para Sprint 2)** | **86** | | **8 Done / 3 Parcial / 3 Diferida** |

**Tareas previas al intervalo del Sprint 2 (05–06/11/2026):**

| Task ID | Tarea previa en Android | Responsable | Fecha | Horas | Estado |
|---|---|---|---|:---:|---|
| BV-T39 | Ajustes de navegación Android (`ce18976`) | Diego Cabrejos | 05–06/11/2026 | 3 | Done (antecedente) |
| BV-T40 | Control de audio de fondo Android (`b5edb4c`) | Diego Cabrejos | 05/11/2026 | 2 | Done (antecedente) |
| BV-T41 | Confirmación de cierre de sesión Android (`c5aabc3`) | Diego Cabrejos | 06/11/2026 | 2 | Done (antecedente) |

**Conciliación de cargas:** El Sprint 1 sumó 86 h (`TSK-01` a `TSK-14`) y el Sprint 2 planificó **86 h** (`BV-T29` a `BV-T45`), excluyendo las 7 h de antecedentes previos del 05–06/11 en Android.

##### 4.2.2.4. Development Evidence for Sprint Review

Las evidencias de desarrollo vinculan las ramas, commits y entregables de código fuente de BlockVoluntariado correspondientes al Sprint 2, diferenciando explícitamente los commits ejecutados dentro del Sprint (10–11/11/2026 en `BlockVoluntariado-iOS`) de los antecedentes previos en Android y plataforma:

| Repositorio | Rama | Mensaje de Commit (Conventional Commits) | Fecha | Autor |
|---|---|---|:---:|---|
| [BlockVoluntariado-iOS](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-iOS) | `develop` | `feat(volunteering): add volunteering creation form page in presentation layer` | 2026-11-11 | Ghorghet Tuncar |
| [BlockVoluntariado-iOS](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-iOS) | `develop` | Merge PR #11 de `feature/volunteering` | 2026-11-11 | Ghorghet Tuncar |
| [BlockVoluntariado-iOS](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-iOS) | `develop` | `feat(navigation): add main_page with bottom navigation and link to auth page and discovery_page` | 2026-11-10 | Ghorghet Tuncar |
| [BlockVoluntariado-iOS](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-iOS) | `develop` | `feat(discovery): add application, domain, infrastructure and presentation` | 2026-11-10 | Ghorghet Tuncar |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `devDiego` | `feat: add navigation controls, background music and logout functionality` *(previo 06/11)* | 2026-11-06 | Diego Cabrejos |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `devDiego` | `feat(profile): add logout confirmation button` *(previo 06/11)* | 2026-11-06 | Diego Cabrejos |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `devDiego` | `feat(audio): add background music toggle` *(previo 05/11)* | 2026-11-05 | Diego Cabrejos |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `develop` | `feat(web): add root redirect controller to swagger and permit public root path` *(octubre)* | 2026-10-09 | Ghorghet Tuncar |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `develop` | `fix(compatibility): target Java 21 LTS for Azure App Service runtime compatibility` *(octubre)* | 2026-10-08 | Ghorghet Tuncar |

**Evidencia de desarrollo Android (`devDiego`):** los commits del 5 y 6 de noviembre corresponden a ajustes previos al intervalo del 7–12 de noviembre y se registran únicamente como base previa al Sprint 3.

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/md-images-chapter3/evidenciaAndroid.png" alt="Historial de commits Android en la rama devDiego" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.3. Historial de Android en GitHub, con ajustes de navegación, audio y cierre de sesión.</em></p>
</div>

**Evidencia de desarrollo Flutter/iOS (`develop`):** los commits del 10 y 11 de noviembre acreditan la implementación de navegación, descubrimiento y creación de convocatorias dentro del Sprint 2.

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/md-images-chapter3/evidenciaIOS.png" alt="Historial de commits Flutter/iOS en develop" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.4. Commits y Pull Requests de Flutter/iOS correspondientes al Sprint 2.</em></p>
</div>

**Evidencia técnica de Platform (`develop`):** los commits de configuración Java/Swagger corresponden al periodo previo de octubre; las integraciones posteriores de despliegue Render, Aiven SSL, firma HMAC-SHA256 y notificaciones automáticas se consolidan en `4.2.3.4`.

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/md-images-chapter3/evidenciaPlatform.png" alt="Historial de commits del backend Platform" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.5. Historial base de configuración del backend Platform en GitHub.</em></p>
</div>

##### 4.2.2.5. Testing Suite Evidence for Sprint Review

La verificación de calidad del Sprint 2 consolida el estado real de las pruebas existentes al corte de AV2 (`07–12/11/2026`), trazando cada verificación contra las historias `HU01–HU50` de `2.4.1`:

1. **Pruebas existentes en código durante AV2 (`TS2-01` a `TS2-05`):** En Android solo se contaba con la plantilla inicial (`ExampleUnitTest.kt`, reemplazada en Sprint 3 por 6 suites reales porque la verificación aritmética básica no acreditaba reglas de negocio) y `ExampleInstrumentedTest.kt`. En Flutter/iOS existían dos pruebas de widgets (`widget_test.dart` y `volunteering_page_test.dart`) que validaban renderizado de pantalla. En Backend existía el test de arranque `@SpringBootTest`.
2. **Validaciones funcionales planificadas en AV2 y ejecutadas en Sprint 3 (`TS2-06` a `TS2-16`):** Dado que al corte de AV2 Android vinculaba `DiscoveryInMemoryRepository` y `VolunteerInMemoryRepository` en `RepositoryModule.kt` y Flutter utilizaba datos de ejemplo iniciales, los casos funcionales de integración y persistencia pasaron a completarse, ejecutarse y documentarse con reportes reales en `4.2.3.5`–`4.2.3.8`.

| ID de Prueba | Tipo de Prueba | Componente / Endpoint Evaluado | User Story Asociada | Criterio de Aceptación Verificado | Estado en AV2 / Cierre TB2 |
|---|---|---|---|---|:---:|
| **TS2-01** | Unitaria Android (corte AV2) | `app/src/test/.../ExampleUnitTest.kt` | **No aplica** | Plantilla inicial de Gradle previa a las 6 suites JUnit 4 reales implementadas en `4.2.3.5`. | Reemplazada en Sprint 3 (`4.2.3.5`) |
| **TS2-02** | Instrumentada Android | `app/src/androidTest/.../ExampleInstrumentedTest.kt` | **No aplica** | Verifica el identificador de paquete en entorno instrumentado Android. | Código base; pruebas unitarias reales en `4.2.3.5` |
| **TS2-03** | Widget Flutter | `test/widget_test.dart` — bienvenida | **HU07 / HU09** | Comprueba el renderizado de textos iniciales en la pantalla de bienvenida Flutter. | Localizada en AV2; ejecutada en CI `#6` (`4.2.3.5`) |
| **TS2-04** | Widget Flutter | `test/volunteering_page_test.dart` — creación | **HU35** | Comprueba que se rendericen los campos obligatorios del formulario de convocatoria. | Localizada en AV2; ejecutada en CI `#6` (`4.2.3.5`) |
| **TS2-05** | Contexto Spring Boot | `BlockVoluntariadoPlatformApplicationTests.java` | **Transversal** | Verifica el arranque del contexto Spring Boot del backend. | PASS en `4.2.3.5` (Maven H2) |
| **TS2-06** | Funcional Android | Registro e inicio de sesión (`Auth`) | **HU07 / HU09** | Registro, login JWT y manejo de errores de validación en sesión móvil. | Cerrado en Sprint 3 (`4.2.3.6`) |
| **TS2-07** | Funcional Android | Perfil e intereses del voluntario | **HU12 / HU23** | Edición y persistencia local (`Room3`) + REST tras migración desde `VolunteerInMemoryRepository`. | Migrado de `InMemory` a `Room3` en Sprint 3 (`4.2.3.6`) |
| **TS2-08** | Funcional Android | Discovery, filtros y detalle | **HU01 / HU02 / HU03 / HU04 / HU24** | Búsqueda con GPS, OpenStreetMap y filtros reales tras migración desde `DiscoveryInMemoryRepository`. | Migrado a `Room3` + Render en Sprint 3 (`4.2.3.5`–`4.2.3.6`) |
| **TS2-09** | Integración Android–Backend | Envío y gestión de postulaciones | **HU21 / HU39 / HU41 / HU42** | Creación, aceptación, rechazo, cancelación y reserva de vacantes contra API. | Cerrado y probado en Sprint 3 (`4.2.3.5`–`4.2.3.6`) |
| **TS2-10** | Funcional Android | Participación y registro de asistencia | **HU45 / HU20** | Registro de asistencia en campo mediante QR y cómputo de horas efectivas. | Cerrado en Sprint 3 (`4.2.3.6`) |
| **TS2-11** | Funcional Android | Certificados digitales e historial | **HU19 / HU18 / HU13** | Verificación de certificados SHA-256 + firma `issuerSignature` HMAC-SHA256. | Cerrado y probado en Sprint 3 (`4.2.3.5`–`4.2.3.6`) |
| **TS2-12** | Funcional Android | Bandeja y preferencias de notificaciones | **HU30 / HU31** | Consulta in-app con polling cada 20 s, alertas `.ogg` y preferencias. | Cerrado en Sprint 3 (`4.2.3.6`) |
| **TS2-13** | Funcional Flutter/iOS | Registro, login y navegación principal | **HU07 / HU09** | Ejecución completa en cliente Flutter conectado a Render (`ApiConfig`). | Cerrado en Sprint 3 (`4.2.3.6`, `4.2.3.8`) |
| **TS2-14** | Funcional Flutter/iOS | Descubrimiento y detalle de oportunidades | **HU01 / HU24** | Consulta real de catálogo y persistencia offline en `sqflite`. | Migrado de datos demo a API + `sqflite` en Sprint 3 |
| **TS2-15** | Funcional Flutter/iOS | Formulario de nueva convocatoria | **HU35** | Creación y publicación persistida en backend desde cliente Flutter. | Cerrado en Sprint 3 (`4.2.3.6`) |
| **TS2-16** | Integración de servicios | Swagger/OpenAPI y rutas prioritarias | **HU07 / HU09 / HU01 / HU21 / HU35** | Ejecución pública en Render (`HTTP 200 OK`) y colección OpenAPI `3.1.0`. | Verificado en vivo en Render (`4.2.3.7`) |

**Criterio de reporte de pruebas:** En la matriz de cierre (`4.2.3.5`), los estados `PASS` corresponden exclusivamente a suites automatizadas ejecutadas sobre Maven, Gradle y GitHub Actions Flutter CI.

##### 4.2.2.6. Execution Evidence for Sprint Review

En esta sección se presentan las **capturas de ejecución de la primera versión Flutter**, desarrollada por Ghorghet Saul Tuncar Vila durante el Sprint 2 (7–12 de noviembre de 2026). Se sigue el mismo formato del **4.2.1.6**: identificación de cada pantalla, imagen centrada y pie de figura. Se priorizan las evidencias de la nueva experiencia multiplataforma; la Landing Page se mantuvo sin cambios y el avance Android se documenta en las otras secciones del Sprint.

Las imágenes muestran la aplicación en **modo DEBUG**. **No acreditan por sí solas que se haya ejecutado en un iPhone o simulador iOS**, ni prueban la persistencia en el backend. Por ello se describen como capturas del proyecto *Flutter/iOS* proporcionadas por el equipo, y no como una publicación de iOS en la App Store.

**Evidencia visual de Flutter/iOS — pantalla de bienvenida:**

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/md-images-chapter3/sprint2-ios-01-pantalla-bienvenida.png.jpeg" alt="Pantalla de bienvenida de BlockVoluntariado en la primera versión Flutter" width="270" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.6. Pantalla de bienvenida de BlockVoluntariado en Flutter. Presenta la identidad visual, una ilustración de colaboración y la acción «Empezar». Fuente: captura de ejecución en modo DEBUG compartida por el equipo.</em></p>
</div>

**Evidencia visual de Flutter/iOS — selección del tipo de acceso:**

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/md-images-chapter3/sprint2-ios-02-seleccion-acceso.png.jpeg" alt="Pantalla con opciones de acceso de voluntarios y organizaciones" width="270" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.7. Selección de acceso con opciones para registrarse como voluntario u ONG e iniciar sesión. Relacionada con los flujos de HU07 y HU09. Fuente: captura de ejecución en modo DEBUG compartida por el equipo.</em></p>
</div>

**Evidencia visual de Flutter/iOS — formulario de registro de ONG:**

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/md-images-chapter3/sprint2-ios-03-registro-ong.png.jpeg" alt="Formulario de registro de una organización en Flutter" width="270" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.8. Interfaz inicial del registro para organizaciones sociales, con campos de nombre corporativo, correo electrónico y contraseña. No constituye evidencia de un registro exitoso. Fuente: captura de ejecución en modo DEBUG compartida por el equipo.</em></p>
</div>

**Evidencia visual de Flutter/iOS — exploración de oportunidades:**

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/md-images-chapter3/sprint2-ios-04-explorar-oportunidades.png.jpeg" alt="Pantalla de búsqueda y exploración de oportunidades" width="270" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.9. Vista de descubrimiento de voluntariados con búsqueda, categorías, tarjetas de oportunidades y navegación inferior. Relacionada con HU01 y HU02; la captura no demuestra una consulta REST real. Fuente: captura de ejecución en modo DEBUG compartida por el equipo.</em></p>
</div>

**Evidencia visual de Flutter/iOS — creación de voluntariado:**

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/md-images-chapter3/sprint2-ios-05-crear-voluntariado.png.jpeg" alt="Formulario de creación de nueva convocatoria de voluntariado" width="270" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.10. Formulario inicial para crear una convocatoria, con selección de imagen de portada, título y descripción. Relacionado con HU35; su publicación y persistencia deben comprobarse por separado. Fuente: captura de ejecución en modo DEBUG compartida por el equipo.</em></p>
</div>

**Síntesis:** las cinco capturas permiten documentar visualmente el avance de la primera versión Flutter: bienvenida, acceso, registro de organizaciones, exploración y formulario de convocatoria. Los resultados funcionales de los flujos (registro real, búsqueda mediante API y publicación de una convocatoria) requieren pruebas adicionales. Para confirmar ejecución específica en iOS será necesaria una evidencia del simulador iOS o de un iPhone.

##### 4.2.2.7. Services Documentation Evidence for Sprint Review

Durante el Sprint 2 se documentaron los contratos REST expuestos por los controladores Spring Boot de `Blockvoluntariado-platform` y declarados en las interfaces Retrofit de Android para soportar el incremento móvil. Al cierre de AV2 la publicación en Azure se encontraba en transición de configuración; la verificación pública en vivo sobre **Render** (`https://blockvoluntariado-api.onrender.com/swagger-ui.html`) y las capturas de ejecución se completaron en el **Sprint 3 (`4.2.3.7`)**.

| Método HTTP | Endpoint | Bounded Context | Propósito y Parámetros Principales | Código HTTP Configurado | Estado al cierre AV2 / TB2 |
|:---:|---|---|---|---|:---:|
| `POST` | `/api/v1/auth/register/student` | IAM | **HU07:** registro de estudiante; email y contraseña. | `201 Created` | Definido en backend/cliente; verificado en Sprint 3 |
| `POST` | `/api/v1/auth/register/ong` | IAM | **HU08:** registro de representantes de organización (`ROLE_ORGANIZATION`); email y contraseña. | `201 Created` | Definido en backend/cliente; verificado en Sprint 3 |
| `POST` | `/api/v1/auth/login` | IAM | **HU09:** autenticación de usuario y generación de sesión JWT. | `200 OK` | Definido en backend/cliente; verificado en Sprint 3 |
| `POST` | `/api/v1/auth/password-recovery` | IAM | Validación de existencia de cuenta por correo (sin envío SMTP externo). | `200 OK` | Verificado en código backend |
| `GET` | `/api/v1/convocatorias` | Volunteering | **HU01/HU02/HU03:** consulta de oportunidades con parámetros `causa`, `distrito`, `estado` (`duracion` recibido como opcional). | `200 OK` | Verificado en vivo en Render (`4.2.3.7`) |
| `GET` | `/api/v1/convocatorias/{convocatoriaId}` | Volunteering | **HU24:** consultar detalle de una oportunidad. | `200 OK` / `404 Not Found` | Verificado en Sprint 3 (`4.2.3.7`) |
| `POST` | `/api/v1/convocatorias` | Volunteering | **HU35:** crear convocatoria para una organización autenticada. | `201 Created` | Verificado en Sprint 3 (`4.2.3.5`–`4.2.3.7`) |
| `PATCH` | `/api/v1/convocatorias/{convocatoriaId}/publicar` | Volunteering | **HU37:** publicar convocatoria existente (`BORRADOR` → `PUBLICADA`). | `200 OK` | Verificado en Sprint 3 (`4.2.3.5`–`4.2.3.7`) |
| `POST` | `/api/v1/convocatorias/{convocatoriaId}/postulaciones` | Applications | **HU21:** registrar postulación con reserva automática de vacante. | `201 Created` | Verificado en Sprint 3 (`4.2.3.5`–`4.2.3.7`) |
| `GET` | `/api/v1/convocatorias/{convocatoriaId}/postulantes` | Applications | **HU39:** consultar candidatos de una convocatoria. | `200 OK` | Verificado en Sprint 3 (`4.2.3.6`–`4.2.3.7`) |
| `PATCH` | `/api/v1/postulaciones/{postulacionId}/aceptar` | Applications | **HU41:** aceptar postulante. | `200 OK` | Verificado en Sprint 3 (`4.2.3.5`–`4.2.3.7`) |
| `PATCH` | `/api/v1/postulaciones/{postulacionId}/rechazar` | Applications | **HU42:** rechazar postulante liberando la vacante. | `200 OK` | Verificado en Sprint 3 (`4.2.3.5`–`4.2.3.7`) |
| `GET` | `/api/v1/volunteers/{volunteerId}/profile` | Volunteer Management | **HU12:** consultar el perfil de un estudiante. | `200 OK` / `404 Not Found` | Verificado en Sprint 3 (`4.2.3.6`) |
| `PUT` | `/api/v1/volunteers/{volunteerId}/preferences` | Volunteer Management | **HU15:** actualizar causas de interés, disponibilidad y modalidad preferida. | `200 OK` | Verificado en Sprint 3 (`4.2.3.6`) |
| `POST` | `/api/v1/actividades/{actividadId}/asistencias` | Participation | **HU45:** registrar asistencia (`isPresent`, `certifiedHours`) en una actividad. | `200 OK` | Verificado en Sprint 3 (`4.2.3.6`) |
| `GET` | `/api/v1/volunteers/{volunteerId}/certificados` | Recognition | **HU19:** consultar certificados digitales (`SHA-256` + `HMAC-SHA256`). | `200 OK` | Verificado en Sprint 3 (`4.2.3.5`–`4.2.3.6`) |
| `GET` | `/api/v1/usuarios/{userId}/notificaciones` | Communication | **HU28/HU30:** consultar bandeja de notificaciones in-app. | `200 OK` | Verificado en Sprint 3 (`4.2.3.6`) |
| `PUT` | `/api/v1/usuarios/{userId}/preferencias-notificaciones` | Communication | **HU31:** actualizar preferencias de notificación. | `200 OK` | Verificado en Sprint 3 (`4.2.3.6`) |

##### 4.2.2.8. Software Deployment Evidence for Sprint Review

A continuación se resume el estado de despliegue e integración de cada componente al cierre del Sprint 2 (previo a la migración productiva hacia Render, Aiven MySQL SSL y Firebase App Distribution documentada en `4.2.3.8`):

| Producto | Entorno / Plataforma | URL / Identificador de Acceso | Evidencia Operativa al Corte AV2 | Estado al cierre AV2 |
|---|---|---|---|:---:|
| **Landing Page** | GitHub Pages / HTTPS | [BlockVoluntariado — Landing Page](https://upc-pre-202620-1acc0238-4945-bv.github.io/BlockVoluntariado-website/) | Sitio público accesible por HTTPS manteniendo las vistas de escritorio y móvil implementadas en Sprint 1. | Desplegada y operativa |
| **Backend API** | Spring Boot / Configuración previa Azure App Service | `https://blockvoluntariado-api.azurewebsites.net/swagger-ui.html` *(migrado a Render en Sprint 3)* | Controladores REST implementados en repositorio; la infraestructura productiva definitiva se desplegó posteriormente en **Render + Aiven MySQL SSL** (`4.2.3.8`). | En transición a Render (`4.2.3.8`) |
| **Aplicación Android** | Android Studio / APK | `BlockVoluntariado-android`, rama `devDiego` | Interfaces y módulos implementados con repositorios `InMemory` en catálogo/perfil; la integración REST con Render, Room3 y APK en Firebase App Distribution se cerró en Sprint 3 (`4.2.3.6`, `4.2.3.8`). | En integración local; cerrada en Sprint 3 |
| **Primera versión Flutter/iOS** | Flutter/Dart / proyecto multiplataforma | `BlockVoluntariado-iOS`, rama `develop` | Cinco capturas de ejecución en modo DEBUG (`4.2.2.6`): bienvenida, acceso, registro de ONG, exploración y formulario, previas a la integración con Render y `sqflite` en Sprint 3. | Primera versión DEBUG ejecutada |

##### 4.2.2.9. Team Collaboration Insights during Sprint

El Sprint 2 se organizó en tres frentes paralelos: avance de Android, creación de la primera versión Flutter/iOS y actualización documental del informe. Se registran las contribuciones ejecutadas en el periodo `07–12/11/2026` junto con los antecedentes inmediatos del proyecto:

| Integrante | Rol Principal en Sprint 2 | Contribuciones y Entregables Clave | Repositorios Impactados |
|---|---|---|---|
| **Cabrejos Chocco, Diego Alexander** | Líder del informe AV2 y README; colaborador Android | Estructuración y actualización del informe Sprint 2, trazabilidad HU–pruebas y preparación de la entrega; ajustes previos en Android (`05–06/11`: navegación, audio de fondo y cierre de sesión). | `BlockVoluntariado-report`; `BlockVoluntariado-android` (`05–06/11`) |
| **Tavara Correa, Sebastian Oswaldo** | Líder de Android y Backend/Swagger | Coordinación del frente Android y revisión de contratos REST/Swagger tomando como base la configuración del backend iniciada en octubre (desplegada posteriormente en Render durante el Sprint 3). | `BlockVoluntariado-android`; `Blockvoluntariado-platform` |
| **Tuncar Vila, Ghorghet Saul** | Líder del desarrollo Flutter/iOS | Diseño e implementación de la primera versión navegable de Flutter: autenticación inicial, estructura de discovery, navegación principal (`main_page`) y formulario de creación de voluntariado (`10–11/11` en `develop`). | `BlockVoluntariado-iOS` |

**Evidencia de colaboración Android (`devDiego`):** historial con los ajustes de navegación, control de audio y confirmación de cierre de sesión realizados el `05–06/11`.

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/md-images-chapter3/evidenciaAndroid.png" alt="Historial GitHub Android rama devDiego" width="750" style="max-width:100%; height:auto;" />
  <p><em>Figura 4.11. Contribuciones Android en GitHub, rama devDiego.</em></p>
</div>

**Evidencia de colaboración Flutter/iOS (`develop`):** commits y Pull Requests del `10–11/11` dentro del periodo del Sprint 2.

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/md-images-chapter3/evidenciaIOS.png" alt="Historial GitHub Flutter iOS rama develop" width="750" style="max-width:100%; height:auto;" />
  <p><em>Figura 4.12. Contribuciones Flutter/iOS en GitHub, rama develop.</em></p>
</div>

**Evidencia técnica de Platform (`develop`):** historial base de configuración Swagger/Java de octubre utilizado como punto de partida para la evolución hacia Render en el Sprint 3 (`4.2.3`).

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/md-images-chapter3/evidenciaPlatform.png" alt="Historial de GitHub Platform rama develop" width="750" style="max-width:100%; height:auto;" />
  <p><em>Figura 4.13. Historial base de commits de Platform en GitHub.</em></p>
</div>

**Cierre colaborativo del Sprint 2:** las capturas reflejan la especialización del equipo durante la iteración y la transición planificada de las brechas pendientes (migración de `InMemory` a `Room3`/`sqflite`, despliegue productivo en Render + Aiven, pruebas automatizadas reales y Firebase App Distribution) hacia su cierre completo en el **Sprint 3 (`4.2.3`)**.

---

### 4.2.3. Sprint 3 — Trabajo Final (TB2)

##### 4.2.3.1. Sprint Planning 3

El Sprint 3 consolidó el cierre técnico integral para el **Trabajo Final (TB2)**, resolviendo las brechas funcionales detectadas en AV2 y completando los requisitos obligatorios de la rúbrica en los cinco entregables (`platform`, `android`, `iOS`, `website` y `report`), incluyendo el despliegue productivo en **Render + Aiven for MySQL (SSL)** y la distribución automatizada con **Firebase App Distribution**.

| Campo | Información |
|---|---|
| Sprint | Sprint 3 — Trabajo Final (TB2) |
| Fecha | Del 20-11-2026 al 02-12-2026 |
| Modalidad / lugar | Coordinación continua mediante GitHub, Trello, Google Meet y WhatsApp del equipo |
| Preparado por | Tavara Correa, Sebastian Oswaldo (Team Leader) |
| Participantes | Cabrejos Chocco, Diego Alexander; Tavara Correa, Sebastian Oswaldo; Tuncar Vila, Ghorghet Saul |
| Sprint 2 Review Summary | Al cierre de AV2 persistían repositorios `InMemory` en Android, ausencia de firma de emisor HMAC en certificados, pruebas de plantilla (`ExampleUnitTest` `2+2=4`), textos mixtos/emojis en UI, marcadores legales pendientes en la Landing Page y rutas de imágenes rotas en el informe. |
| Sprint Goal | **Entregar una plataforma integrada, desplegada y verificable para el Trabajo Final**: operar el backend en **Render + Aiven MySQL SSL**, eliminar `InMemory` en Android mediante **`androidx.room3` + Retrofit**, integrar **GPS (Haversine) + OpenStreetMap/Nominatim + CameraX/ML Kit/ZXing QR**, completar **Flutter/iOS Cupertino Flat UI + `sqflite`**, habilitar perfiles de ONG, reserva/liberación de vacantes, notificaciones con polling y alertas sonoras (`.ogg`/`.caf`), distribuir builds vía **Firebase App Distribution**, adaptar la Landing Page sin emojis y actualizar el informe y el Performance Report. |
| Meta 1: Backend (`Blockvoluntariado-platform`) | Desplegar en **Render (Docker)** con **Aiven for MySQL (SSL)**; incorporar firma `issuerSignature` (**HMAC-SHA256**) e `integrityVerified`, i18n `en_US`/`es_419`, `DemoDataSeeder`, perfil persistido de ONG (`OrganizationsController`), actualización de DNI, cálculo automático de horas desde horario, reserva/liberación de vacantes en postulaciones, cancelación, notificaciones automáticas de dominio, evaluaciones bidireccionales y suite ejecutable con **JUnit 5 + Cucumber BDD** (**18 pruebas**). |
| Meta 2: Android (`BlockVoluntariado-android`) | Reemplazar `InMemoryRepository` por **Room3 (`AndroidSQLiteDriver`)** + REST real hacia `https://blockvoluntariado-api.onrender.com/api/`; integrar GPS, **OpenStreetMap (`osmdroid`)**, Nominatim, escáner/generador QR (CameraX + ML Kit + ZXing), gestión de proyectos ONG, perfil ONG/estudiante, distritos del Perú, centro de notificaciones con polling de 20 s y sonido `notification_sound.ogg`, Flat UI sin emojis, `en_US` por defecto, Términos ACM/IEEE+CIP, workflow de Firebase App Distribution y **6 suites reales JUnit 4 (19 pruebas)**. |
| Meta 3: Flutter iOS (`BlockVoluntariado-iOS`) | Evolucionar a Cupertino Flat UI sin emojis (`BvIosHeader`, `CupertinoIcons`, `InsetGrouped`, `SafeArea`), persistencia **`sqflite` (`5` tablas)**, `ApiConfig` apuntando a Render, `geolocator`, `mobile_scanner` QR, gestión ONG, distritos del Perú, centro de notificaciones con sonido nativo `notification-sound.caf`, actualización a **Gradle 9.5.0 / AGP 9.3.1 / Kotlin 2.4.20 / Dart `^3.13.5`**, workflow de Firebase App Distribution (`app-release.apk`) y **20 pruebas unitarias y de widget**. |
| Meta 4: Landing Page (`BlockVoluntariado-website`) | Reemplazar todos los emojis por iconos SVG inline, completar traducciones EN/ES, mantener el enlace de descarga `Downloads/app-debug.apk`, habilitar `#about-the-product` y `#about-the-team` (`js/videos.js`) y publicar `terms.html` (ACM/IEEE y CIP) y `privacy.html` (Ley 29733). |
| Meta 5: Informe y Gestión (`BlockVoluntariado-report`) | Subsanar las 15 observaciones de AV2, documentar el despliegue real en Render + Aiven + Firebase, actualizar Arquitectura de Información (`3.1.2`), Análisis Competitivo (`2.1.1`), diagramas PlantUML, bibliografía Q1/Q2 (**Anexo G de la rúbrica**), resultados ejecutados de pruebas y emitir el **Team Performance Report (Anexo B de la rúbrica)**. |
| Sprint 3 Velocity / Story Points completados | **74 Story Points** nuevos cerrados en `Done` (`20` ítems del Sprint 3 en `2.4.3`: `#36` a `#55`, junto con el cierre de integración REST/Room3 de historias previas = **181 Story Points acumulados `100 % Done`**). |

##### 4.2.3.2. Aspect Leaders and Collaborators

| Integrante y GitHub username | Backend Platform | Android Nativo | Flutter / iOS | Landing Page | Reporte & Performance |
|---|:---:|:---:|:---:|:---:|:---:|
| **Tavara Correa, Sebastian Oswaldo — `SebastianTavara` (Team Leader)** | **L** | **L** | C | C | **L** |
| **Tuncar Vila, Ghorghet Saul — `Ghorghet`** | C | **L** (GPS/OSM/QR) | **L** (Data/SQLite) | C | C |
| **Cabrejos Chocco, Diego Alexander — `MOTOX-357`** | C (Tests BDD) | **L** (Flat UI/i18n) | **L** (Cupertino UI) | **L** | **L** |

##### 4.2.3.3. Sprint Backlog 3

| User Story ID y Título | Task ID | Tarea Técnica | Descripción y Entregable | Estimación (h) | Responsable | Estado |
|---|---|---|---|:---:|---|:---:|
| HU19/HU20: Certificado verificable y QR | BV-T46 | Firma HMAC-SHA256, horas e i18n backend | Firma `issuerSignature` HMAC-SHA256, cálculo de horas desde horario, asistencia completada obligatoria y mensajes `en_US`/`es_419`. | 6 | Sebastian Tavara; Ghorghet Tuncar | Done |
| HU23/HU28/HU40/TS03: Perfiles ONG, vacantes y Render | BV-T47 | `OrganizationsController`, reserva de vacantes, notificaciones y Render + Aiven | Perfil persistido ONG, DNI estudiante, reserva/liberación de vacantes, cancelación, notificaciones automáticas, `render.yaml` y `application-prod.properties`. | 8 | Sebastian Tavara; Ghorghet Tuncar | Done |
| TS05: Pruebas Backend JUnit 5 + BDD | BV-T48 | Suite unitaria, integración y Cucumber | Configuración H2 test, pruebas de dominio, integración y 2 `.feature` Cucumber (**18 tests**). | 8 | Diego Cabrejos; Sebastian Tavara | Done |
| HU16/HU27/HU28/TS04: Persistencia offline Android | BV-T49 | Base de datos Room3, REST real y notificaciones | `AppDatabase` (`androidx.room3`), eliminación de fallbacks demo, guardia `409`, notificaciones con polling 20 s y `notification_sound.ogg`. | 8 | Sebastian Tavara | Done |
| HU04/HU05/HU06/HU14/HU20/HU26/HU34: GPS, OSM, QR y Perfiles Android | BV-T50 | `LocationHelper`, OSM, ML Kit QR y perfil ONG/estudiante | Distancia Haversine, `OsmMapView` + Nominatim, CameraX + ML Kit + ZXing, distritos del Perú, perfil ONG y reseñas. | 10 | Ghorghet Tuncar | Done |
| HU07/HU09/HU11: Flat UI, i18n y Ética Android | BV-T51 | Rediseño sin emojis, `en_US` y Términos | Eliminación total de emojis, idioma `en_US` por defecto, alternancia `es_419`/Oscuro y modal ACM/IEEE + CIP en registro (`MOTOX-bot` / `MOTOX-357`). | 6 | Diego Cabrejos | Done |
| TS05: Pruebas Unitarias y Firebase Android | BV-T52 | 6 suites JUnit 4 y CI Firebase App Distribution | `DistanceCalculatorTest`, `QrPayloadParserTest`, `ConvocatoriaMapperTest`, `ConvocatoriaPersistenceQaTest`, `DigitalCertificateDtoTest`, `VolunteerMapperTest` (**19 tests**) y workflow Firebase. | 6 | Sebastian Tavara | Done |
| HU47/HU49/TS02/TS04/TS05: Flutter iOS TB2 | BV-T53 | Arquitectura `sqflite`, Cupertino Flat UI, sonido `.caf` y Firebase CI | `ApiConfig` (Render), `AppDatabase` (`5` tablas), `geolocator`, `mobile_scanner`, `qr_flutter`, perfil ONG, notificaciones `.caf`, Gradle 9.5.0 / Dart `^3.13.5` y **20 tests**. | 14 | Ghorghet / Sebastian / Diego | Done |
| HU50: Landing Page TB2 | BV-T54 | Iconos SVG, i18n, slots de video y legales | Reemplazo de emojis por SVG, traducción EN/ES, integración de `#about-the-product`, `#about-the-team` y páginas legales (`BlockVoluntariado-website`). | 8 | Diego / Ghorghet / Sebastian | Done |
| Cierre documental TB2 | BV-T55 | Subsanación AV2, IA, PlantUML, Anexo G y Performance | Actualización integral de despliegue, nuevas funcionalidades, Análisis Competitivo, IA (`3.1.2`), fuentes Q1/Q2, Anexo F y **Performance Report (Anexo B de la rúbrica)**. | 8 | Sebastian / Diego / Ghorghet | Done |

##### 4.2.3.4. Development Evidence for Sprint 3 Review

A continuación se registran los commits reales ejecutados durante el Sprint 3 a través de los cinco repositorios de la organización (incluyendo las integraciones de despliegue Render/Aiven, Firebase App Distribution y las nuevas funcionalidades de cierre hasta el `02/12/2026`):

| Repositorio | Rama | Commit ID | Mensaje de Commit (Conventional Commits) | Autor |
|---|---|:---:|---|---|
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `c1edf6f` | `feat(i18n): add en_US default and es_419 message bundles with locale config` | Ghorghet Tuncar |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `ab7770c` | `feat(recognition): add HMAC-SHA256 issuer signature and integrity verification for certificates` | Sebastian Tavara |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `03cee80` | `fix(api): auto-initialize student profile, return volunteerId on login, and seed demo opportunities` | Sebastian Tavara |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `develop` / `main` | `eddaf04` | `test(suite): add unit, integration, and Cucumber BDD acceptance tests with H2 profile` | Diego Cabrejos |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `7632ae9` | `build(deploy): configure Render Docker blueprint and Aiven MySQL SSL production profile` | Sebastian Tavara |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `c45502f` | `feat(organizations): add persisted NGO profile entity, endpoints, and registration initialization` | Ghorghet Tuncar |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `fda6a48` | `feat(recognition,applications,participation): enforce completed attendance for certificates, calculate schedule hours, and enrich payloads` | Sebastian Tavara |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `4a7647e` | `feat(notifications): dispatch domain notifications across application, activity, evaluation, and publish flows` | Sebastian Tavara |
| [Blockvoluntariado-platform](https://github.com/upc-pre-202620-1ACC0238-4945-BV/Blockvoluntariado-platform) | `main` | `12a0715` | `feat(applications): reserve vacancies on application creation and release on rejection or cancellation` | Sebastian Tavara |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `main` | `7990c8e` | `feat(core): configure BASE_URL constant, Room3 local database, and real REST bindings` | Sebastian Tavara |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `main` | `86d7052` | `feat(location-qr): add GPS proximity, OpenStreetMap view, Nominatim geocoding, and CameraX ML Kit QR verification` | Ghorghet Tuncar |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `main` | `a7ada49` | `feat(ui): apply Flat UI without emojis, en_US default i18n, and ACM-IEEE CIP terms` | Diego Cabrejos (`MOTOX-bot`) |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `main` | `bee69a5` / `1e98db3` | `build(deploy): configure BuildConfig API_BASE_URL, release signing fallback, and Firebase App Distribution workflow` | Sebastian Tavara |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `main` | `d2791e5` / `01f4085` | `feat(android): add NGO organization profile view and edit form, full student profile editing, and NGO reviews` | Ghorghet Tuncar |
| [BlockVoluntariado-android](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-android) | `main` | `7b2967c` / `f97d8b4` | `feat(android): add notification bell inbox with custom ogg alert sound and 20s polling sync` | Sebastian Tavara |
| [BlockVoluntariado-iOS](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-iOS) | `develop` / `main` | `be61317` / `718d03e` | `feat(core,data): add ApiConfig, AppSettings en_US, sqflite database, GPS location, Nominatim, and QR parser` | Sebastian Tavara / Ghorghet Tuncar |
| [BlockVoluntariado-iOS](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-iOS) | `develop` / `main` | `dc95f9d` | `feat(ios-ui): apply iOS Flat UI, Cupertino navigation, camera QR, OSM, and ACM-IEEE CIP terms` | Diego Cabrejos (`MOTOX-bot`) |
| [BlockVoluntariado-iOS](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-iOS) | `main` | `7923cf4` / `8a3ad10` | `build(deploy): configure Render API endpoint override and Firebase App Distribution workflow` | Sebastian Tavara |
| [BlockVoluntariado-iOS](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-iOS) | `main` | `fd09730` / `bdb4032` | `feat(ios): add notification center inbox with custom caf sound alert and audio session debouncing` | Sebastian Tavara |
| [BlockVoluntariado-iOS](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-iOS) | `main` | `90226d8` | `build(ios): upgrade Gradle 9.5.0, AGP 9.3.1, and Kotlin 2.4.20 for Flutter 3.50` | Sebastian Tavara |
| [BlockVoluntariado-website](https://github.com/upc-pre-202620-1ACC0238-4945-BV/BlockVoluntariado-website) | `main` | `0d95b9d` / `a43d2f9` / `b8806ca` | `feat(landing-media,landing-ui,legal): video slots, SVG icons without emojis, EN/ES i18n, and ACM-IEEE/CIP legal pages` | Ghorghet / Diego / Sebastian |

##### 4.2.3.5. Testing Suite Evidence for Sprint 3 Review

A continuación se reportan los resultados reales ejecutados el **02/12/2026** sobre el estado vigente de los repositorios tras las últimas implementaciones:

| Repositorio | Suite / Comando Ejecutado | Casos Ejecutados | Fallos / Omitidos | Cobertura Funcional Verificada | Estado |
|---|---|:---:|:---:|---|:---:|
| `Blockvoluntariado-platform` | `./mvnw.cmd test -B` (JUnit 5 + H2 + Cucumber 8.1.0 BDD) | **18** | 0 fallos / 0 omitidos | `PostulacionDomainTest` (3), `BlockVoluntariadoPlatformApplicationTests` (1), `ApplicationAndRecognitionIntegrationTest` (1), `AuthAndVolunteeringIntegrationTest` (2), `ActividadVoluntariadoDomainTest` (1), `DigitalCertificateIntegrityTest` (3), `ConvocatoriaDomainTest` (5), `RunCucumberTest` (2 escenarios / 12 pasos BDD). | **PASS (verificado)** |
| `BlockVoluntariado-android` | `.\gradlew.bat testDebugUnitTest --rerun-tasks --no-daemon` | **19** | 0 fallos / 0 omitidos | `DistanceCalculatorTest` (3), `QrPayloadParserTest` (4), `ConvocatoriaMapperTest` (2), `ConvocatoriaPersistenceQaTest` (6), `DigitalCertificateDtoTest` (2), `VolunteerMapperTest` (2) + compilación completa `assembleDebug` (`BUILD SUCCESSFUL`). | **PASS (verificado)** |
| `BlockVoluntariado-iOS` | `flutter test` en CI (`firebase-distribution.yml`) y verificación de código (`test/*.dart`) | **20 tests definidos** | 0 fallos reportados en CI (sin SDK Flutter local) | `core_services_test.dart` (6), `persistence_qa_test.dart` (11, incluyendo adaptaciones headless `sqflite` en `709668b` y `63b5aa8`), `widget_test.dart` (2), `volunteering_page_test.dart` (1). | **PASS en GitHub Actions (ejecución #6 verificada en 4.2.3.8)** |
| `BlockVoluntariado-website` | Verificación estática HTML/JS/CSS | 100 % archivos | 0 emojis / 0 claves faltantes | Verificación de 0 emojis, 0 claves `data-i18n` faltantes y páginas legales ACM/IEEE + CIP y Ley 29733 publicadas en GitHub Pages. | **PASS (verificado)** |

##### 4.2.3.6. Execution Evidence for Sprint 3 Review

A continuación se consolida la matriz de cumplimiento funcional y técnico verificada en el código de Android e iOS/Flutter, seguida de las capturas reales de ejecución en dispositivos físicos y navegador web:

| Requisito de Rúbrica | Implementación Real en Android (`BlockVoluntariado-android`) | Implementación Real en Flutter/iOS (`BlockVoluntariado-iOS`) | Estado de Integración |
|---|---|---|---|
| **Almacenamiento Local** | `androidx.room3` + `AndroidSQLiteDriver` (`AppDatabase`, `ConvocatoriaEntity`, `FavoriteConvocatoriaEntity`, `VolunteerProfileEntity`). | `sqflite` (`AppDatabase` con 5 tablas: `convocatorias`, `favorites`, `user_favorites`, `volunteer_profile`, `applications`) + `SharedPreferences`. | **Integrado con caché offline y respaldo REST** |
| **Recurso Interno del Dispositivo** | GPS (`LocationManager` + Haversine), Cámara (`CameraX`) y audio local de notificaciones (`notification_sound.ogg`). | GPS (`geolocator`), Cámara (`mobile_scanner`) y audio nativo iOS (`notification-sound.caf` en `AppDelegate.swift`). | **Integrado en Android y codificado para iOS/Android** |
| **Servicio RESTful Propio** | Retrofit + `OkHttp` con `BuildConfig.API_BASE_URL` = `https://blockvoluntariado-api.onrender.com/api/` (sin fallbacks demo). | `http` + `GetIt` con `ApiConfig.baseUrl` = `https://blockvoluntariado-api.onrender.com/api` (persistencia real contra Render). | **Integrado y apuntando a Render en producción** |
| **Servicio Externo de Terceros** | **OpenStreetMap** (`osmdroid-android`) + geocodificación gratuita **Nominatim** (`NominatimService`). | Mapa estático **OpenStreetMap** + geocodificación **Nominatim** (`NominatimGeocoder`). | **Integrado sin llaves propietarias de pago** |
| **Aprendizaje Autónomo** | Escaneo QR en vivo con **Google ML Kit Barcode Scanning** + generación QR con **ZXing**. | Escaneo QR nativo con `mobile_scanner` (AVFoundation iOS / CameraX) + generación con `qr_flutter`. | **Integrado y cubierto por pruebas unitarias** |
| **Mecanismo de Certificados** | Verificación de hash SHA-256 + `issuerSignature` (**HMAC-SHA256** emitido por Spring Boot), exigiendo asistencia completada. | Verificación contra `/api/v1/certificados/verificar/{hash}` validando `integrityVerified` + `issuerSignature` y vista de diploma. | **Integrado y verificado por pruebas** |
| **Notificaciones y Gestión ONG** | Campana in-app con polling cada 20 s, sonido `.ogg`, perfil ONG editable, gestión de proyectos, distritos del Perú y reseñas. | Centro de notificaciones con sonido `.caf`, perfil ONG editable, distritos, evaluaciones y reserva de vacantes. | **Integrado en backend, Android y Flutter** |
| **Idioma por defecto, a11y y Ética** | `en_US` por defecto (`es_419` alternable), `contentDescription` y Términos **ACM/IEEE y CIP** obligatorios en registro. | `en_US` por defecto (`es_419` alternable), `Semantics` y `CupertinoAlertDialog` de Términos **ACM/IEEE y CIP** obligatorio. | **Integrado y verificado en código** |

<br>

**Android (dispositivo físico — modo alternable en español `es_419`):**

> **Nota de idioma en las capturas móviles:** Aunque las aplicaciones Android y Flutter/iOS inicializan de forma predeterminada en inglés (`en_US`) en código (`BvLanguage.kt` y `AppSettings`), las siguientes capturas documentan la ejecución real en **modo alternable en español (`es_419`)** activado mediante el botón superior `EN`, acreditando el funcionamiento bilingüe en tiempo real sobre dispositivo físico.

<br>
Exploración con mapa OpenStreetMap (modo `es_419`). Catálogo de voluntariados con el mapa abierto y los marcadores de cada convocatoria en Lima.<br><br><img src="assets/navigation-android/Mapa.jpg" height=500><br><br>
Filtro por cercanía y distrito (modo `es_419`). Resultados filtrados con GPS ("Near me" / cercanía) y por distrito, con la distancia calculada hasta cada actividad.<br><br><img src="assets/navigation-android/FiltroXCercania.jpeg" height=500><br><br>
Detalle de convocatoria y postulación (modo `es_419`). Información de la actividad (organización, horario, ubicación, vacantes) con el botón de postular o cancelar.<br><img src="assets/navigation-android/DetalleConvocatoria1.jpeg" height=500> <img src="assets/navigation-android/DetalleConvocatoria2.jpeg" height=500> <img src="assets/navigation-android/DetalleConvocatoria3.jpeg" height=500><br><br>
Escáner QR en vivo (modo `es_419`). Lectura de un código con la cámara (`CameraX` + `ML Kit`) para registrar o verificar la asistencia.<br><br><img src="assets/navigation-android/EscanerQr.jpeg" height=500><br><br>

Certificado digital verificable (modo `es_419`). Pantalla de certificado con el hash `SHA-256` y el resultado de la verificación de firma `HMAC-SHA256`.<br><img src="assets/navigation-android/CertificadoDigital.jpeg" height=500><br><br>

Notificaciones y perfil (modo `es_419`). Centro de notificaciones (campana) y perfil del usuario, ya sea estudiante u ONG.<br><br><img src="assets/navigation-android/Notifiaciones.jpeg" height=500> <img src="assets/navigation-android/Perfil.jpeg" height=500><br><br>

**Flutter / iOS (diseño Cupertino en modo alternable en español `es_419`):**<br>

Pantalla Explorar (modo `es_419`). Muestra la lista de voluntariados disponibles empleando estética plana tipo iOS sin emojis en el modo alternable en español activado desde el selector superior `EN`.<br><br><img src="assets/navigation-ios/Explorar.jpeg" height=500><br><br>

Proyectos o perfil (modo `es_419`). Muestra los proyectos de la ONG o el perfil del voluntario en modo alternable en español, organizados en listas simples al estilo Cupertino (`InsetGrouped`).<br><br><img src="assets/navigation-ios/Perfil1.jpeg" height=500> <img src="assets/navigation-ios/Perfil2.jpeg" height=500> <img src="assets/navigation-ios/GestionProyectos.jpeg" height=500><br><br>

Certificado y notificaciones (modo `es_419`). Muestra el certificado con su código QR verificado (`SHA-256` + `HMAC-SHA256`) y la bandeja de avisos del usuario en español.<br><br><img src="assets/navigation-ios/Notificaciones.jpeg" height=500>
 <img src="assets/navigation-ios/CertificadoQr.jpeg" height=500><br><br>

 
**Landing Page**<br>

Landing Page en escritorio. Muestra la página web publicada, con iconos en lugar de emojis y los espacios para los videos del producto y del equipo.<br><br><img src="assets/navigation-landing/LandingPc.jpeg" height=500><br><br>

Landing Page en móvil. Muestra la misma página adaptada al celular, con su menú y la sección de videos.<br><br><img src="assets/navigation-landing/LandingMobile.jpeg" height=500><br><br>


#### Videos de navegación del producto

A continuación se presentan los videos que muestran los principales flujos de navegación de BlockVoluntariado en cada aplicación, junto con la Landing Page, ejecutados en dispositivo.

<div align="center">

| Aplicación | Flujos mostrados | Duración | Enlace |
|:---:|---|:---:|:---:|
| **Android** (Kotlin / Jetpack Compose) | Registro e inicio de sesión, exploración con mapa y GPS, postulación, asistencia con QR, certificado y notificaciones | 4:46 | [Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241e107_upc_edu_pe/IQDSZ_DRzgw_QKdCRGxoWOIDAcolju-DjZ1rz_e-x2rboJ0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=GbQLPC) |
| **Flutter / iOS** (Cupertino) | Registro e inicio de sesión, exploración, detalle con mapa, perfil o proyectos, certificado y notificaciones | 4:49 | [Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241e107_upc_edu_pe/IQDC37epYd0QRbnFJ7-8xzfYAfC59Ryxs_g7BGW4taKSirI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=y7NUwp) |

</div>


##### 4.2.3.7. Services Documentation Evidence for Sprint Review

El backend **BlockVoluntariado Platform** se encuentra desplegado y operativo públicamente en **Render**, con especificación OpenAPI 3.1.0 verificada en línea (**`49` rutas de API / `57` operaciones HTTP REST + redirección `@Hidden GET /`** en `/v3/api-docs`):
* **Swagger UI Público:** [https://blockvoluntariado-api.onrender.com/swagger-ui.html](https://blockvoluntariado-api.onrender.com/swagger-ui.html)
* **Especificación OpenAPI JSON:** [https://blockvoluntariado-api.onrender.com/v3/api-docs](https://blockvoluntariado-api.onrender.com/v3/api-docs) (verificada el `02/12/2026` con estado `HTTP 200 OK`, `43,594` bytes).

**Comprobación HTTP real observada contra Render (`02/12/2026`):**
* **Solicitud:** `GET https://blockvoluntariado-api.onrender.com/api/v1/convocatorias`
* **Código de respuesta real:** `200 OK` (`10,663` bytes)
* **Muestra real del payload JSON retornado por producción:**
  ```json
  [
    {
      "id": 1,
      "organizationId": 2,
      "organizationName": "Ong",
      "title": "Costa Verde Coastal Cleanup",
      "description": "Community waste collection and coastal ecosystem awareness along Agua Dulce beach in Chorrillos.",
      "causeType": "Environment",
      "totalVacancies": 30,
      "occupiedVacancies": 0,
      "remainingVacancies": 30,
      "horario": {
        "startDate": "2026-12-06",
        "endDate": "2026-12-06",
        "startTime": "08:00",
        "endTime": "12:00"
      },
      "ubicacion": {
        "district": "Chorrillos",
        "addressLine": "Playa Agua Dulce, Costa Verde",
        "latitude": -12.1642,
        "longitude": -77.0246
      },
      "status": "PUBLICADA"
    }
  ]
  ```

**Nuevos endpoints y operaciones clave incorporados en Sprint 3 (adicionales a los listados en `4.2.1.7` y `4.2.2.7`):**

| Método HTTP | Endpoint | Bounded Context | Propósito y Parámetros | Seguridad / Códigos |
|:---:|---|---|---|---|
| `GET` / `PUT` | `/api/v1/organizations/me`, `/api/v1/organizations/{userId}/profile` | Organizations | Consulta y actualización persistida del perfil institucional de la ONG (`organizationName`, `ruc`, `district`, `address`, `website`). | Bearer JWT (`200 OK`) |
| `PUT` | `/api/v1/convocatorias/{convocatoriaId}` | Volunteering | Edición completa de convocatoria abierta; `GET /organization/{organizationId}` lista proyectos de la ONG y `PATCH /cerrar` cierra vacantes. | Bearer JWT (`200 OK`) |
| `PATCH` | `/api/v1/postulaciones/{postulacionId}/cancelar` | Applications | Cancela una postulación activa y libera automáticamente la vacante reservada; `POST /postulaciones` admite `motivationMessage`. | Bearer JWT (`200 OK` / `409 Conflict`) |
| `PATCH` | `/api/v1/actividades/{actividadId}/iniciar`, `/finalizar` | Participation | Inicia actividad sincronizando postulantes `ACEPTADA` y finaliza para habilitar emisión de certificados. | Bearer JWT (`200 OK`) |
| `POST` / `GET` | `/api/v1/evaluaciones/voluntarios/{volunteerId}`, `/ong/{ongId}`, `/target/{targetId}` | Recognition | Registra y consulta evaluaciones bidireccionales ONG $\leftrightarrow$ Voluntario resolviendo nombres reales de participantes. | Bearer JWT (`201 Created` / `200 OK`) |
| `PATCH` / `POST` | `/api/v1/usuarios/{userId}/notificaciones/leer-todas`, `/api/v1/notificaciones/enviar` | Notifications | Marca toda la bandeja como leída y despacha avisos automáticos ante cambios de estado. | Bearer JWT (`200 OK`) |

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/sprint3/swagger-ui-controller-groups-render.png" alt="Swagger UI en Render mostrando grupos de controladores Volunteering Management y Application Management" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.14. Interfaz de Swagger UI desplegada en <code>blockvoluntariado-api.onrender.com/swagger-ui/index.html</code> mostrando los grupos de controladores OpenAPI (<code>Volunteering Management</code> y <code>Application Management</code>) y el selector de autorización Bearer JWT.</em></p>
</div>

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/sprint3/swagger-try-it-out-get-convocatorias-params.png" alt="Parámetros de consulta en Try it out de GET /api/v1/convocatorias en Swagger UI" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.15. Ejecución interactiva (Try it out) de <code>GET /api/v1/convocatorias</code> en Swagger UI con los parámetros opcionales (<code>causa</code>, <code>distrito</code>, <code>estado</code> aplicados en la consulta y <code>duracion</code> declarado como parámetro opcional).</em></p>
</div>

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/sprint3/swagger-try-it-out-get-convocatorias-200.png" alt="Respuesta HTTP 200 OK de GET /api/v1/convocatorias en Render desde Swagger UI" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.16. Respuesta real <code>HTTP 200 OK</code> obtenida desde <code>https://blockvoluntariado-api.onrender.com/api/v1/convocatorias</code> en Swagger UI con carga útil JSON de convocatorias publicadas y encabezados de respuesta.</em></p>
</div>

##### 4.2.3.8. Software Deployment Evidence for Sprint Review

Se documenta el estado de despliegue productivo al `02/12/2026`:

| Producto | Entorno / Plataforma | URL / Identificador de Despliegue | Evidencia Operativa y Estado |
|---|---|---|---|
| **Backend REST API** | **Render Cloud (Docker)** + **Aiven for MySQL 8.4.11 (SSL)** | `https://blockvoluntariado-api.onrender.com/swagger-ui.html` | Servicio desplegado y verificado en estado `Live` (commit `12a0715` en `main`, `HTTP 200` en `/v3/api-docs` y `/api/v1/convocatorias`), con perfil `prod` conectado por SSL obligatorio a `defaultdb` en Aiven MySQL `8.4.11`. |
| **Aplicación Android** | **Firebase App Distribution** (`.github/workflows/firebase-distribution.yml`) | Compilación `1.0 (1)` conectada a `https://blockvoluntariado-api.onrender.com/api/` | Flujo de trabajo CI `#2` (`6m 10s`) ejecutado con éxito sobre `main`; versión `1.0 (1)` (`app-release.apk`) publicada en Firebase App Distribution (`3` invitados, `2` aceptadas, `2` descargas). |
| **Aplicación Flutter / iOS** | **Firebase App Distribution** (`.github/workflows/firebase-distribution.yml`) | Compilación configurada con `API_BASE_URL=https://blockvoluntariado-api.onrender.com/api` | Flujo de trabajo CI `#6` (`6m 30s`) completado con éxito sobre `main` en GitHub Actions (runner JDK 17, `flutter test`, compilación `app-release.apk` y envío a Firebase App Distribution). |
| **Landing Page** | **GitHub Pages** (`BlockVoluntariado-website`) | `https://upc-pre-202620-1acc0238-4945-bv.github.io/BlockVoluntariado-website/` | Sitio web estático accesible públicamente por HTTPS con iconos SVG sin emojis, traducción EN/ES, enlaces a términos ACM/IEEE + CIP y sección de descarga APK administrada en el repositorio web. |

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/sprint3/render-blockvoluntariado-api-live.png" alt="Panel de Render mostrando blockvoluntariado-api en estado Live" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.17. Consola de Render Cloud mostrando el servicio Docker <code>blockvoluntariado-api</code> en estado <code>Live</code> (rama <code>main</code>, despliegue <code>12a0715</code> e historial de despliegues automáticos previos).</em></p>
</div>

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/sprint3/aiven-mysql-defaultdb-running.png" alt="Consola de Aiven Cloud mostrando instancia blockvoluntariado-db y base defaultdb activa con SSL" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.18. Consola de Aiven Cloud evidenciando la instancia <code>blockvoluntariado-db</code> (<code>MySQL 8.4.11</code>, estado <code>Running</code>), base de datos <code>defaultdb</code>, puerto <code>18732</code> y parámetro <code>SSL mode: REQUIRED</code>.</em></p>
</div>

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/sprint3/github-actions-android-firebase-workflow.png" alt="Ejecución exitosa del workflow Distribute Android APK via Firebase App Distribution en GitHub Actions" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.19. Ejecución exitosa (<code>#2</code>, duración <code>6m 10s</code>) del flujo de trabajo <code>Distribute Android APK via Firebase App Distribution</code> sobre la rama <code>main</code> en <code>BlockVoluntariado-android</code>.</em></p>
</div>

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/sprint3/github-actions-ios-firebase-workflow.png" alt="Ejecución exitosa del workflow Distribute Flutter Build via Firebase App Distribution en GitHub Actions" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.20. Ejecución exitosa (<code>#6</code>, duración <code>6m 30s</code>) del flujo de trabajo <code>Distribute Flutter Build via Firebase App Distribution</code> sobre la rama <code>main</code> en <code>BlockVoluntariado-iOS</code>.</em></p>
</div>

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/sprint3/firebase-app-distribution-android-release.png" alt="Consola de Firebase App Distribution para BlockVoluntariado Android versión 1.0 (1)" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.21. Consola de Firebase App Distribution para <code>BlockVoluntariado Android</code> (<code>com.example.blockvoluntariado</code>) evidenciando la publicación de la versión <code>1.0 (1)</code> conectada a Render (3 invitados, 2 invitaciones aceptadas y 2 descargas registradas).</em></p>
</div>

##### 4.2.3.9. Team Collaboration Insights during Sprint

El Sprint 3 se ejecutó entre el **20/11/2026 y el 02/12/2026**, con coordinación continua por **Google Meet**, **WhatsApp**, **Trello** y **GitHub** (Pull Requests y Conventional Commits) entre **Cabrejos Chocco, Diego Alexander (`MOTOX-357`)**; **Tavara Correa, Sebastian Oswaldo (`SebastianTavara`)**; y **Tuncar Vila, Ghorghet Saul (`Ghorghet`)**.

| Miembro | Aportes acreditados en Sprint 3 | Evidencia de Repositorio |
|---|---|---|
| **Cabrejos Chocco, Diego Alexander** (`MOTOX-357`, incluye commits de su cuenta automatizada `MOTOX-bot`) | Pruebas BDD en Backend (`eddaf04`); rediseño Flat UI sin emojis, `en_US` por defecto y Términos ACM/IEEE + CIP en Android (`27f56ca`, `a7ada49`) e iOS/Flutter (`dc95f9d`); reemplazo SVG e i18n en Website (`a43d2f9`); reconstrucción y consolidación del Sprint 3 en el informe (`7af162f`, `7935290`). | `platform`, `android`, `iOS`, `website`, `report` |
| **Tavara Correa, Sebastian Oswaldo** (`SebastianTavara`, Team Leader) | Despliegue **Render + Aiven MySQL SSL** (`7632ae9`), firma HMAC-SHA256 (`ab7770c`), reserva de vacantes (`12a0715`), cálculo de horas (`fda6a48`) y notificaciones de dominio (`4a7647e`); **Room3**, workflows de **Firebase App Distribution** (`bee69a5`, `7923cf4`), notificaciones `.ogg`/`.caf`, tests Android/iOS y actualización Gradle 9.5.0/Flutter 3.50 (`90226d8`); documentos legales y cierre TB2 (`5ac514b`). | `platform`, `android`, `iOS`, `website`, `report` |
| **Tuncar Vila, Ghorghet Saul** (`Ghorghet`) | Locales i18n backend (`c1edf6f`), perfil persistido de ONG (`c45502f`), DNI y evaluaciones (`a1e7b4f`, `868f4a7`); GPS Haversine, OpenStreetMap, Nominatim, QR ML Kit/ZXing, perfiles ONG/estudiante y distritos en Android (`86d7052`, `d2791e5`, `01f4085`) e iOS (`718d03e`, `5e25052`, `c2461b9`, `8d8ec37`); slots de video en Website (`0d95b9d`) y correcciones AV2 en informe (`3cdcdf4`). | `platform`, `android`, `iOS`, `website`, `report` |

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/sprint3/github_android_commits_2026-12-01.png" alt="Historial de commits del Sprint 3 en BlockVoluntariado-android" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.22. Evidencia de commits en GitHub para el repositorio BlockVoluntariado-android (incluye commits de MOTOX-357 / MOTOX-bot atribuidos a Diego Cabrejos, Ghorghet Tuncar y Sebastian Tavara).</em></p>
</div>

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/sprint3/github_ios_commits_2026-12-01.png" alt="Historial de commits del Sprint 3 en BlockVoluntariado-iOS" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.23. Evidencia de commits en GitHub para el repositorio BlockVoluntariado-iOS durante el Sprint 3.</em></p>
</div>

<div align="center" style="break-inside: avoid; page-break-inside: avoid;">
  <img src="assets/sprint3/sprint3_trello_reconstruido.png" alt="Tablero Trello reconstruido del Sprint 3" width="760" style="max-width: 100%; height: auto;" />
  <p><em>Figura 4.24. Tablero Trello del Sprint 3 — TB2 (<a href="https://trello.com/b/wFBzt7ph/blockvoluntariado-sprint-3-tb2-27-nov-01-dic-2026-reconstrucci%C3%B3n">enlace público</a>; matriz CSV respaldada en <code>assets/sprint3/sprint3_backlog_reconstruido.csv</code>).</em></p>
</div>


### 4.3. Validation Interviews

La validación del producto abarca la evolución desde el incremento del Sprint 1 (Landing Page y prototipo interactivo) hasta el incremento funcional del **Trabajo Final (TB2)** (aplicación Android con Room3, GPS, OpenStreetMap y escáner QR, backend Spring Boot en Render con HMAC-SHA256, versión Flutter/iOS y Landing Page actualizada), con representantes de ambos segmentos objetivos: estudiantes universitarios y coordinadores de organizaciones sociales.

#### 4.3.1. Diseño de Entrevistas de Validación

El protocolo de prueba se estructura en torno a tareas guiadas de usuario, evaluadas bajo las diez heurísticas de usabilidad de Jakob Nielsen y los principios de accesibilidad WCAG 2.1 (`en_US` por defecto, etiquetas descriptivas y contraste alto):

### Landing Page
  Pregunta 1. ¿Qué impresión te produjo el diseño visual de la Landing Page al ingresar por primera vez?

  Pregunta 2. ¿Qué opinas sobre la combinación de colores, el tamaño de los textos y las imágenes utilizadas?

  Pregunta 3. ¿Consideras que las secciones están bien organizadas o hubo alguna parte difícil de localizar?

  Pregunta 4. ¿Encontraste algún texto, ícono o elemento visual difícil de leer o comprender?

  Pregunta 5. ¿Qué cambiarías del diseño de la Landing Page?


### Aplicación Mobile
  Pregunta 6. ¿Qué impresión te produjo el diseño de la aplicación?

  Pregunta 7. ¿Cómo describirías la distribución de botones, textos, imágenes y formularios?

  Pregunta 8. ¿Qué tan cómodo te resultó navegar entre las pantallas?

  Pregunta 9. ¿Observaste elementos demasiado pequeños o difíciles de utilizar?

  Pregunta 10. ¿Qué mejorarías del diseño de la aplicación?


#### 4.3.2. Registro y Planificación de Pruebas con Usuarios

Se define la matriz de registro de pruebas con usuarios para ambos segmentos objetivo, conservando la traza de tareas evaluadas sobre el incremento funcional de TB2:

##### Segmento: Jóvenes universitarios

| N | Datos |Descripción |Imagen referencial
|--|--|--|--|
|1  | Nombre: Keidy <br>Apellido: Maquera <br>Edad: 23 <br>Distrito: Callao | Keidy, estudiante universitaria del segmento de voluntarios, probó la Landing Page y la aplicación Android de BlockVoluntariado en una sesión de validación por Google Meet. Le pareció que la Landing Page es moderna, limpia y directa, con buena paleta de colores y secciones ordenadas. Notó que en la barra superior el nombre de la marca se superponía con "Oportunidades". De la aplicación opinó que es limpia, intuitiva y fácil de entender, con navegación inferior cómoda. Sugirió aclarar el texto de las vacantes ("0 de 30"), porque no sabía si significaba cupos llenos o disponibles. | <img src="assets/entrevistasValidacion/EntrevistaKeidy.jpeg"><br>
|2  | Nombre: Francys  <br>Apellido: Huaman <br>Edad: 21 <br>Distrito: Chorrillos | Francys, estudiante universitario del segmento de voluntarios, probó la Landing Page y la aplicación Android de BlockVoluntariado en una sesión de validación. Opinó que la Landing Page tiene un diseño moderno y limpio, con una combinación de colores que le gustó y textos y botones de buen tamaño. Consideró que las secciones están bien organizadas y que ninguna fue difícil de ubicar. En la aplicación comprendió bien la distribución de botones, filtros y pantallas, y encontró con facilidad sus postulaciones y su perfil. Valoró que los iconos y formularios fueran claros y fáciles de usar. | <img src="assets/entrevistasValidacion/EntrevistaFrancys.jpeg"><br>

##### Segmento: ONG y fundaciones sociales

| N | Datos |Descripción |Imagen referencial
|--|--|--|--|
|1  | Nombre: Carolina <br>Apellido: Lopez <br>Edad: 40 <br> | Carolina Lopez tiene el cargo de RRHH en una ONG, opina que le parece intuitiva la aplicacion sin embargo se tarda mucho en cambiar entre vistas | <img src="assets/entrevistasValidacion/EntrevistaCarolina.png">
|2  | Nombre: Orlando <br>Apellido: Trinidad <br>Edad: 42  | Orlando Trinidad tiene el cargo de Recepcion de voluntarios, opina que la aplicacion android es interesante sin embargo le gustaria que haya mas atributos al crear una nueva convocatoria  | <img src="assets/entrevistasValidacion/EntrevistaOrlando.png">

**Enlace de Validation Interviews:** https://drive.google.com/file/d/1OU2mPlzIQevEGM8IndTwCzv2tyyyRE-r/view?usp=sharing

#### 4.3.3. Evaluaciones Heurísticas

Las observaciones recolectadas por los evaluadores del equipo durante las revisiones internas de Sprint 1, Sprint 2 y Sprint 3 se categorizan según la escala de severidad de usabilidad de Jakob Nielsen (0 = Sin problema, 1 = Superficial, 2 = Menor, 3 = Mayor, 4 = Catástrofe), respaldando cada hallazgo con la modificación aplicada en código y evidencia visual en `4.2.3.6`:

| Código | Heurística Involucrada | Severidad (1-4) | Versión Evaluada / Evaluadores | Descripción del Hallazgo | Acción de Mejora y Respaldo en Código / Evidencia (`4.2.3.6`) | Nueva Comprobación (Sesión con Usuarios) |
|---|---|:---:|---|---|---|---|
| HEU-01 | Visibilidad del estado del sistema | 2 | Sprint 1–3 (`Diego Cabrejos`, `Sebastian Tavara`) | El usuario requería confirmación visual y auditiva inmediata al enviar postulación, actualizar vacantes y recibir avisos. | Se integró confirmación modal/Snackbar, reserva en tiempo real de vacantes (`12a0715`), verificador QR + HMAC-SHA256 (`ab7770c`) y centro de notificaciones con alertas `.ogg`/`.caf` (capturado en `4.2.3.6`). | |
| HEU-02 | Correspondencia entre el sistema y el mundo real | 1 | Sprint 1–3 (`Ghorghet Tuncar`) | La terminología en filtros debía reflejar causas estándar, distritos del Perú, cercanía GPS y mapa abierto. | Se estandarizaron categorías, distritos oficiales (`PeruDistricts`), filtro por distancia Haversine (*Near me*) y mapa OpenStreetMap (capturado en `4.2.3.6`). | |
| HEU-03 | Consistencia y estándares (Flat UI y Accesibilidad) | 2 | Sprint 3 / TB2 (`Diego Cabrejos`, `Ghorghet Tuncar`) | Presencia previa de emojis informales, textos mixtos en español/inglés y ausencia de consentimiento ético explícito. | Se eliminaron todos los emojis en Android (`a7ada49`), iOS (`dc95f9d`) y Web (`a43d2f9`), se fijó `en_US` por defecto y se integró aceptación obligatoria de Términos ACM/IEEE y CIP. | |

---

### 4.4. Technical Architecture & Codebase Assessment

BlockVoluntariado implementa una arquitectura desacoplada y orientada al dominio en sus cuatro pilares tecnológicos, alineada con buenas prácticas de desarrollo nativo y multiplataforma documentadas en literatura reciente (Jošt & Taneski, 2025; Matwij et al., 2026):

1. **Backend REST API (`Blockvoluntariado-platform`):**
   - **Arquitectura DDD por Capas:** Paquetes delimitados por Bounded Context (`iam`, `volunteers`, `organizations`, `volunteering`, `applications`, `participation`, `recognition`, `notifications`) divididos en `domain`, `application`, `infrastructure` e `interfaces.rest`.
   - **Seguridad e Integridad:** Spring Boot `4.0.6` sobre Java 21, filtros JWT de Spring Security, perfil de producción en **Render + Aiven for MySQL (SSL)**, firma de certificados **SHA-256 + `issuerSignature` HMAC-SHA256** (`integrityVerified`), reserva/liberación de vacantes, notificaciones automáticas, i18n `en_US`/`es_419` y suite automatizada con **H2, JUnit 5 y Cucumber BDD (18 pruebas superadas)**.
   - **Documentación Viva de APIs:** Springdoc OpenAPI 3.1 en `https://blockvoluntariado-api.onrender.com/swagger-ui.html` (**`49` rutas / `57` operaciones HTTP REST + `@Hidden GET /`**).

2. **Aplicación Móvil Nativa Android (`BlockVoluntariado-android`):**
   - **Clean Architecture & MVVM:** Conectividad REST con Retrofit/OkHttp hacia `https://blockvoluntariado-api.onrender.com/api/` (sin fallbacks simulados) y persistencia local oficial mediante **`androidx.room3` + `AndroidSQLiteDriver`**.
   - **Sensores y Aprendizaje Autónomo:** GPS (`LocationHelper` + Haversine), mapa **OpenStreetMap** (`osmdroid`) + **Nominatim**, escáner/generador QR con **CameraX + Google ML Kit + ZXing** y centro de notificaciones con polling de 20 s y audio `notification_sound.ogg`.
   - **Diseño Flat UI & Pruebas:** Jetpack Compose Material Design 3 sin emojis, `en_US` por defecto, Términos ACM/IEEE + CIP obligatorios y **19 pruebas unitarias en 6 suites (`BUILD SUCCESSFUL`)**.

3. **Aplicación Móvil Flutter / iOS (`BlockVoluntariado-iOS`):**
   - **Arquitectura Modular (`get_it` + `sqflite` + `http`):** Desacoplamiento DDD, caché local SQLite (`sqflite`), `ApiConfig.baseUrl` apuntando a Render, `geolocator`, `NominatimGeocoder`, `mobile_scanner` / `qr_flutter`, notificaciones con audio nativo `.caf`, **20 pruebas unitarias/widget** y workflow Firebase App Distribution.
   - **Diseño iOS Nativo:** Navegación inline con chevron `<` (`BvIosHeader`), SF Symbols (`CupertinoIcons`), listas `InsetGrouped`, `CupertinoSwitch`, `SafeArea` y tipografía `.SF Pro Text` sin emojis.

4. **Landing Page Web (`BlockVoluntariado-website`):**
   - **Arquitectura Web Moderna:** Sitio estático HTML5/CSS3/ES6 en GitHub Pages con modo claro/oscuro, iconos vectoriales SVG inline (0 emojis), i18n EN/ES completa, enlace de descarga del paquete Android en `Downloads/app-debug.apk`, bloques `#about-the-product` y `#about-the-team` (`js/videos.js`) y páginas legales `terms.html` (ACM/IEEE y CIP) y `privacy.html` (Ley 29733).

---

### 4.5. Team Performance Report

En cumplimiento del cierre de gestión del Trabajo Final (TB2), se documenta el reporte de desempeño bajo la coordinación de **Tavara Correa, Sebastian Oswaldo** en el rol de **Team Leader** (formalizado además en el documento independiente `upc-pre-202620-1acc0238-4945-blockvoluntariado-performance-tb2.docx` y `.pdf` conforme al **Anexo B de la rúbrica** *(Team Performance)*, con calificación de **20/20** para todos los integrantes):

| Integrante | Rol Asignado (TB2) | Responsabilidades y Entregables Acreditados | Cumplimiento | Calificación (0–20) |
|---|---|---|---|:---:|
| **Cabrejos Chocco, Diego Alexander** (`U20241e014`) | Diseño Flat UI, i18n, Pruebas BDD y Documentación | Suite JUnit 5 + Cucumber BDD en Platform (`eddaf04`); Flat UI sin emojis, `en_US` y Términos ACM/IEEE+CIP en Android (`a7ada49`) e iOS (`dc95f9d`); reemplazo SVG e i18n EN/ES en Website (`a43d2f9`); consolidación de Sprint 3 y evidencias de commits (`7af162f`). | Cumplió a tiempo | **20** |
| **Tavara Correa, Sebastian Oswaldo** (`U20241e179`) | **Team Leader** · Despliegue Render/Aiven, Backend Core, Room3, Firebase CI y Pruebas | Despliegue **Render + Aiven MySQL SSL** (`7632ae9`), firma HMAC-SHA256 (`ab7770c`), reserva de vacantes (`12a0715`), notificaciones automáticas (`4a7647e`); **Room3**, workflows Firebase (`bee69a5`, `7923cf4`), centro de notificaciones `.ogg`/`.caf`, **19 pruebas** Android, actualización Flutter 3.50 (`90226d8`) y documentos legales. | Cumplió a tiempo | **20** |
| **Tuncar Vila, Ghorghet Saul** (`U20241e107`) | Integración GPS, Mapas, QR, Perfiles ONG/Estudiante y Capa de Datos | Locales i18n (`c1edf6f`), perfil ONG persistido (`c45502f`), DNI y evaluaciones (`a1e7b4f`, `868f4a7`); GPS Haversine, OpenStreetMap, Nominatim, CameraX + ML Kit QR, perfil ONG y distritos en Android (`86d7052`, `d2791e5`, `01f4085`) e iOS (`718d03e`, `5e25052`, `c2461b9`); slots de video en Website y correcciones AV2. | Cumplió a tiempo | **20** |

**Conclusión de Liderazgo (Team Leader):** La distribución equitativa mediante GitFlow y Conventional Commits permitió completar el alcance funcional y de despliegue productivo (Render + Aiven MySQL SSL + Firebase App Distribution + GitHub Pages) en los cinco repositorios, obteniendo una calificación unánime de **20/20**.

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

# Conclusiones

## Conclusiones y recomendaciones

El desarrollo iterativo de **BlockVoluntariado** hasta el cierre del **Trabajo Final (TB2)** permite establecer las siguientes conclusiones respaldadas por la evidencia técnica obtenida:

1. **Integración productiva en la nube y persistencia local real:** La plataforma opera de extremo a extremo conectando los clientes móviles Android y Flutter/iOS con la API REST desplegada en **Render** (`https://blockvoluntariado-api.onrender.com`) y **Aiven for MySQL (SSL)**. Frente a versiones preliminares con datos en memoria, la solución final incorpora persistencia offline en **`androidx.room3` (`AndroidSQLiteDriver`)** para Android y **`sqflite`** para Flutter/iOS, patrón arquitectónico cuya eficacia en aplicaciones móviles con trabajo en campo y sensores de geolocalización ha sido validada en investigación reciente (Matwij et al., 2026).
2. **Modularidad DDD, estrategia multiplataforma y pruebas automatizadas:** La separación en ocho Bounded Contexts en `Blockvoluntariado-platform` permitió implementar **18 pruebas ejecutables con H2 y Cucumber BDD (0 fallos)**, mientras Android ejecutó **19 pruebas unitarias en 6 suites (0 fallos)** y Flutter/iOS incorporó **20 pruebas unitarias/widget** integradas en CI. Esta convivencia entre cliente nativo Android (Kotlin/Compose) y cliente multiplataforma (Flutter/Cupertino) refleja las tendencias actuales de ingeniería móvil evaluadas en literatura reciente (Jošt & Taneski, 2025).
3. **Autenticidad criptográfica, accesibilidad y ética profesional:** La verificación de certificados exige asistencia completada y combina el resumen **SHA-256** con la **firma HMAC-SHA256 del emisor (`issuerSignature`)** verificada en servidor. Asimismo, todos los productos implementan idioma `en_US` por defecto, Flat UI sin emojis, accesibilidad y aceptación explícita de Términos basados en los códigos éticos **ACM/IEEE y CIP**.
4. **Siguientes pasos recomendados:** Con las evidencias operativas de Render/Swagger UI (`4.2.3.7`), Firebase App Distribution/Aiven (`4.2.3.8`) y ejecución en dispositivos físicos (`4.2.3.6`) ya integradas, resta únicamente incorporar las sesiones grabadas de validación con usuarios (`4.3.2`, `4.3.3`) junto con los tres videos finales del proyecto y completar la firma y distribución nativa iOS mediante Xcode/TestFlight en entorno Apple.

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

# Video App Validation

En esta sección se documentará la evaluación de la aplicación con usuarios reales de ambos segmentos objetivo (estudiantes universitarios y coordinadores de ONG), distribuida mediante **Firebase App Distribution** y evaluada siguiendo el formato heurístico de usabilidad, arquitectura de información y diseño inclusivo (**Anexo E de la rúbrica**).

IOS
* **Nomenclatura requerida:** upc-pre-202620-1acc0238-4945-blockvoluntariado-productnavigationIos-tb2
* **Enlace en OneDrive del curso:** <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241e107_upc_edu_pe/IQDC37epYd0QRbnFJ7-8xzfYAfC59Ryxs_g7BGW4taKSirI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=y7NUwp">App Validation IOS</a> 

Android
* **Nomenclatura requerida:** upc-pre-202620-1acc0238-4945-blockvoluntariado-productnavigationAndroid-tb2
* **Enlace en OneDrive del curso:** <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241e107_upc_edu_pe/IQDSZ_DRzgw_QKdCRGxoWOIDAcolju-DjZ1rz_e-x2rboJ0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=GbQLPC">App Validation Android</a>

# Video About the product

Video promocional y demostrativo dirigido a visitantes de la Landing Page y usuarios de BlockVoluntariado, resumiendo el modelo de negocio, los flujos en Android e iOS/Flutter (búsqueda GPS con OpenStreetMap, postulación, control de asistencia QR y verificación HMAC-SHA256) y testimonios de validación.

* **Nomenclatura requerida:** upc-pre-202602-1acc0238-4945-BlockVoluntariado-about-the-product-tb2
* **Enlace en OneDrive del curso:** https://drive.google.com/file/d/1_zrEs89i5xCpZndVqD95Lt_lMzF3yHGI/view?usp=sharing

# Video About the team

Video de retrospectiva del equipo **BlockVoluntariado** donde los integrantes presentan ante cámara su testimonio sobre las actividades ejecutadas, el logro del **ABET - EAC - Student Outcome 7**, el trabajo colaborativo con GitFlow y el liderazgo técnico ejercido durante el ciclo.

* **Nomenclatura requerida:** upc-pre-202602-1acc0238-4945-BlockVoluntariado-about-the-team-tb2
* **Enlace en OneDrive del curso:** https://drive.google.com/file/d/1d6qnlOP9PVcVnMMexgfgxJC3GmWAEPtc/view?usp=sharing

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

# Glosario

- **Bounded Context:** Límite explícito dentro del cual un modelo de dominio particular es aplicable y mantiene una consistencia terminológica estricta.
- **Comando (Command):** Mensaje que expresa una intención directa de modificar el estado del sistema en un agregado de dominio.
- **Cucumber BDD:** Marco de pruebas orientado al comportamiento que vincula especificaciones Gherkin (`Given-When-Then`) con pasos automatizados ejecutables en Java/JUnit.
- **Evento de Dominio (Domain Event):** Hecho relevante ocurrido en el pasado dentro del dominio del negocio que no puede modificarse.
- **Firebase App Distribution:** Servicio de Google Firebase empleado para distribuir compilaciones de prueba de aplicaciones móviles a grupos de evaluadores antes de su lanzamiento oficial.
- **HMAC-SHA256:** Código de autenticación de mensajes basado en clave secreta del servidor y función SHA-256 para acreditar integridad y autoría del emisor en certificados digitales.
- **Google ML Kit / ZXing:** Bibliotecas utilizadas en Android para reconocimiento en tiempo real de códigos QR con CameraX y generación de matrices QR verificables.
- **Nominatim / OpenStreetMap:** Servicio abierto de cartografía y geocodificación utilizado para convertir direcciones en coordenadas geográficas sin costos propietarios.
- **Room3 (`androidx.room3`):** Biblioteca oficial de persistencia SQLite en Android con soporte Kotlin/KSP y `AndroidSQLiteDriver`.
- **SHA-256 (Secure Hash Algorithm):** Función criptográfica de resumen utilizada como huella digital de los datos del certificado antes de la firma HMAC.

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

# Bibliografía

En cumplimiento del **Anexo G de la rúbrica** *(Fuentes Bibliográficas)*, las fuentes bibliográficas en formato APA 7 se organizan en las tres categorías exigidas e incorporan cuatro artículos científicos publicados en revistas indexadas **Q1 o Q2** con una antigüedad no mayor a dos años (2025–2026):

### 1. Dominio de negocio
- Comisión Económica para América Latina y el Caribe (CEPAL). (2021). *El rol del voluntariado y la participación juvenil en la recuperación y el desarrollo en América Latina*. Naciones Unidas.
- Programa de los Voluntarios de las Naciones Unidas (VNU). (2022). *Informe sobre el estado del voluntariado en el mundo 2022: Crear sociedades igualitarias e inclusivas*. Naciones Unidas.
- Sha, Y., Wei, X., Niu, C., Zhang, Y., & He, L. (2025). Digital volunteer services in emergency situations: Typological characteristics, advantages, and challenges. *Data Science and Management*, *8*(1), 1–10. https://doi.org/10.1016/j.dsm.2024.08.003 *(Revista indexada Q1 en Scimago/Scopus)*.
- Sui, L., Crittenden, J. A., & Hager, M. A. (2025). Exploring older adults' interest in virtual volunteering: Evidence from a multi-theoretical model combining TAM, self-efficacy, and digital divide perspectives. *Behavioral Sciences*, *15*(10), 1340. https://doi.org/10.3390/bs15101340 *(Revista indexada Q1/Q2 en Scimago/Scopus)*.

### 2. Métodos y técnicas de ingeniería de software
- ACM / IEEE-CS Joint Task Force. (2018). *Software Engineering Code of Ethics and Professional Practice*. https://www.acm.org/code-of-ethics
- Brown, S. (2018). *The C4 model for visualising software architecture*. https://c4model.com/
- Colegio de Ingenieros del Perú (CIP). *Código de Ética Profesional*. https://www.cip.org.pe/
- DDD Crew. (2021). *Bounded Context Canvas*. GitHub. https://github.com/ddd-crew/bounded-context-canvas
- DDD Crew. (2021). *Context Mapping*. GitHub. https://github.com/ddd-crew/context-mapping
- DDD Crew. (2021). *Domain Message Flow Modelling*. GitHub. https://github.com/ddd-crew/domain-message-flow-modelling
- Evans, E. (2003). *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley Professional.
- Tancredi, C., Presta, R., Mancuso, L., & Montanari, R. (2025). Enhancing mobile app development for sustainability: Designing and evaluating the SBAM design cards. *Sustainability*, *17*(6), 2352. https://doi.org/10.3390/su17062352 *(Revista indexada Q2 en Scimago/Scopus)*.

### 3. Lenguajes, frameworks y herramientas
- Android Developers. (2026). *Jetpack Compose & Room persistence library documentation*. Google. https://developer.android.com/jetpack/androidx/releases/room3
- Flutter Team. (2026). *Flutter & Cupertino widgets technical documentation*. Google. https://docs.flutter.dev/
- Jošt, G., & Taneski, V. (2025). State-of-the-art cross-platform mobile application development frameworks: A comparative study of market and developer trends. *Informatics*, *12*(2), 45. https://doi.org/10.3390/informatics12020045 *(Revista indexada Q1/Q2 en Scimago/Scopus)*.
- Matwij, W., Jabłoński, M., Dudek, K., Łazarski, K., Ostrowska, A., Krajewska, K., & Krajewski, P. (2026). Integrated mobile platform for geodetic fieldwork: Architecture, GNSS positioning, and data management. *Sensors*, *26*(20), 6614. https://doi.org/10.3390/s26206614 *(Revista indexada Q1/Q2 en Scimago/Scopus)*.
- OpenStreetMap Foundation. (2026). *Nominatim API documentation*. https://nominatim.org/release-docs/latest/
- Spring. (2026). *Spring Boot Reference Documentation (v4.0)*. VMware / Broadcom. https://docs.spring.io/spring-boot/

<div class="print-page-break" style="break-before: page; page-break-before: always; height: 0;"></div>

# Anexos

> **Nota de nomenclatura:** Los anexos incluidos a continuación (`Anexo A`, `Anexo B` y `Anexo C` del presente documento) reúnen artefactos técnicos propios del informe, diferenciándose de los anexos normativos externos citados en la estructura de evaluación del curso (**Anexo B de la rúbrica**: *Team Performance Report*; **Anexo E de la rúbrica**: *Evaluaciones Heurísticas*; **Anexo G de la rúbrica**: *Bibliografía Q1/Q2*).

## Anexo A: Hojas de Estilo y Sistema Visual (Flat UI Multiplataforma)

La especificación unificada aplicada en Landing Page (`css/styles.css`, `css/theme.css`), Android (`Color.kt`, `Theme.kt`) y Flutter iOS (`lib/core/theme.dart`) utiliza los siguientes tokens cromáticos y reglas de estilo:

| Token | Valor HEX | Uso en Landing Page / Android / iOS |
|---|:---:|---|
| `BVBlue` (Primary) | `#014F92` | Barra institucional, títulos destacados, acciones principales secundarias y navegación activa |
| `BVOrange` (Secondary / CTA) | `#FE6802` | Botones de llamada a la acción (*Get started*, *Apply*, *Publish*) y etiquetas destacadas |
| `BVElectricBlue` (Accent) | `#0866C6` | Enlaces interactivos y estados enfocados |
| `BVCanvas` (Background Light) | `#F5F7FA` | Fondo neutro limpio de pantallas y secciones |
| `BVInk` (Text Light) | `#17202A` | Tipografía principal de alto contraste (`w400` / `w500` / `w600`) |
| `BVDark` / `BVDarkCard` | `#0B1220` / `#141F33` | Fondo y tarjetas planas en modo oscuro con bordes de `1px` y divisores de `0.5px` |

## Anexo B: Términos y Condiciones del Servicio (Marco Ético ACM/IEEE y CIP + Ley 29733)

Los flujos de registro móvil (Android e iOS) y la Landing Page (`html/terms.html` y `html/privacy.html`) implementan de manera obligatoria los siguientes principios:

1. **Veracidad e Integridad Académica y Social:** Todo registro de asistencia, horas acreditadas y postulación debe reflejar participación real; queda prohibida la alteración de hashes o constancias.
2. **Privacidad y Protección de Datos (Ley N.º 29733):** El acceso a GPS y Cámara ocurre exclusivamente bajo permiso explícito durante la sesión activa, sin rastreo en segundo plano ni almacenamiento de video.
3. **Equidad y Transparencia:** Las organizaciones aliadas publican condiciones veraces de convocatoria y evalúan postulaciones sin discriminación.

## Anexo C: Hoja de Estilo de Impresión del Informe PDF

Reglas CSS (`@media print`) aplicadas al informe para controlar el tamaño de página A4, márgenes, saltos de página y ajuste de tablas e imágenes al exportar a PDF:

```css
@media print {
  @page { size: A4 portrait; margin: 18mm 17mm 18mm 17mm; }
  body { font-size: 10pt; line-height: 1.4; }
  h1, h2, h3, h4, h5 { break-after: avoid; page-break-after: avoid; }
  table { width: 100%; border-collapse: collapse; font-size: 9pt; }
  thead { display: table-header-group; }
  tr, td, th { break-inside: avoid; page-break-inside: avoid; }
  img { max-width: 100%; max-height: 240mm; height: auto; object-fit: contain; break-inside: avoid; page-break-inside: avoid; }
  figure, blockquote { break-inside: avoid; page-break-inside: avoid; }
  pre { white-space: pre-wrap; overflow-wrap: anywhere; }
  .print-page-break { display: block; break-before: page; page-break-before: always; height: 0; margin: 0; padding: 0; }
}
```
