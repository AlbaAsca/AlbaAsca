<p align="center">
  <img src="assets/hero.svg" alt="Hola, soy Alba: Data Engineer, backend Java y equipos de agentes de IA" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-24283B?style=for-the-badge&logo=openjdk&logoColor=FF9E64" alt="Java"> <img src="https://img.shields.io/badge/Spring%20Boot-24283B?style=for-the-badge&logo=springboot&logoColor=9ECE6A" alt="Spring Boot"> <img src="https://img.shields.io/badge/Python-24283B?style=for-the-badge&logo=python&logoColor=7AA2F7" alt="Python"> <img src="https://img.shields.io/badge/SQL-24283B?style=for-the-badge&logo=postgresql&logoColor=7DCFFF" alt="SQL"> <img src="https://img.shields.io/badge/AWS-24283B?style=for-the-badge&logo=amazonwebservices&logoColor=FF9E64" alt="AWS"> <img src="https://img.shields.io/badge/Terraform-24283B?style=for-the-badge&logo=terraform&logoColor=BB9AF7" alt="Terraform"> <img src="https://img.shields.io/badge/dbt-24283B?style=for-the-badge&logo=dbt&logoColor=F7768E" alt="dbt"> <img src="https://img.shields.io/badge/DuckDB-24283B?style=for-the-badge&logo=duckdb&logoColor=E0AF68" alt="DuckDB"> <img src="https://img.shields.io/badge/Docker-24283B?style=for-the-badge&logo=docker&logoColor=7DCFFF" alt="Docker"> <img src="https://img.shields.io/badge/GitHub%20Actions-24283B?style=for-the-badge&logo=githubactions&logoColor=7AA2F7" alt="GitHub Actions">
</p>

**Data Engineer y desarrolladora backend Java** · +5 años · España (remoto).
Construyo pipelines de datos batch y en tiempo real, servicios Spring Boot y equipos de **agentes de IA** que programan con TDD, CI y revisión, y miden su precisión estimando.

- 📈 **Datos y ML:** pipelines en AWS · streaming con Kafka y Kafka Streams · dbt + DuckDB · pandas · LightGBM · series temporales con validación honesta
- 🤖 **IA:** RAG local, visión por computador (OpenCV), Stable Diffusion + ControlNet, Claude Code con subagentes
- 🎓 **Certificaciones:** AWS Certified Cloud Practitioner (nov 2026) · AWS Certified AI Practitioner (sep 2026)
- 💬 **Pregúntame por:** pipelines de datos, Spring/WebFlux, trabajar con equipos de agentes

<p>
  <a href="https://www.credly.com/badges/6cd3264d-5d96-44cf-9305-476f31bb9a32/public_url"><img src="https://images.credly.com/size/120x120/images/00634f82-b07f-4bbd-a6bb-53de397fc3a6/image.png" alt="AWS Certified Cloud Practitioner" width="100"></a>
  <a href="https://www.credly.com/badges/c5bd220f-b46c-4e5c-b235-1b2b5e23d85f/public_url"><img src="https://images.credly.com/size/120x120/images/4d4693bb-530e-4bca-9327-de07f3aa2348/image.png" alt="AWS Certified AI Practitioner" width="100"></a>
</p>

## ✨ Proyectos destacados

### ☁️ [aws-data-pipeline](https://github.com/AlbaAsca/aws-data-pipeline) · ingeniería de datos en AWS
**Lambda → S3 (Parquet) → dbt + DuckDB → panel**, con Terraform, alarmas, DLQ y despliegue desde GitHub por
**OIDC sin claves**. Construido en LocalStack a coste 0 y probado en una cuenta real de AWS por **< 0,01 $**.

<a href="https://github.com/AlbaAsca/aws-data-pipeline"><img src="https://github.com/AlbaAsca/aws-data-pipeline/raw/main/docs/img/hero.svg" alt="aws-data-pipeline: Open-Meteo → Lambda → S3 → dbt + DuckDB → panel" width="100%"></a>

