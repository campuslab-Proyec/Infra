# CampusLab · Infra

Orquestación con Docker Compose de la plataforma **CampusLab** (reserva de laboratorios y equipos): base de datos, mensajería (RabbitMQ y Kafka), microservicios y frontend.

Organización de GitHub: <https://github.com/campuslab-Proyec>

## Arquitectura

```
Navegador ──> nginx (frontend Angular) :80 ──/api/──> BFF :8080
                                                       ├─> bookings :8081 ──> audit :8085
                                                       ├─> catalog  :8082
                                                       ├─> notify   :8083
                                                       ├─> report   :8084
                                                       └─> audit    :8085
                                  MySQL :3306 (bookings_db, catalog_db, audit_db)

Comandos (una sola vez)  ──>  RabbitMQ, clúster de 2 nodos   (notify consume)
Hechos (releíbles)       ──>  Kafka, clúster de 3 brokers    (report y audit consumen)
```

- **Login:** Microsoft Entra ID. El frontend obtiene un token para la API del BFF y el BFF lo reenvía a los microservicios.
- **RabbitMQ** transporta comandos que se ejecutan una sola vez (email, preparación, voucher).
- **Kafka** transporta hechos que varios servicios leen de forma independiente y que se pueden releer (cambios de reservas y de stock).

## Contenido de este repositorio

| Archivo / carpeta | Para qué sirve |
|---|---|
| `compose.yaml` | Levanta todo el sistema en una sola máquina |
| `compose.app.yaml` | EC2 de la app: frontend, BFF, microservicios y MySQL |
| `compose.kafka.yaml` | EC2 de Kafka: ZooKeeper x3, brokers x3 y Kafka UI |
| `compose.rabbit.yaml` | EC2 de RabbitMQ: clúster de 2 nodos |
| `frontend/nginx.conf.template` | nginx del frontend, con el BFF configurable |
| `rabbitmq/cluster.conf` | Configuración del clúster de RabbitMQ (descubrimiento de pares) |
| `NOTAS-DESPLIEGUE.md` | Instalación, actualización y diagnóstico en la EC2 |
| `GUIA-AZURE-TENANT.md` | Configuración de Microsoft Entra ID |
| `GUIA-API-GATEWAY.md` | Configuración del API Gateway de AWS |
| `TUTORIAL-ROLES.md` | Cómo asignar roles a los usuarios |

## Servicios

| Servicio | Puerto interno | Publicado en el host | Función |
|---|---|---|---|
| `frontend-campuslab` | 80 | `80` | Angular + nginx; reenvía `/api/` al BFF |
| `ms-campuslab-bff` | 8080 | — | Punto de entrada de la API |
| `ms-campuslab-bookings` | 8081 | — | Reservas; **publica** en Kafka y RabbitMQ |
| `ms-campuslab-catalog` | 8082 | — | Recursos y stock; **publica** en Kafka |
| `ms-campuslab-notify` | 8083 | — | Consume comandos de RabbitMQ |
| `ms-campuslab-report` | 8084 | — | Reportes; **consume** Kafka (vista en vivo) |
| `ms-campuslab-audit` | 8085 | — | Auditoría; **consume** Kafka |
| `ms-campuslab-admin` | 8086 | `127.0.0.1:8086` | Administración de Kafka y RabbitMQ |
| `mysql-db` | 3306 | — | Base de datos (`bookings_db`, `catalog_db`, `audit_db`) |
| `rabbitmq-1`, `rabbitmq-2` | 5672 / 15672 | `127.0.0.1:15672`, `127.0.0.1:15673` | Clúster RabbitMQ y su consola |
| `zookeeper-1..3` | 2181 | — | Coordinación del clúster Kafka |
| `kafka-1..3` | 29092 (interno) / 9092..9094 | `127.0.0.1:9092..9094` | Brokers Kafka |
| `kafka-ui` | 8080 | `127.0.0.1:8090` | Interfaz web de Kafka |

Los puertos marcados `127.0.0.1` solo son accesibles desde la propia máquina (en la EC2, por túnel SSH).

## Requisitos

- Docker y Docker Compose v2.
- Todos los repositorios clonados **en la misma carpeta**, porque `compose.yaml` usa rutas relativas (`../ms-campuslab-bff`, etc.):

