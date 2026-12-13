# Clínica Vitalis · Seguridad e integridad de datos

**Proyecto académico grupal · Agosto – septiembre de 2026 · Clínica simulada**

Me encargué del diseño y la implementación de la base de datos en PostgreSQL. El modelo cubre citas, hospitalización, dispensación de medicamentos y auditoría.

## Controles por operación

```mermaid
flowchart TD
    A[Operaciones clínicas] --> B[Acceso a datos]
    A --> C[Reservas y horarios]
    A --> D[Dispensación]
    A --> E[Auditoría]
    B --> F[Políticas por fila]
    C --> G[Exclusión de intervalos con GiST]
    D --> H[Bloqueo del lote y validación de stock]
    E --> I[Cadena de hashes SHA-256]
```

## Casos que guiaron el diseño

| Situación | Decisión técnica |
|---|---|
| Dos usuarios necesitan consultar conjuntos distintos de pacientes | Definí siete políticas de seguridad por fila (RLS) para pacientes, historias clínicas e ingresos. |
| Dos citas coinciden en un consultorio | Definí cuatro restricciones de exclusión GiST para citas médicas, consultorios, horarios y ocupación de camas. |
| Dos operaciones necesitan el mismo lote de medicamentos | Bloqueé la fila del lote durante la transacción y validé que el medicamento coincidiera con la receta, tuviera vigencia y contara con existencias suficientes. |
| Dos procesos agregan entradas de auditoría a la vez | Coordiné las escrituras con un bloqueo transaccional para conservar el orden de la cadena. |

## Alcance de la auditoría

Cada entrada incorpora una referencia al hash anterior. Una función de verificación permite detectar inconsistencias en la cadena. Este control complementa los permisos de acceso. Por sí solo no garantiza la inmutabilidad del historial.

[Volver al perfil](https://github.com/Lab-Nyx)