### ⚡ [realtime-fraud-pipeline](https://github.com/AlbaAsca/realtime-fraud-pipeline) · streaming en tiempo real
Fraude con tarjetas detectado mientras ocurre: **Kafka (KRaft) → Kafka Streams → alertas y panel en vivo por SSE**, con
ventanas por *event time*, reglas con estado, exactly-once y DLQ. Se levanta con `docker compose up`; **Testcontainers** contra un Kafka real en el CI.

<a href="https://github.com/AlbaAsca/realtime-fraud-pipeline"><img src="https://github.com/AlbaAsca/realtime-fraud-pipeline/raw/main/docs/img/hero.svg" alt="Realtime Fraud Pipeline: del pago a la alerta en tiempo real con Kafka Streams" width="100%"></a>

### 🧊 [lakehouse-mcp](https://github.com/AlbaAsca/lakehouse-mcp) · lakehouse con un agente de IA (en construcción)
Un lakehouse local que un agente consultará, vigilará y reparará vía **MCP**: **Kafka → Iceberg (Polaris) → DuckDB 2.0**, con
**Java 25 y Spring AI 2**. La infraestructura ya funciona; el agente y las evals con verdad de referencia están en marcha.

<a href="https://github.com/AlbaAsca/lakehouse-mcp"><img src="https://github.com/AlbaAsca/lakehouse-mcp/raw/main/docs/img/architecture.svg" alt="Arquitectura de lakehouse-mcp: eventos en Kafka, tablas Iceberg con Polaris y SeaweedFS, DuckDB, servidor MCP y agente con aprobación humana" width="100%"></a>

### ☕ [WebFluxTaskManager](https://github.com/AlbaAsca/WebFluxTaskManager) · backend Java reactivo
API REST de tareas con **Java 21, Spring Boot 4 y WebFlux** sobre MongoDB reactivo: HATEOAS, errores RFC 9457,
seguridad por roles y **cambios en tiempo real por Server-Sent Events**. Tests con `@WebFluxTest`, `StepVerifier`
y **Testcontainers** contra un MongoDB real en el CI.

<a href="https://github.com/AlbaAsca/WebFluxTaskManager"><img src="https://github.com/AlbaAsca/WebFluxTaskManager/raw/main/docs/img/hero.svg?v=2" alt="WebFlux Task Manager: lo que cambia un usuario lo ven todos al instante" width="100%"></a>

### 📈 [store-sales-forecasting](https://github.com/AlbaAsca/store-sales-forecasting) · series temporales en Kaggle
Previsión de 1.782 series con validación temporal honesta: **0,45751 → 0,38839 RMSLE (−15 %)** en 10 versiones.
45 ideas probadas como experimentos con el criterio fijado antes de medir, también las 30 que no entraron.

<a href="https://github.com/AlbaAsca/store-sales-forecasting"><img src="https://github.com/AlbaAsca/store-sales-forecasting/raw/main/docs/img/hero.svg?v=2" alt="store-sales-forecasting: de la idea al backtest, el holdout y Kaggle, de 0,45751 a 0,38839 RMSLE" width="100%"></a>

### 🤖 [agent-board](https://github.com/AlbaAsca/agent-board) · un equipo de agentes de IA sobre un kanban
Consultor, arquitecto, desarrollador, tester…: cada tarea guarda el tiempo estimado frente al real y el panel calibra
las estimaciones.

<a href="https://github.com/AlbaAsca/agent-board"><img src="https://github.com/AlbaAsca/agent-board/raw/main/docs/panel.png?v=2" alt="Panel de agent-board: agentes, cola de tareas y kanban con tiempo estimado frente a real" width="100%"></a>

