<p align="center">
  <img src="./assets/header.svg" alt="Gabriel León Cangalaya: Data Engineering, Calidad y Gobierno de Datos" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/gabriel-leon-cangalaya/"><img src="https://img.shields.io/badge/LinkedIn-Gabriel_León-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:gabriel_leon3@usmp.pe"><img src="https://img.shields.io/badge/Email-gabriel__leon3%40usmp.pe-1E293B?style=flat-square&logo=maildotru&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/GabouLC/kipu-data-gate/actions/workflows/ci.yml"><img src="https://github.com/GabouLC/kipu-data-gate/actions/workflows/ci.yml/badge.svg" alt="Kipu DataGate CI"/></a>
</p>

Trabajo como practicante de ingeniería y gobierno de datos en Lima y estudio Ingeniería de Computación y Sistemas en la USMP (Ciclo IX). Mi día a día gira alrededor de que los datos lleguen limpios, trazables y con reglas verificables antes de usarse en reportes o decisiones de negocio.

En mis proyectos personales y universitarios uso IA (`Claude Code`, `MCP` y agentes locales) para acelerar documentación, pruebas y revisión de código, siempre con compuertas automáticas en CI y aprobación humana antes del merge.

## Qué estoy construyendo ahora

**[Kipu DataGate (`kipu-data-gate`)](https://github.com/GabouLC/kipu-data-gate)** es mi proyecto público de gobierno de datos como código sobre *KipuShop*, un e-commerce peruano 100 % sintético. Corre a costo USD 0 combinando `DuckDB` + `dbt Core` en local, `BigQuery` Free Tier con Policy Tags en la nube, contratos **ODCS v3.2.0**, linaje por columna (`SQLGlot` → `OpenLineage`) y 3 agentes *human-in-the-loop* que trabajan solo con metadatos para evitar exponer datos personales (alineado a la Ley 29733 / D.S. 016-2024-JUS y la Ley 31814).

## Proyectos con evidencia

| Proyecto | Qué hace y qué se probó | Rol y estado |
| :--- | :--- | :--- |
| **[Kipu DataGate](https://github.com/GabouLC/kipu-data-gate)** | Gobierno de datos como código en GitHub Actions (`Ruff`, `Pytest`, `Gitleaks`, `Dependabot`, `CODEOWNERS`) sobre datos sintéticos de e-commerce (`clientes`, `pedidos`, `pagos`, `envios`). | Autor · En desarrollo (H0–H5) |
| **[Smart-DQ & Privacy Portal (`dq-center`)](https://github.com/GabouLC/dq-center)** | Portal de calidad y privacidad sobre datos sintéticos: 39 reglas y 51 evaluaciones por corte, 92 cortes diarios con paridad `DuckDB`/`BigQuery` y `Firestore`, API en `FastAPI`, interfaz en `Vue 3/TypeScript`, caché resiliente (peor caso 5.6 s en nube) y 9/9 pruebas E2E en `Playwright`. | Data Enabler y Product Owner · USMP |
| **[AgroSmart Insights](https://github.com/equipo2-AgroSmart-Insights/Agrosmart-Insights)** | Plataforma colaborativa donde estuve a cargo del frente DevSecOps y LLMOps: pipelines CI/CD, `CodeQL`, `Gitleaks`, pruebas E2E (`Playwright`) y de carga (`k6`), verificación de *drift* en workflows de `n8n` y evaluaciones automatizadas de IA con `Langfuse`. | Líder DevSecOps / LLMOps · USMP |
| **[pii-detector-seguros](https://github.com/GabouLC/pii-detector-seguros)** | Comparativa práctica en español sobre texto libre sintético para detectar datos personales (`PII`), enfrentando reglas deterministas contra `Microsoft Presidio + spaCy` y `GLiNER`. | Autor · Proyecto personal |
| **[Distributed-Logistics-Platform](https://github.com/GabouLC/Distributed-Logistics-Platform)** | Microservicios para logística post-compra (inventario, pagos y envíos) construidos con `.NET Aspire`, `RabbitMQ` y `Redis`. | Autor · Proyecto personal |

## Herramientas con las que trabajo

- **SQL y datos:** `BigQuery`, `DuckDB`, `PostgreSQL`, `SQL Server`, `Python` (`pandas`, `Faker`, `pytest`), `dbt Core`, `Apache Airflow`, modelado `SCD2`.
- **Calidad y gobierno:** `DAMA-DMBOK2`, contratos `ODCS v3.2.0` (`datacontract-cli`), linaje (`SQLGlot`, `OpenLineage`), detección y enmascaramiento de `PII` (`Presidio`, `GLiNER`, Policy Tags).
- **DevSecOps, LLMOps y desarrollo:** `GitHub Actions`, `Ruff`, `CodeQL`, `Gitleaks`, `Dependabot`, `Docker`, `Playwright`, `k6`, `Langfuse`, `FastAPI`, `Vue 3/TypeScript`, `C# (.NET)`.
