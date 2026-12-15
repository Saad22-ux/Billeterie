# FlashTicket Cloud — Plataforma de Venta Flash de Entradas

Aplicación Nativa de la Nube (*Cloud-Native Application*) basada en una arquitectura desacoplada de microservicios con **Java / Spring Boot (Maven)**, **Redis** y **PostgreSQL**, diseñada para gestionar picos extremos de concurrencia en la venta de entradas para eventos de alta demanda.

---

## 1. Descripción del Dominio y Casos de Uso

### Problemática de Negocio
En las ventas flash de entradas (conciertos, festivales o eventos deportivos), miles de usuarios intentan adquirir un número limitado de plazas en cuestión de segundos. Una arquitectura monolítica tradicional sufre cuellos de botella en la base de datos y expone el sistema al riesgo de **sobreventa (*overbooking*)**, asignando una misma entrada a múltiples compradores simultáneos.

### Solución Arquitectónica
El sistema desacopla la gestión del catálogo y el cálculo de precios de la gestión transaccional de reservas mediante dos microservicios independientes:
* **`catalog-service`:** administra los eventos, el inventario disponible y calcula **tarifas dinámicas en tiempo real** aplicando recargos configurables cuando la ocupación supera ciertos umbrales (por ejemplo, +20 % al superar el 80 % del aforo).
* **`reservation-service`:** gestiona el ciclo de vida de la compra mediante un patrón de reserva en dos fases. Utiliza **Redis** para ejecutar bloqueos atómicos temporales (TTL de 5 minutos) que garantizan la exclusividad de la plaza durante el pago, y **PostgreSQL** para consolidar de forma permanente las entradas confirmadas.

### Casos de Uso Principales
1. **Publicación de evento y reglas de tarifa:** un organizador registra un evento definiendo su aforo total, precio base y umbral de incremento dinámico.
2. **Consulta de disponibilidad en tiempo real:** un comprador consulta el catálogo y obtiene las plazas restantes junto con el precio vigente calculado dinámicamente.
3. **Bloqueo temporal de plaza (5 minutos):** un comprador inicia la reserva y obtiene un token único (`lockToken`) que reserva su plaza en caché distribuida mientras completa el pago.
4. **Confirmación de reserva y emisión de entrada:** antes de expirar el TTL, el comprador confirma la operación, persistiendo la entrada en PostgreSQL y descontando el inventario en el catálogo.

---

## 2. Justificación Teórica: NIST SP 800-145

El diseño de **FlashTicket Cloud** aprovecha las cinco características esenciales del modelo Cloud definidas por el estándar **NIST SP 800-145**:

1. **Autoservicio bajo demanda (*On-demand self-service*):** los entornos de ejecución de los microservicios Spring Boot y las instancias de Redis y PostgreSQL se aprovisionan de manera automatizada mediante contenedores e Infraestructura como Código (IaC), sin requerir intervención humana del proveedor de nube.
2. **Acceso amplio a la red (*Broad network access*):** toda la lógica de negocio se expone mediante API REST estándar sobre HTTPS con intercambio de mensajes JSON, permitiendo el consumo transparente desde navegadores web, aplicaciones móviles y sistemas externos.
3. **Asignación común de recursos (*Resource pooling*):** los recursos físicos de cómputo (CPU, memoria RAM) y almacenamiento del proveedor Cloud se comparten dinámicamente bajo un modelo multiusuario entre las distintas réplicas de los microservicios y los motores de datos.
4. **Rápida elasticidad (*Rapid elasticity*):** constituye la característica crítica del dominio. Ante el inicio programado de una venta flash, el sistema escala horizontalmente de forma automática aumentando el número de réplicas de `reservation-service` y `catalog-service` para absorber la ráfaga de peticiones, liberando dichos recursos cuando la demanda vuelve a niveles normales.
5. **Servicio medido (*Measured service*):** el consumo de infraestructura (tiempo de CPU, memoria asignada a Redis, operaciones de lectura/escritura en PostgreSQL y ancho de banda) se monitoriza y contabiliza de forma granular, permitiendo vincular directamente el coste operativo con el volumen de entradas procesadas.

