# SmartHome · Control de dispositivos IoT

**Proyecto individual · Noviembre de 2026 – actualidad · Beta local**

Desarrollé una aplicación para enviar órdenes desde Android y consultar el estado de dispositivos físicos. Probé el flujo con un foco inteligente. La demo usa un servidor local y el despliegue permanente está pendiente.

## Recorrido de una orden

```mermaid
sequenceDiagram
    participant A as Android
    participant B as API REST en Spring Boot
    participant P as PostgreSQL
    participant G as Agente Python
    participant D as Dispositivo
    A->>B: Enviar orden con clave de idempotencia
    B->>P: Registrar la orden
    G->>B: Solicitar órdenes pendientes
    B->>P: Reservar trabajo disponible
    B-->>G: Entregar orden
    G->>D: Ejecutar acción
    G->>B: Enviar acuse y lecturas
    B->>P: Registrar resultado
```

## Decisiones de diseño

- **Reintentos.** Si la conexión se interrumpe, la aplicación puede repetir una solicitud. Las claves de idempotencia permiten reconocer el mismo pedido y evitar generar una segunda orden.
- **Concurrencia.** Al retirar trabajo de la cola, SKIP LOCKED permite omitir filas que otro proceso ya está atendiendo. La confirmación del agente registra el resultado por separado.
- **Seguridad.** Revisé la implementación del segundo factor con códigos temporales (TOTP) y las políticas que limitan la frecuencia de las solicitudes a la API.
- **Notificaciones.** Implementé el patrón Transactional Outbox para guardar el evento con la operación de negocio y procesar su envío de forma asíncrona.

## Pruebas y límites

Usé Prometheus y Grafana para observar la beta bajo carga y OpenTelemetry para rastrear solicitudes. El entorno local se saturó durante la prueba. Falta medir de forma reproducible el caudal sostenible, la latencia p95 y la tasa de errores. La integración de Mercado Pago se probó en Sandbox.

[Volver al perfil](https://github.com/Lab-Nyx)
