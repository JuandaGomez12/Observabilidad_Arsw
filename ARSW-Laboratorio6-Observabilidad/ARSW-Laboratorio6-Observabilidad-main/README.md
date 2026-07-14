# Laboratorio 6 Observabilidad

*Autor: Juan David Gomez Cuellar*
---

## Paso 5. Requisitos previos

Comprobar que estén instaladas las versiones necesarias de Docker, Docker Compose, Java y Maven.

```
docker --version
docker compose version
java --version
mvn --version
```

## Paso 6. Estructura del proyecto

```
ARSW-Laboratorio6-Observabilidad
│
├── docker-compose.yml
├── prometheus/prometheus.yml
├── loki/loki-config.yml
├── promtail/promtail-config.yml
└── app/observability-demo
```

## Paso 7. Creación de la aplicación Spring Boot

Se crea un proyecto Maven con Java 17, incluyendo las dependencias de Web, Actuator, Micrometer Prometheus y Validation.

## Paso 8. Configuración de Spring Boot Actuator

Se ajusta el archivo `application.yml` habilitando los endpoints `health, info, metrics, prometheus`.

## Paso 9. Controlador de prueba (`OrderController`)

Se definen los siguientes endpoints: `POST /orders`, `GET /orders/{id}`, `GET /orders/simulate-latency`, `GET /orders/simulate-error`.

## Paso 10. Manejador global de errores (`GlobalExceptionHandler`)

## Paso 11. Prueba inicial de la aplicación

```
mvn spring-boot:run
curl http://localhost:8081/actuator/health
curl http://localhost:8081/actuator/prometheus
```

## Paso 12. Generación de tráfico

```
curl -X POST http://localhost:8081/orders -H "Content-Type: application/json" -d '{"customerId":"CUS-01","total":120000}'
curl http://localhost:8081/orders/ORD-1001
curl http://localhost:8081/orders/simulate-latency
curl http://localhost:8081/orders/simulate-error
```

## Paso 13. Configuración de Prometheus

En `prometheus/prometheus.yml` se define la configuración de scraping dirigida a `host.docker.internal:8081`.

## Paso 14. Configuración de Loki

`loki/loki-config.yml`

## Paso 15. Configuración de Promtail

`promtail/promtail-config.yml`

## Paso 16. Docker Compose del entorno

```
docker compose up -d
docker ps
```

## Paso 17. Verificación de Prometheus

Se accede a `http://localhost:9091` → **Status → Targets** → se verifica que el target `observability-demo` figure como **UP**.

**Evidencia:**

![alt text](image-1.png)

## Paso 18. Consultas básicas en Prometheus

- `up`
- `http_server_requests_seconds_count`
- `jvm_memory_used_bytes`
- `orders_created_total`
- `orders_failed_total`

## Paso 19. Ingreso a Grafana

`http://localhost:3000` — admin / admin

## Paso 20. Configurar Prometheus como fuente de datos

URL: `http://prometheus:9090`

## Paso 21. Configurar Loki como fuente de datos

URL: `http://loki:3100`

## Paso 22. Construcción del dashboard

**Nombre:** `ARSW - Observabilidad de Microservicios`

| Panel | Consulta | Tipo |
|---|---|---|
| 1. Disponibilidad del servicio | `up{job="observability-demo"}` | Stat |
| 2. Peticiones HTTP agrupadas por endpoint | `sum by (uri, method, status) (rate(http_server_requests_seconds_count[1m]))` | Time series |
| 3. Tiempo de respuesta promedio | `sum(rate(http_server_requests_seconds_sum[1m])) / sum(rate(http_server_requests_seconds_count[1m]))` | Time series |
| 4. Fallos HTTP 500 | `sum(rate(http_server_requests_seconds_count{status="500"}[1m]))` | Time series |
| 5. Total de pedidos generados | `orders_created_total` | Stat |
| 6. Total de pedidos con error | `orders_failed_total` | Stat |
| 7. Consumo de memoria JVM | `sum(jvm_memory_used_bytes{application="observability-demo"})` | Time series |
| 8. Consumo de CPU | `process_cpu_usage{application="observability-demo"}` | Time series |

**Evidencia:**

![alt text](image-2.png)

## Paso 23. Exploración de logs con Loki

```
{job="observability-demo"}
{job="observability-demo"} |= "ERROR"
{job="observability-demo"} |= "Pedido"
{job="observability-demo"} |= "latencia"
```

**Evidencia:**

![alt text](image-3.png)

![alt text](image-6.png)

![alt text](image-4.png)

![alt text](image-5.png)

## Paso 24. Simulación de incidentes

### Incidente 1: incremento de errores

```
curl http://localhost:8081/orders/simulate-error
```

**Evidencia (panel de errores + logs):**

Panel 4:
![alt text](image-7.png)

Panel 6:
![alt text](image-8.png)

![alt text](image-9.png)