---

## 3. Mapeo de Actores e Impacto Económico: NIST SP 500-292

De acuerdo con la arquitectura de referencia **NIST SP 500-292**, se identifican los cinco roles principales en el ecosistema del proyecto:

| Rol NIST SP 500-292 | Actor en FlashTicket Cloud | Responsabilidad en el Sistema |
| :--- | :--- | :--- |
| **Consumidor (*Cloud Consumer*)** | Equipo de desarrollo / Plataforma FlashTicket (y organizadores/compradores finales) | Despliega, configura y opera los microservicios sobre la nube; los usuarios finales consumen las funcionalidades vía API. |
| **Proveedor (*Cloud Provider*)** | Proveedor de infraestructura Cloud (ej. AWS, Google Cloud, Azure) | Suministra la infraestructura virtualizada, el orquestador de contenedores, la red y los servicios gestionados de bases de datos. |
| **Intermediario (*Cloud Broker*)** | Pasarela de API (*API Gateway*) y servicios externos integrados (ej. pasarela de pago) | Actúa como capa de intermediación, enrutamiento, balanceo de carga y agregación entre los clientes y los servicios internos o externos. |
| **Auditor (*Cloud Auditor*)** | Entidad externa de certificación / Herramientas de auditoría y cumplimiento | Evalúa de forma independiente la seguridad, el cumplimiento normativo (RGPD en datos de compradores) y el cumplimiento de los SLA. |
| **Operador (*Cloud Carrier*)** | Proveedores de servicios de Internet (ISP) y redes de telecomunicaciones | Proporciona la conectividad y el transporte de datos de baja latencia entre los dispositivos de los compradores y los centros de datos Cloud. |

### Análisis del Impacto Económico
En una infraestructura tradicional local (*on-premise*), la organización debería adquirir y mantener durante todo el año servidores dimensionados para soportar el pico máximo de una venta flash, manteniendo más del 90 % de la capacidad ociosa en periodos valle (alto gasto de capital o **CAPEX**). 

Al adoptar una arquitectura nativa de la nube con elasticidad rápida y servicio medido, el modelo financiero se transforma en un gasto operativo variable (**OPEX**): la plataforma opera con recursos mínimos en reposo y escala únicamente durante las ventanas críticas de venta, optimizando el coste unitario por entrada vendida y eliminando riesgos de caída por saturación.

---

## 4. Arquitectura de Referencia

El sistema sigue un patrón de microservicios desacoplados con comunicación síncrona vía REST/JSON y almacenamiento especializado según la naturaleza de los datos:

```mermaid
flowchart LR
    Client([Cliente Web / Móvil]) -->|HTTPS / REST JSON| GW[API Gateway / Load Balancer]

    subgraph Cloud_Cluster [Entorno Cloud - Microservicios Spring Boot]
        GW -->|/api/v1/events| CatSvc["catalog-service<br/>Spring Boot + Maven"]
        GW -->|/api/v1/reservations| ResSvc["reservation-service<br/>Spring Boot + Maven"]
        ResSvc -->|"HTTP / REST JSON<br/>Verificar y descontar aforo"| CatSvc
    end

    subgraph Data_Layer [Capa de Persistencia y Caché]
        CatSvc -->|JDBC / TCP| PG[(PostgreSQL<br/>Eventos y Entradas)]
        ResSvc -->|JDBC / TCP| PG
        CatSvc -->|RESP / TCP| Redis[(Redis<br/>Caché de tarifas)]
        ResSvc -->|"RESP / TCP<br/>Bloqueos atómicos TTL 5m"| Redis
    end
```