```
campuslab/
├── Infra
├── frontend-campuslab
├── ms-campuslab-bff
├── ms-campuslab-bookings
├── ms-campuslab-catalog
├── ms-campuslab-notify
├── ms-campuslab-report
├── ms-campuslab-audit
└── ms-campuslab-admin
```

Memoria recomendada: **8 GB o más** (hay 3 ZooKeeper, 3 brokers, 2 nodos de RabbitMQ, 8 servicios Java y MySQL).

## Puesta en marcha

```bash
git clone https://github.com/campuslab-Proyec/Infra.git
git clone https://github.com/campuslab-Proyec/frontend-campuslab.git
git clone https://github.com/campuslab-Proyec/ms-campuslab-bff.git
git clone https://github.com/campuslab-Proyec/ms-campuslab-bookings.git
git clone https://github.com/campuslab-Proyec/ms-campuslab-catalog.git
git clone https://github.com/campuslab-Proyec/ms-campuslab-notify.git
git clone https://github.com/campuslab-Proyec/ms-campuslab-report.git
git clone https://github.com/campuslab-Proyec/ms-campuslab-audit.git
git clone https://github.com/campuslab-Proyec/ms-campuslab-admin.git

cd Infra
docker compose up -d --build
docker compose ps
```

La primera vez el build tarda varios minutos. Si la máquina se queda sin memoria: `docker compose build --parallel 1` y luego `docker compose up -d`.

### Configuración propia de cada máquina (`.env`)

Opcional, no se sube a GitHub:

| Variable | Descripción |
|---|---|
| `FRONTEND_DIR` | Carpeta del frontend (por defecto `../frontend-campuslab`) |
| `API_BASE_URL` | URL del API Gateway de AWS. Vacía = el frontend llama al BFF por `/api` en su mismo origen |

## Kafka

### Topics

| Topic | Productor | Consumidores (grupo) | Política |
|---|---|---|---|
| `campuslab.bookings.events` | bookings | `report-live`, `audit-kafka` | 3 particiones, 3 réplicas, retención 7 días, key = `bookingId` |
| `campuslab.catalog.events` | catalog | `report-stock` | 3 particiones, 3 réplicas, **compactado**, key = código del recurso (tombstone al eliminar) |
| `campuslab.bookings.events.DLT` | — | — | Mensajes que no se pudieron procesar |
| `campuslab.catalog.events.DLT` | — | — | Mensajes que no se pudieron procesar |

- Los topics los crea el código de bookings y catalog al arrancar (`KafkaTopicConfig`). `KAFKA_AUTO_CREATE_TOPICS_ENABLE` está en `false`.
- `min.insync.replicas = 2`: con un broker caído se sigue escribiendo; con dos caídos las escrituras se rechazan.
- Productores: `acks=all` e idempotencia. El evento de reservas se publica **después del commit** en la base de datos.
- Consumidores: `concurrency = 3` (un hilo por partición). Si un mensaje falla se reintenta 2 veces (1 s); los errores permanentes (`IllegalArgumentException`, por ejemplo un JSON inválido) van directo a la DLT `<topic>.DLT`.

### Kafka UI

`http://localhost:8090` (en la EC2: túnel SSH `ssh -i llave.pem -L 8091:localhost:8090 ec2-user@IP` y abrir `http://localhost:8091`).

### Operación por comandos

```bash
# Listar topics
docker exec kafka-1 kafka-topics --bootstrap-server kafka-1:29092 --list

# Describir un topic (líderes, réplicas, ISR)
docker exec kafka-1 kafka-topics --bootstrap-server kafka-1:29092 --describe --topic campuslab.bookings.events

# Particiones con réplicas sin sincronizar (sin salida = clúster sano)
docker exec kafka-1 kafka-topics --bootstrap-server kafka-1:29092 --describe --under-replicated-partitions

# Leer mensajes de un topic
docker exec kafka-1 kafka-console-consumer --bootstrap-server kafka-1:29092 --topic campuslab.bookings.events --from-beginning --property print.key=true --timeout-ms 5000

# Leer la DLT con sus headers
docker exec kafka-1 kafka-console-consumer --bootstrap-server kafka-1:29092 --topic campuslab.catalog.events.DLT --from-beginning --property print.key=true --property print.headers=true --timeout-ms 5000

# Estado y lag de un grupo
docker exec kafka-1 kafka-consumer-groups --bootstrap-server kafka-1:29092 --describe --group audit-kafka

# Resetear offsets (el servicio consumidor debe estar detenido, grupo en estado Empty)
docker compose stop ms-campuslab-audit
docker exec kafka-1 kafka-consumer-groups --bootstrap-server kafka-1:29092 --group audit-kafka --topic campuslab.bookings.events --reset-offsets --to-earliest --execute
docker compose start ms-campuslab-audit
```

