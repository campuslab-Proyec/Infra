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

## Despliegue en 3 instancias EC2 (opcional)

Además del `compose.yaml` (todo en una máquina), el repositorio incluye un compose por instancia para repartir el sistema:

| Instancia | Qué corre | Archivo | `.env` de ejemplo |
|---|---|---|---|
| **Mensajería** (`t3.large`, 20 GB) | ZooKeeper x3, Kafka x3, Kafka UI, RabbitMQ x2 | `compose.mensajeria.yaml` | `.env.mensajeria.example` |
| **Backend + BD** (`t3.large`, 20 GB) | MySQL, bookings, catalog, notify, report, audit, admin, BFF | `compose.backend.yaml` | `.env.backend.example` |
| **Frontend** (`t3.small`, 15 GB) | nginx + Angular | `compose.frontend.yaml` | `.env.frontend.example` |

Cada instancia usa **IPs privadas** de la misma VPC:

- `HOST_PRIVATE_IP` (mensajería): IP privada de esa misma instancia. Los brokers la anuncian como `EXTERNAL`.
- `MENSAJERIA_IP` (backend): IP privada de la instancia de mensajería. Los servicios usan `IP:9092,IP:9093,IP:9094` (Kafka) e `IP:5672,IP:5673` (RabbitMQ).
- `BACKEND_IP` (frontend): IP privada del backend. El nginx reenvía `/api/` al BFF en `BACKEND_IP:8080` (plantilla `frontend/nginx.conf.template`).

Orden de arranque: mensajería, backend y frontend.

```bash
# En la instancia de mensajería (carpeta Infra, con .env creado desde el ejemplo)
docker compose -f compose.mensajeria.yaml up -d

# En la instancia de backend
docker compose -f compose.backend.yaml up -d --build

# En la instancia del frontend
docker compose -f compose.frontend.yaml up -d --build
```

Reglas de red (Security Groups):

| Instancia | Entrada |
|---|---|
| Mensajería | 22 desde el administrador; 9092-9094, 5672-5673 y 15672-15673 solo desde el grupo de seguridad del backend |
| Backend | 22 desde el administrador; 8080 solo desde el grupo de seguridad del frontend |
| Frontend | 22 desde el administrador; 80 desde donde se use la aplicación |

Kafka UI sigue publicada solo en `127.0.0.1:8090` de la instancia de mensajería (túnel SSH).

### Valores del despliegue actual (Learner Lab, `us-east-1`)

| Instancia | IP privada | IP pública (Elastic IP) |
|---|---|---|
| Mensajería | `172.31.37.138` | `34.204.21.20` |
| Backend + BD (`campuslab`) | `172.31.41.38` | `34.228.110.235` |
| Frontend | `172.31.21.125` | `100.28.160.17` |

Las IPs privadas ya figuran en los `.env.*.example`. Las IPs públicas son fijas (Elastic IP) y se usan para SSH y para abrir la aplicación en `http://100.28.160.17`.

Acceso a Kafka UI desde un equipo local (túnel SSH, en cmd de Windows):

```bat
ssh -i "D:\ruta\campuslab.pem" -L 8090:localhost:8090 ec2-user@34.204.21.20
```

Luego abrir `http://localhost:8090`.

> Estos archivos están validados con `docker compose config`. Antes de usarlos en la defensa, comprobar el arranque en las tres instancias.