#### 🧰 Más
| Proyecto | Qué hace |
|---|---|
| [agent-project-template](https://github.com/AlbaAsca/agent-project-template) | Desarrollo autónomo con agentes: orquestador → implementer → reviewer, TDD estricto y CI |
| [til](https://github.com/AlbaAsca/til) | Notas cortas de lo que aprendo cada día |
| floorplan-studio *(privado, demo pronto)* | Del plano a la estancia amueblada: paredes, escala por OCR e imagen con IA local |

<table><tr><td valign="top" width="50%">

#### 🔨 Trabajo reciente
<!-- recent_work starts -->
- **[aws-data-pipeline](https://github.com/AlbaAsca/aws-data-pipeline)** — [docs: add real AWS bill for the phase 2 and 3 deployments](https://github.com/AlbaAsca/aws-data-pipeline/commit/77e7f2df588d56c63e2179cd009c827cd11c5416) · 2026-12-07
- **[lakehouse-mcp](https://github.com/AlbaAsca/lakehouse-mcp)** — [Merge pull request #1 from AlbaAsca/release/0.1.0](https://github.com/AlbaAsca/lakehouse-mcp/commit/746048606c617a6d40d038dc85e207ec8972283e) · 2026-11-08
- **[geonavidad](https://github.com/AlbaAsca/geonavidad)** — [Conexión robusta: reintentos al enviar y reconexión con r…](https://github.com/AlbaAsca/geonavidad/commit/637ef299a046e593b5d7666ba07b02c5d949d448) · 2026-11-23
- **[agent-board](https://github.com/AlbaAsca/agent-board)** — [docs: add operating and token lessons from lakehouse-mcp](https://github.com/AlbaAsca/agent-board/commit/d3b7fcff3aa3532ba01aae4073cd40989851eabb) · 2026-11-07
- **[store-sales-forecasting](https://github.com/AlbaAsca/store-sales-forecasting)** — [fix: restore moving packets in hero banner](https://github.com/AlbaAsca/store-sales-forecasting/commit/06bb0a60ae074f09ea85e2edf924b656e7a0f8d2) · 2026-11-02
<!-- recent_work ends -->

</td><td valign="top" width="50%">

#### 📝 Aprendido hoy ([todo](https://github.com/AlbaAsca/til))
<!-- til starts -->
- [Un holdout local es una alarma, no un veredicto](https://github.com/AlbaAsca/til/blob/main/ml/holdout-local-no-es-veredicto.md) · 2026-11-01
- [`linear_tree` en LightGBM extrapola… también lo que no debe](https://github.com/AlbaAsca/til/blob/main/ml/linear-tree-extrapola-temporadas.md) · 2026-11-01
- [Usar mplcyberpunk con matplotlib ≥ 3.11](https://github.com/AlbaAsca/til/blob/main/python/mplcyberpunk-con-matplotlib-311.md) · 2026-11-01
- [Borrar datos privados de todo el historial de git](https://github.com/AlbaAsca/til/blob/main/git/borrar-datos-privados-del-historial.md) · 2026-10-14
<!-- til ends -->

</td></tr></table>

<p align="center">
  <a href="https://www.linkedin.com/in/alba-ascaso-laguna-936949193/"><img src="https://img.shields.io/badge/LinkedIn-Alba%20Ascaso-24283B?style=for-the-badge&logo=linkedin&logoColor=7AA2F7" alt="LinkedIn"></a>
  <a href="mailto:albaasca@gmail.com"><img src="https://img.shields.io/badge/Email-albaasca%40gmail.com-24283B?style=for-the-badge&logo=gmail&logoColor=BB9AF7" alt="Email"></a>
</p>

<sub>🇬🇧 Data Engineer & Java backend developer (5+ yrs), Spain, remote. AWS Certified Cloud Practitioner and AI Practitioner. Data pipelines, Spring Boot services and AI agent teams that ship with TDD and CI. Featured: a real-time fraud detection pipeline (Kafka Streams, Spring Boot), a reactive Java 21 / Spring Boot 4 WebFlux API with real-time SSE, an end-to-end AWS data pipeline (Lambda, S3, dbt + DuckDB, Terraform, GitHub OIDC; built on LocalStack, < $0.01 on real AWS) and time-series forecasting on Kaggle Store Sales (RMSLE 0.457 → 0.388) with honest backtesting.</sub>