### Pruebas rápidas

- **Mensaje válido (catalog):** key `EQ-100`, value
  `{"eventId":"e-100","type":"UPSERT","code":"EQ-100","name":"Proyector demo","category":"EQUIPO","stock":5,"isAvailable":true,"occurredAt":"2026-11-30T01:40:00"}`
  Resultado: `[REPORT-STOCK] … recurso=EQ-100 stock=5` en los logs de report.
- **Mensaje inválido:** key `EQ-101`, value `texto roto`. Resultado: aparece en `campuslab.catalog.events.DLT`.
- **Tolerancia a fallos:** `docker compose stop kafka-2`, cambiar el estado de una reserva y comprobar que `[REPORT-LIVE]` sigue apareciendo; luego `docker compose start kafka-2`.
- **Lag:** `docker compose stop ms-campuslab-audit`, cambiar estados, ver el lag de `audit-kafka` y `docker compose start ms-campuslab-audit`.

## RabbitMQ

- Clúster de 2 nodos (`rabbitmq-1`, `rabbitmq-2`) que se forma solo al arrancar con `rabbitmq/cluster.conf` y la misma Erlang cookie. Los servicios se conectan a ambos nodos (`SPRING_RABBITMQ_ADDRESSES`).
- Exchanges: `cmd.direct`, `booking.events` (topic) y `cmd.dead.dlx`. Colas: `q.cmd.email`, `q.cmd.prep`, `q.cmd.voucher`, cada una con su `.dlq`.
- Consola: `http://localhost:15672` (nodo 1) y `http://localhost:15673` (nodo 2). Usuario `guest` / `guest`.
- Estado del clúster: `docker exec rabbitmq-2 rabbitmqctl cluster_status`.

## Comandos útiles

```bash
docker compose ps                                  # estado de los servicios
docker compose logs -f ms-campuslab-report         # logs de un servicio
docker compose restart ms-campuslab-bookings       # reiniciar un servicio
docker compose up -d --build ms-campuslab-report   # reconstruir uno solo
docker compose down                                # detener todo (conserva los datos)
docker compose down -v                             # detener y BORRAR los datos (MySQL, Kafka, ZooKeeper)
```

Los logs de Kafka aparecen con estas marcas: `Evento publicado…` (bookings), `[REPORT-LIVE]`, `[REPORT-STOCK]` (report) y `[AUDIT-KAFKA]` (audit).

## Seguridad

- Las credenciales de `compose.yaml` (`root`/`pass` en MySQL, `guest`/`guest` en RabbitMQ) son **solo para el entorno de desarrollo y la demo académica**. No se deben usar en producción.
- Kafka UI, la consola de RabbitMQ y el admin solo se publican en `127.0.0.1`. No abras esos puertos a internet; usa túnel SSH.
- Nunca subas llaves `.pem` ni el archivo `.env` al repositorio.

## Problemas frecuentes

| Síntoma | Causa y solución |
|---|---|
| `no space left on device` al construir | Disco lleno. `docker builder prune -af` y `docker image prune -af`; si no alcanza, ampliar el volumen (20 GB recomendado) |
| `Group's offsets can be reset only if group is inactive` | El grupo está Stable. Detener el servicio consumidor y repetir el reset |
| Un mensaje fallido no aparece en la DLT | El topic `<topic>.DLT` no existe (la creación automática está desactivada) o el servicio consumidor no está corriendo |
| `UNKNOWN_TOPIC_OR_PARTITION` en los logs de un consumidor | Falta crear el topic; reiniciar bookings o catalog para que lo creen |
| `/api` responde 502 en el frontend | El BFF aún no está listo; esperar o revisar `docker compose logs ms-campuslab-bff` |

Más detalle de despliegue y diagnóstico en [NOTAS-DESPLIEGUE.md](NOTAS-DESPLIEGUE.md).

## Despliegue en 3 instancias EC2

Además del `compose.yaml` (todo en una máquina), el repositorio incluye un compose por instancia. El reparto separa la aplicación de cada sistema de mensajería:

