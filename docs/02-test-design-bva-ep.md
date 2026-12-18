# Diseño de Pruebas: Partición de Equivalencia y Valores Límite

## 1. Campo `First Name` (Requerido, máx. 30 caracteres)
- **Partición válida:** Texto alfabético normal (`"Fredy"`).
- **Particiones inválidas:** Vacío (`""`), solo espacios (`"   "`), caracteres inválidos/especiales no permitidos.
- **Valores límite (BVA):**
  - **0 caracteres** (`""`) -> Debe rechazar y mostrar mensaje obligatorio.
  - **1 carácter** (`"A"`) -> Debe aceptar (límite inferior válido).
  - **30 caracteres** -> Debe aceptar (límite superior válido).
  - **31 caracteres** -> Debe rechazar por exceder el máximo permitido.

## 2. Campo `Password` (Al activar *Create Login Details*, mín. 7 caracteres)
- **Partición válida:** Cumple longitud mínima y reglas de complejidad exigidas por el sistema.
- **Particiones inválidas:** No cumple complejidad (ej. falta mayúscula, número o carácter especial) o `Confirm Password` no coincide.
- **Valores límite (BVA):**
  - **6 caracteres** -> Debe rechazar (debajo del mínimo).
  - **7 caracteres** -> Debe aceptar si cumple reglas de complejidad (límite inferior válido).

## 3. Campo `Employee Photo` (Opcional, formatos de imagen, máx. 1 MB)
- **Partición válida:** Imagen en formato permitido (`.jpg`, `.png`, `.gif`) hasta 1 MB.
- **Particiones inválidas:** Extensión no permitida (`.pdf`, `.exe`) o tamaño mayor a 1 MB.
- **Valores límite (BVA):**
  - Archivo justo por debajo de 1 MB (ej. `990 KB`) -> Aceptado.
  - Archivo ligeramente superior a 1 MB (ej. `1.05 MB`) -> Rechazado.
