# Compás · Gestión de una academia de baile

**Proyecto individual · Junio – julio de 2026 · Desarrollo Full Stack**

Desarrollé la interfaz, la API y el modelo de datos para una academia de baile. La aplicación reúne ventas, matrículas, asistencia y seguimiento de pagos en tres portales. Se probó con usuarios de la academia y quedó pendiente el despliegue permanente.

## Arquitectura

```mermaid
flowchart LR
    A[Administración] --> W[React y Tailwind CSS]
    B[Alumnos] --> W
    C[Profesores] --> W
    W --> S[Spring Security y JWT]
    S --> R[API REST en Spring Boot]
    R --> M[Servicios de negocio]
    M --> J[Spring Data JPA]
    J --> P[(PostgreSQL)]
```

## Cómo se decide una matrícula

1. El servicio consulta las matrículas activas del horario elegido y las compara con el cupo disponible.
2. El repositorio busca coincidencias con las clases que el alumno ya tiene asignadas.
3. Si no hay vacantes o hay un cruce, el servicio rechaza la inscripción. Las validaciones forman parte del flujo transaccional de matrícula.

## Alcance técnico

- **Backend.** Organicé 54 operaciones HTTP en 17 controladores de Spring Boot con Java 21. El modelo de persistencia incluye 13 entidades JPA.
- **Acceso.** Implementé autenticación con JWT, permisos por rol y protección de contraseñas mediante BCrypt.
- **Pagos.** El sistema registra y permite revisar pagos. El procesamiento de cobros por una pasarela externa quedó fuera del alcance.

[Volver al perfil](https://github.com/Lab-Nyx)