| Instancia | Qué corre | Archivo | `.env` de ejemplo |
|---|---|---|---|
| **App** (`t3.large`, 20 GB) | nginx + Angular, BFF, los 7 microservicios y MySQL | `compose.app.yaml` | `.env.app.example` |
| **Kafka** (`t3.large`, 20 GB) | ZooKeeper x3, Kafka x3, Kafka UI | `compose.kafka.yaml` | `.env.kafka.example` |
| **RabbitMQ** (`t3.small`, 15 GB) | Clúster de 2 nodos con consola de administración | `compose.rabbit.yaml` | no necesita |

Las instancias se hablan por **IP privada** dentro de la misma VPC:

- `HOST_PRIVATE_IP` (Kafka): IP privada de esa misma instancia. Los brokers la anuncian como `EXTERNAL`, así que si está mal, ningún microservicio logra conectarse.
- `KAFKA_IP` (app): IP privada de la instancia de Kafka. Los servicios usan `IP:9092,IP:9093,IP:9094`.
- `RABBIT_IP` (app): IP privada de la instancia de RabbitMQ. Los servicios usan `IP:5672,IP:5673` y la consola en `IP:15672`.

El frontend ya no necesita saber dónde está el BFF: al compartir instancia y red de Docker, nginx reenvía `/api/` a `ms-campuslab-bff:8080` por nombre.

Orden de arranque: primero Kafka y RabbitMQ, al final la app.

```bash
# En la instancia de Kafka (carpeta Infra)
cp .env.kafka.example .env     # editar HOST_PRIVATE_IP
docker compose -f compose.kafka.yaml up -d

# En la instancia de RabbitMQ
docker compose -f compose.rabbit.yaml up -d

# En la instancia de la app
cp .env.app.example .env       # editar KAFKA_IP y RABBIT_IP
docker compose -f compose.app.yaml up -d --build
```

La instancia de la app necesita los ocho repositorios clonados como carpetas hermanas (`Infra`, `frontend-campuslab` y los siete `ms-campuslab-*`), porque el compose construye cada imagen desde `../`.

Reglas de red (Security Groups):

| Instancia | Entrada |
|---|---|
| Kafka | 22 desde el administrador; 9092-9094 solo desde la IP privada de la app |
| RabbitMQ | 22 desde el administrador; 5672, 5673 y 15672 solo desde la IP privada de la app |
| App | 22 desde el administrador; 80 desde donde se use la aplicación; 8080 si el API Gateway consume el BFF |

Kafka UI sigue publicada solo en `127.0.0.1:8090` de la instancia de Kafka, así que se ve por túnel SSH.

### Valores del despliegue actual (Learner Lab, `us-east-1`)

| Instancia | IP privada | IP pública (Elastic IP) |
|---|---|---|
| App (frontend + backend + BD) | `172.31.41.38` | `34.228.110.235` |
| Kafka | `172.31.37.138` | `34.204.21.20` |
| RabbitMQ | `172.31.21.125` | `100.28.160.17` |

Esas IPs privadas ya vienen escritas en los `.env.*.example`. Las públicas son fijas y se usan para conectarse por SSH.

Acceso a Kafka UI desde un equipo local (túnel SSH, en cmd de Windows):

```bat
ssh -i "D:\ruta\campuslab.pem" -L 8090:localhost:8090 ec2-user@34.204.21.20
```

Luego abrir `http://localhost:8090`.

Consola de RabbitMQ, por túnel también:

```bat
ssh -i "D:\ruta\campuslab.pem" -L 15672:localhost:15672 ec2-user@100.28.160.17
```

### Acceso a la aplicación (ngrok)

El inicio de sesión con Microsoft Entra (MSAL) exige HTTPS, así que la aplicación **no** funciona entrando por `http://<IP>`. Se publica con ngrok en `https://handoff-sprint-protrude.ngrok-free.dev`, y ese túnel corre **en la instancia de la app**, apuntando a su puerto 80. El mismo dominio no puede estar activo en dos máquinas a la vez.

No hay que cambiar nada en Azure (Entra), en API Gateway ni en CORS: el frontend usa `window.location.origin` y todo apunta al dominio de ngrok.

> Estos archivos están validados con `docker compose config`, pero el reparto en tres instancias se probó en AWS solo en su versión anterior.