### Componentes y Protocolos
* **`catalog-service` (Puerto 8081):** microservicio Java 21 / Spring Boot encargado del dominio de eventos y cálculo de tarifas dinámicas. Se comunica con PostgreSQL mediante **JDBC/TCP** y con Redis mediante **RESP/TCP**.
* **`reservation-service` (Puerto 8082):** microservicio Java 21 / Spring Boot encargado de la gestión de bloqueos y emisión de entradas. Invoca a `catalog-service` mediante **HTTP/REST** para validar disponibilidad y actualizar el aforo confirmado.
* **Redis:** almacenamiento en memoria utilizado para bloqueos distribuidos atómicos (`SET NX EX 300`) y caché de lectura rápida.
* **PostgreSQL:** base de datos relacional para garantizar durabilidad y consistencia ACID en los eventos creados y las entradas vendidas.

---

## 5. Especificación de la API REST

### Resumen de Endpoints Principales

| Microservicio | Método | Ruta | Descripción | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- |
| `catalog-service` | `POST` | `/api/v1/events` | Crea un nuevo evento con reglas de tarifa dinámica | `201`, `400` |
| `catalog-service` | `GET` | `/api/v1/events` | Lista todos los eventos con su precio actual | `200` |
| `catalog-service` | `GET` | `/api/v1/events/{id}` | Obtiene el detalle, plazas libres y tarifa vigente | `200`, `404` |
| `reservation-service` | `POST` | `/api/v1/reservations/lock` | Bloquea temporalmente una plaza durante 5 minutos | `201`, `404`, `409` |
| `reservation-service` | `POST` | `/api/v1/reservations/confirm` | Confirma la reserva y emite la entrada definitiva | `200`, `410` |

### Ejemplos de Payloads JSON

#### 1. Crear Evento (`POST /api/v1/events`)
**Request:**
```json
{
  "name": "Festival Electrónica Madrid 2026",
  "eventDate": "2026-07-18T21:00:00Z",
  "totalCapacity": 500,
  "basePrice": 45.00,
  "dynamicThresholdPercent": 80,
  "surgeMultiplier": 1.25
}
```
**Response (`201 Created`):**
```json
{
  "id": "evt-98a1b2c3",
  "name": "Festival Electrónica Madrid 2026",
  "availableSeats": 500,
  "currentPrice": 45.00,
  "status": "ACTIVE"
}
```

#### 2. Bloquear Plaza (`POST /api/v1/reservations/lock`)
**Request:**
```json
{
  "eventId": "evt-98a1b2c3",
  "userId": "usr-4410",
  "seatNumber": "A-14"
}
```
**Response (`201 Created`):**
```json
{
  "lockToken": "lck-7f8e9d0c-1122-4455",
  "eventId": "evt-98a1b2c3",
  "seatNumber": "A-14",
  "lockedPrice": 45.00,
  "expiresInSeconds": 300
}
```

#### 3. Confirmar Reserva (`POST /api/v1/reservations/confirm`)
**Request:**
```json
{
  "lockToken": "lck-7f8e9d0c-1122-4455",
  "paymentReference": "pay-ok-998877"
}
```
**Response (`200 OK`):**
```json
{
  "ticketId": "tkt-2026-000142",
  "eventId": "evt-98a1b2c3",
  "seatNumber": "A-14",
  "finalPrice": 45.00,
  "status": "CONFIRMED"
}
```

---

## 6. Estrategia de Ramas y Convención de Commits

### Estrategia de Ramas
* **`main`:** rama principal estable con las entregas correspondientes a cada hito validado.
* **`develop`:** rama de integración donde se unifican los avances antes de pasar a `main`.
* **Ramas de trabajo (`feat/*`, `fix/*`, `docs/*`):** creadas desde `develop` para cada Historia de Usuario o tarea técnica e integradas mediante *Pull Request*.

### Convención de Commits Semánticos
Todos los commits siguen el formato `<tipo>: <descripción breve>`:
* `feat:` nueva funcionalidad de negocio.
* `fix:` corrección de errores.
* `docs:` creación o actualización de documentación (`README.md`, plantillas, diagramas).
* `chore:` configuración de proyecto, Maven o `.gitignore`.
* `refactor:` mejora interna de código sin cambios funcionales.
* `test:` incorporación o ajuste de pruebas automatizadas.