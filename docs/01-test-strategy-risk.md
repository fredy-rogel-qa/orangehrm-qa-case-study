# Estrategia de Pruebas y Gestión de Riesgos — OrangeHRM (Módulo PIM: addEmployee)

## 1. Objetivo y Alcance
Validar el flujo de registro de empleados (`PIM -> Add Employee`) en OrangeHRM, cubriendo validaciones funcionales, reglas de entrada, integridad de datos, creación de credenciales y carga de archivos, con trazabilidad en Jira Cloud.

## 2. Enfoque de Pruebas Basadas en Riesgo
Priorizamos pruebas según **Probabilidad × Impacto** (escala 1–5), donde un puntaje mayor o igual a 12 exige cobertura exhaustiva y automatización prioritaria:

| ID | Área / Escenario | Riesgo Operativo | Prob. | Imp. | Puntaje | Nivel |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| RSK-01 | Credenciales (`Create Login Details`) | Usuarios creados sin acceso o con contraseñas débiles/desincronizadas | 4 | 5 | 20 | Crítico |
| RSK-02 | `Employee ID` | IDs duplicados o inconsistentes que afecten identificación/planilla | 3 | 5 | 15 | Crítico |
| RSK-03 | `First Name` / `Last Name` | Campos vacíos, solo espacios o caracteres inválidos que rompan registros | 4 | 3 | 12 | Alto |
| RSK-04 | Fotografía de perfil | Subida de archivos no permitidos o que excedan el límite de tamaño | 3 | 3 | 9 | Medio |
| RSK-05 | Botón `Cancel` | Pérdida de navegación o comportamiento confuso al cancelar | 2 | 2 | 4 | Bajo |

## 3. Criterios de Entrada y Salida
- **Entrada:** Ambiente disponible, historia de usuario definida y prueba de humo (*smoke*) funcional.
- **Salida:**
  1. 100% de casos de riesgo **Crítico** y **Alto** ejecutados.
  2. Al menos 95% de casos aprobados.
  3. Cero (0) defectos abiertos de severidad *Blocker/Crítico* o prioridad *Inmediata*.
  4. Defectos restantes documentados y acordados con el equipo.
