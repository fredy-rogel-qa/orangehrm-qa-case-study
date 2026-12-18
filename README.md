# QA Case Study: OrangeHRM (Módulo PIM — Add Employee)

Caso de estudio práctico de Aseguramiento de Calidad (QA) diseñado bajo estándares de **QA Senior**, enfocado en pruebas basadas en riesgo, diseño formal de casos de prueba, criterios objetivos de salida y trazabilidad de defectos en **Jira Cloud**.

## 🎯 Objetivo y Alcance
Evaluar la calidad funcional, integridad de datos y validaciones de entrada del módulo de registro de empleados (`PIM -> Add Employee`) en la plataforma demo de **OrangeHRM**, priorizando los escenarios de mayor impacto en el negocio.

## 📂 Documentación incluida
- [01 — Estrategia de Pruebas y Gestión de Riesgos](docs/01-test-strategy-risk.md): Matriz de riesgos (Probabilidad × Impacto) y criterios de entrada/salida (*Entry & Exit Criteria*).
- [02 — Diseño de Pruebas: Partición de Equivalencia y Valores Límite](docs/02-test-design-bva-ep.md): Aplicación de técnicas formales de caja negra (EP y BVA) en campos críticos (`First Name`, `Password`, `Employee Photo`).
- [03 — Matriz de Trazabilidad](docs/03-traceability-matrix.md): Relación entre riesgos, casos de prueba y seguimiento de defectos en Jira Cloud.
- [Matriz de Casos de Prueba (CSV)](test-cases/TC-PIM-addEmployee.csv): 8 casos de prueba (positivos, negativos y límite).

## 🛠️ Herramientas y Trazabilidad
- **Sistema bajo prueba (SUT):** OrangeHRM Demo (`PIM / addEmployee`)
- **Gestión y trazabilidad de defectos:** Jira Cloud (tablero Scrum e incidencia **`TIC-002`** — *pendiente de capturar evidencia*).
- **Control de versiones y portafolio:** GitHub (`fredy-rogel-qa`)
