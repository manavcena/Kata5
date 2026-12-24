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