**Preguntas:**

- ¿Qué endpoint generó errores?

/orders/simulate-error

- ¿Qué métrica permitió detectarlo?

El contador acumulado `orders_failed_total`, junto con la tasa de `http_server_requests_seconds_count{status="500"}` visible en el Panel 4.

- ¿Qué log permitió explicar el error?

Los registros de nivel ERROR generados por `OrderController` ("Error simulado en el servicio de pedidos") y por `GlobalExceptionHandler` ("Excepción controlada por el manejador global"), que evidencian tanto el punto donde se originó el fallo como la forma en que fue gestionado.

---

### Incidente 2: incremento de latencia

```
curl http://localhost:8081/orders/simulate-latency
```

**Evidencia (panel de latencia + logs):**

Panel 3:
![alt text](image-10.png)

![alt text](image-11.png)

**Preguntas:**

- ¿Qué métrica cambió?

El tiempo de respuesta promedio (Panel 3), obtenido mediante `sum(rate(http_server_requests_seconds_sum[1m])) / sum(rate(http_server_requests_seconds_count[1m]))`.

- ¿Qué endpoint parece más lento?

/orders/simulate-latency

- ¿Qué log confirma la latencia artificial?

Los mensajes de nivel WARN generados por `OrderController`, con el texto "Simulando latencia artificial de X ms".

---

### Incidente 3: creación de pedidos

```
curl -X POST http://localhost:8081/orders -H "Content-Type: application/json" -d '{"customerId":"CUS-01","total":120000}'
```

**Evidencia (panel de solicitudes/pedidos + logs):**

Panel 2:
![alt text](image-12.png)

Panel 5:
![alt text](image-13.png)

![alt text](image-14.png)

**Preguntas:**

- ¿Qué métrica evidencia actividad de negocio?

`orders_total` (Panel 5), ya que corresponde a una métrica de negocio y no meramente técnica: refleja pedidos reales concretados y no solo el volumen de tráfico HTTP.

- ¿Qué log permite rastrear un pedido específico?

El mensaje "Pedido creado correctamente. orderId=..." incluye el identificador UUID propio de cada pedido, lo que hace posible su trazabilidad individual.

- ¿Qué información adicional agregarías para mejorar trazabilidad?

Incorporar un `traceId` o `correlationId` único generado al inicio de cada solicitud y propagado a través de todos los registros asociados a ese pedido.

---

## Paso 27. Diseño de alertas

| Alerta | Condición |
|---|---|
| Caída del servicio | `up{job="observability-demo"} == 0` |
| Fallos HTTP 500 | `sum(rate(http_server_requests_seconds_count{status="500"}[1m])) > 0` |
| Latencia elevada | `(sum(rate(http_server_requests_seconds_sum[1m])) / sum(rate(http_server_requests_seconds_count[1m]))) > 1` |

**Evidencia:**

![alt text](image-15.png)

---

## Actividad 1. Diagnóstico de observabilidad


| Campo | Respuesta |
|---|---|
| Incidente observado | Incremento súbito de respuestas HTTP 500 al invocar `/orders/simulate-error` |
| Métrica afectada | `orders_failed_total` y `sum(rate(http_server_requests_seconds_count{status="500"}[1m]))` |
| Logs relacionados | Registros `ERROR` de `OrderController` ("Error simulado en el servicio de pedidos") y de `GlobalExceptionHandler` ("Excepción controlada por el manejador global") |
| Endpoint involucrado | `GET /orders/simulate-error` |
| Posible causa | Una excepción de negocio (`IllegalStateException`) lanzada de manera deliberada durante el flujo de creación de pedidos |
| Impacto para el usuario | El usuario obtiene un HTTP 500 en lugar de la confirmación esperada; la operación de negocio no llega a completarse |
| Acción correctiva propuesta | Investigar la causa raíz de la excepción e implementar un manejo diferenciado según el tipo de error (validaciones, reintentos, mensajes claros al cliente) |
| Alerta que debería existir | `sum(rate(http_server_requests_seconds_count{status="500"}[1m])) > 0` — se activa desde el primer error detectado, sin necesidad de esperar un umbral alto |

## Actividad 2. Diseño de dashboard

