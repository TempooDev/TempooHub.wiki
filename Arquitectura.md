# 🏗️ Arquitectura del Sistema

> **Estilo Arquitectónico:** Microservicios "Lite" Contenerizados.
> **Infraestructura:** VPS único con orquestación vía Docker Compose / .NET Aspire.

Esta sección describe la topología técnica de TempooHub. El sistema está diseñado para ser modular, escalable y fácil de desplegar en un servidor privado virtual (VPS) manteniendo una separación clara de responsabilidades.

---

## 🗺️ Diagrama de Componentes

```mermaid
graph TD
    User((Internet User)) -->|HTTPS| Gateway[fa:fa-server API Gateway / Reverse Proxy]
    
    subgraph "VPS Infrastructure (Docker Host)"
        Gateway -->|Static Assets| Frontend[fa:fa-laptop Angular SPA]
        Gateway -->|/api| Backend[fa:fa-cogs .NET Core API]
        Gateway -->|/auth| Auth[fa:fa-key Keycloak IAM]
        
        Backend <-->|Cache & Pub/Sub| Redis[fa:fa-bolt Redis]
        Worker[fa:fa-hammer Background Worker] <-->|Pop Tasks| Redis
        
        Backend -->|SQL| DB[(PostgreSQL Server)]
        Auth -->|SQL| DB
        
        subgraph "Database Logic"
            DB -.-> Schema1[(TempooHub DB)]
            DB -.-> Schema2[(Keycloak DB)]
        end
    end

    subgraph "External Cloud Services"
        Backend -.->|Presigned URLs| R2[fa:fa-cloud Cloudflare R2 / S3]
        Frontend -->|Direct Upload| R2
    end 
```

## 🧩 Descripción de Componentes

### 1. Capa de Entrada (Gateway)

* **Tecnología:** Traefik o YARP (Yet Another Reverse Proxy).
* **Responsabilidad:**
* Punto único de entrada (Puerto 80/443).
* Terminación SSL (HTTPS automático con Let's Encrypt).


* **Enrutamiento de tráfico:**
* `tudominio.com` → Frontend Container.
* `api.tudominio.com` → Backend API Container.
* `auth.tudominio.com` → Keycloak Container.



### 2. Capa de Aplicación

#### Frontend (SPA)

* **Tech:** Angular + Tailwind CSS.
* **Función:** Interfaz de usuario servida via Nginx (dentro del contenedor). Interactúa con la API usando tokens JWT.

#### Backend API (Core)

* **Tech:** .NET 8/9 (C#).
* **Función:** Lógica de negocio, gestión de CMS, orquestación de publicaciones sociales y generación de Presigned URLs para almacenamiento.

#### Auth Service (IAM)

* **Tech:** Keycloak.
* **Función:** Gestión de identidad, SSO (GitHub/Google), emisión y validación de tokens OIDC/OAuth2.

#### Background Worker

* **Tech:** .NET Worker Service.
* **Función:** Procesamiento asíncrono pesado (redimensionado de imágenes, publicación programada en redes, comunicación con IAs) para no bloquear la API principal.

### 3. Capa de Datos

#### PostgreSQL

* Servidor único de base de datos relacional.
* **Segregación lógica:** Esquema dedicado para `TempooHub` y esquema separado para `Keycloak`.

#### Redis

* Almacén en memoria.
* **Usos:**
* Caché de respuestas frecuentes.
* **Message Broker:** La API envía eventos (ej: "Nueva imagen subida") que el Worker consume.



### 4. Capa de Almacenamiento (Storage)

* **Tech:** Cloudflare R2 o AWS S3 (Object Storage compatible).
* **Estrategia:** Se utiliza almacenamiento externo para garantizar la persistencia de medios (imágenes/videos) fuera del VPS y reducir el consumo de ancho de banda del servidor.

---

## 🔄 Flujos de Datos Clave

### A. Autenticación (OIDC)

1. Usuario accede al Frontend.
2. Redirección a `auth.tudominio.com` (Keycloak).
3. Usuario introduce credenciales.
4. Keycloak devuelve JWT al Frontend.
5. Frontend incluye el JWT (`Authorization: Bearer ...`) en cada petición a la API.
6. API valida la firma del token localmente (Stateless).

### B. Subida de Archivos (Optimizado)

Para evitar sobrecargar el VPS, utilizamos **Presigned URLs**:

1. Frontend solicita permiso de subida a la API (`POST /api/media/presign`).
2. API valida permisos y solicita a R2 una URL temporal de escritura.
3. API devuelve la URL firmada al Frontend.
4. Frontend sube el archivo directamente a R2.
5. Frontend notifica a la API que la subida finalizó.
6. API encola un evento en Redis para que el Worker procese/redimensione la imagen.

---

## 🐳 Estructura de Despliegue

Todo el sistema se define como Código (IaC) mediante `docker-compose.yml` o orquestación con **.NET Aspire**, permitiendo levantar el entorno completo con un solo comando.

* **Red Interna:** Los servicios (API, DB, Redis, Worker) se comunican por una red Docker privada no expuesta a internet.
* **Persistencia:** Volúmenes Docker para la persistencia de datos de PostgreSQL y configuraciones de Keycloak.
