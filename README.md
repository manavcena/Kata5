# Kata 5 — Descubrimiento Dinámico de Servicios

## 1. Objetivo de la entrega
Desplegar un servicio de catálogo con múltiples réplicas usando **Docker**, **Consul** y **NGINX** para demostrar el descubrimiento dinámico de servicios y el balanceo de carga automático (sin recargar NGINX ante altas o bajas).

## 2. Dependencias y versión de JDK
* **Java / JDK:** 17 (`eclipse-temurin:17-jre` / `maven:3.9-eclipse-temurin-17`)
* **Build:** Maven 3.9
* **Contenedores:** Docker y Docker Compose
* **Servicios:** `hashicorp/consul:1.19` y `nginx:1.27.3`

## 3. Estructura de la entrega
* `pom.xml`: Configuración de Maven (compilación en Java 17).
* `Dockerfile`: Compilación multi-etapa del JAR (`kata5-*.jar`) y ejecución.
* `docker-compose.yml`: Definición de los 6 servicios y la red interna `kata5-net`.
* `nginx/nginx.conf`: Proxy inverso y resolución dinámica vía DNS de Consul.
* `src/main/java/.../Main.java`: API REST del catálogo que devuelve la versión, el identificador de nodo (`X-Catalog-Node`) y la lista de libros.
* `test.sh`: Script de validación para comprobar el balanceo de carga.

## 4. Arranque, versiones, puertos y topología de red
Todos los contenedores comparten la red interna de Docker **`kata5-net`**.

| Servicio | Imagen / Versión | Puerto expuesto | Rol |
| :--- | :--- | :--- | :--- |
| `nginx` | `nginx:1.27.3` | `8088:80` | Proxy inverso / balanceador |
| `consul` | `hashicorp/consul:1.19` | `8500:8500`, `8600:8600/udp` | Registro de servicios y DNS (`-recursor=127.0.0.11`) |
| `catalog-v1-a` / `b` | `eclipse-temurin:17-jre` | Interno | Réplicas v1 (`v1-node-1`, `v1-node-2`) |
| `catalog-v2-a` / `b` | `eclipse-temurin:17-jre` | Interno | Réplicas v2 (`v2-node-1`, `v2-node-2`) |

**Compilar y arrancar:**
```bash
docker compose up --build -d
```
**Apagar el entorno:**
```bash
docker compose down
```
## 5. Correspondencia de rutas y comandos de comprobación
| Ruta pública (NGINX) | Upstream | Servicio en Consul |
| :--- | :--- | :--- |
| `http://localhost:8088/api/v1/books` | `catalog_v1_upstream` | `catalog-v1` |
| `http://localhost:8088/api/v2/books` | `catalog_v2_upstream` | `catalog-v2` |

* **Reparto inicial:** `bash test.sh`
* **Baja de una réplica (sin recargar NGINX):** `docker compose stop catalog-v1-a && sleep 6 && bash test.sh`
* **Alta de la réplica:** `docker compose start catalog-v1-a && sleep 6 && bash test.sh`

## 6. Vídeo explicativo
* **Enlace:** `https://youtu.be/6F95sMR9k8E`

## 7. Repetición de la kata y variaciones
1. **Repetición 1:** Despliegue inicial en el puerto `8080`, ajuste a Java 17, comodín `kata5-*.jar` y `-recursor=127.0.0.11` en Consul. Prueba de baja/alta con `catalog-v1-a`.
2. **Repetición 2:** Cambio del puerto público de NGINX de `8080` a `8088` y actualización de `test.sh`. Prueba de baja/alta con `catalog-v2-a`.
3. **Repetición 3:** Renombrado de la cabecera HTTP de `X-Node` a `X-Catalog-Node` en `Main.java` y `test.sh`, con recompilación de imágenes.

## 8. Evidencias de verificación
* **Consul UI:** `http://localhost:8500` muestra `catalog-v1` y `catalog-v2` con 2 instancias activas (*passing*).
* **Salida de `bash test.sh` (reparto alterno):**
  * `/api/v1/books`: alterna entre `X-Catalog-Node: v1-node-1` y `X-Catalog-Node: v1-node-2`.
  * `/api/v2/books`: alterna entre `X-Catalog-Node: v2-node-1` y `X-Catalog-Node: v2-node-2`.
* **Failover comprobado:** Al detener `catalog-v1-a`, `/api/v1/books` responde únicamente con `v1-node-2`. Al volver a arrancarlo, `v1-node-1` se reincorpora automáticamente.