| Nombre del panel | Fuente de datos | Consulta | Qué permite analizar | Decisión técnica que soporta |
|---|---|---|---|---|
| Disponibilidad del servicio | Prometheus | `up{job="observability-demo"}` | Confirmar si el servicio puede ser consultado | Si el valor es 0, se debe revisar o reiniciar el servicio antes de tomar cualquier otra medida |
| Peticiones por endpoint | Prometheus | `sum by (uri, method, status) (rate(http_server_requests_seconds_count[1m]))` | Identificar qué endpoints concentran mayor tráfico y con qué códigos de estado | Definir prioridades de optimización o escalado en los endpoints más demandados |
| Tiempo de respuesta promedio | Prometheus | `sum(rate(http_server_requests_seconds_sum[1m])) / sum(rate(http_server_requests_seconds_count[1m]))` | Medir el rendimiento general del servicio | Detectar una degradación de desempeño antes de que impacte al usuario final |
| Fallos HTTP 500 | Prometheus | `sum(rate(http_server_requests_seconds_count{status="500"}[1m]))` | Cuantificar la tasa de errores internos del servidor | Disparar una investigación inmediata si se supera un umbral tolerable |
| Pedidos creados | Prometheus | `orders_total` | Dimensionar el volumen real de actividad de negocio | Verificar que el flujo principal del negocio siga operando más allá de la disponibilidad técnica |
| Pedidos fallidos | Prometheus | `orders_failed_total` | Cuantificar cuántas operaciones de negocio están fallando | Distinguir entre errores técnicos generales y errores que afectan directamente al negocio |
| Memoria JVM | Prometheus | `sum(jvm_memory_used_bytes{application="observability-demo"})` | Monitorear el consumo de memoria del proceso | Anticipar ajustes de heap o detectar posibles fugas de memoria |
| Uso de CPU | Prometheus | `process_cpu_usage{application="observability-demo"}` | Evaluar la carga de procesamiento del servicio | Determinar si se requiere escalado horizontal o vertical |

## Actividad 3. Observabilidad en arquitectura de e-commerce

Servicios involucrados: `order-service`, `payment-service`, `inventory-service`, `notification-service`, `shipping-service`.

- **Métricas relevantes por servicio:**
  - `order-service`: pedidos creados y cancelados, tiempo total de procesamiento del pedido
  - `payment-service`: pagos aprobados y rechazados, latencia de la pasarela de pago externa, proporción de timeouts
  - `inventory-service`: tiempo de consulta y reserva de stock, número de productos consultados sin disponibilidad
  - `notification-service`: notificaciones enviadas y fallidas, tiempo de entrega
  - `shipping-service`: guías generadas, tiempo requerido para su generación
- **Logs que deberían capturarse:**
  - Registro de inicio y finalización de cada transacción crítica (creación de orden, cobro, reserva de inventario)
  - Todo rechazo o error de pago, indicando el motivo puntual
  - Fallos de comunicación entre servicios (timeouts, conexiones rechazadas)
  - Cada cambio de estado del pedido (creado → pagado → despachado → entregado)
- **Trazas necesarias:**
  - Traza completa por pedido a lo largo de `order-service → payment-service → inventory-service → shipping-service → notification-service`, que permita ubicar en qué servicio se concentra la mayor latencia o el fallo
- **Alertas recomendadas:**
  - Indisponibilidad de cualquiera de los cinco servicios (`up == 0`)
  - Proporción de pagos rechazados por encima de un umbral anómalo
  - Latencia elevada en `payment-service` (posible indicio de problemas con la pasarela externa)
  - Crecimiento sostenido de la cola de notificaciones fallidas sin reintento
- **Dashboards requeridos:**
  - Uno de salud general de los cinco servicios (disponibilidad, CPU, memoria)
  - Uno orientado al negocio: pedidos por estado, ingresos, tasa de conversión
  - Uno dedicado a pagos (aprobados, rechazados, latencia de la pasarela)
- **Indicadores de negocio:**
  - Cantidad de pedidos completados exitosamente por hora
  - Tasa de abandono de carrito o de fallos durante el checkout
  - Volumen de ingresos procesados
- **Indicadores técnicos:**
  - Latencia p95/p99 por servicio
  - Proporción de errores 5xx por servicio
  - Consumo de CPU, memoria y conexiones a base de datos

**Preguntas:**

- ¿Qué señales permitirían detectar un problema en pagos?
  Un incremento en la tasa de pagos rechazados, un aumento de latencia hacia la pasarela externa, y registros de error específicos (timeout, fondos insuficientes, tarjeta rechazada).
- ¿Qué señales permitirían detectar lentitud en inventario?
  Un aumento en el tiempo de respuesta de las consultas o reservas de stock, junto con trazas donde `inventory-service` acapare la mayor parte del tiempo dentro del flujo completo del pedido.
- ¿Qué señales permitirían saber si las notificaciones fallan?
  Un contador de notificaciones fallidas en aumento, registros de error al intentar el envío (proveedor de email/SMS caído), y la ausencia de logs de confirmación de entrega donde deberían existir.
- ¿Qué métrica usarías para medir disponibilidad?
  `up{job="<servicio>"}` para cada servicio, o el porcentaje de tiempo en estado UP respecto al tiempo total (uptime %).
- ¿Qué métrica usarías para medir experiencia del usuario?
  La latencia de extremo a extremo del flujo completo de compra (desde que el cliente confirma la orden hasta que recibe la confirmación), medida a través de trazas distribuidas en lugar de la latencia aislada de un solo servicio.

---

