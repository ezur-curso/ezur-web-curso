# EZUR – Plataforma web de transporte y mudanzas

## 1. Descripción del proyecto

EZUR es una aplicación web desarrollada para EZUR Transporte y Mudanzas, orientada a facilitar la gestión de solicitudes de cotización, la atención de clientes y la administración de los servicios de mudanza.

La solución está organizada en una arquitectura de tres capas, compuesta por frontend, backend y base de datos. Sus componentes se desarrollan y distribuyen mediante contenedores Docker, mientras que su despliegue en la nube se realiza utilizando Kubernetes mediante K3s sobre Microsoft Azure.

El proyecto incorpora mecanismos de automatización CI/CD mediante GitHub Actions, publicación de imágenes en GitHub Container Registry y administración de los componentes mediante manifiestos de Kubernetes.

## 2. Arquitectura de la solución

La aplicación utiliza una arquitectura de tres capas:

```text
                    NAVEGADOR WEB
                          |
                          v
                  FRONTEND (8080)
                 Spring Boot / Thymeleaf
                          |
                          | API REST
                          v
                   BACKEND (8081)
                  Spring Boot / JWT
                          |
                          | JDBC
                          v
                  POSTGRESQL (5432)
```

### Componentes

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Frontend | Java, Spring Boot, Thymeleaf | Interfaz pública, autenticación y paneles de administración. |
| Backend | Java, Spring Boot | API REST, lógica de negocio, seguridad y acceso a datos. |
| Base de datos | PostgreSQL 16 | Almacenamiento de información de la aplicación. |

El frontend se comunica con el backend mediante solicitudes HTTP a la API REST. El backend procesa las operaciones y gestiona la persistencia de información en PostgreSQL.

## 3. Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| Java | Lenguaje de programación. |
| Spring Boot | Desarrollo del frontend y backend. |
| Thymeleaf | Generación de interfaces web. |
| Spring Security | Seguridad y control de acceso. |
| JWT | Autenticación mediante tokens. |
| PostgreSQL | Sistema de gestión de base de datos. |
| Maven | Gestión de dependencias y construcción. |
| Docker | Contenerización de los componentes. |
| Docker Compose | Coordinación de servicios en entorno local. |
| Kubernetes (K3s) | Orquestación de contenedores en Azure. |
| Kustomize | Administración de manifiestos Kubernetes. |
| Microsoft Azure | Infraestructura cloud. |
| Azure Database for PostgreSQL | Servicio administrado de base de datos. |
| GitHub Actions | Automatización CI/CD. |
| GitHub Container Registry | Almacenamiento de imágenes Docker. |
| Traefik | Controlador de entrada para publicar los servicios. |

## 4. Estructura del repositorio

El repositorio centraliza el código fuente, los archivos de construcción de imágenes, la configuración de contenedores y los manifiestos de despliegue.

```text
ezur-web-curso/
│
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
│
├── backend/
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
│
├── kubernetes/
│   ├── base/
│   │   ├── backend.yaml
│   │   ├── frontend.yaml
│   │   └── kustomization.yaml
│   │
│   └── overlays/
│       ├── local/
│       └── azure/
│           ├── backend-patch.yaml
│           ├── frontend-patch.yaml
│           ├── backend-hpa.yaml
│           ├── frontend-hpa.yaml
│           ├── ingress.yaml
│           └── kustomization.yaml
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── docker-compose.yml
├── .env.example
└── README.md
```

La carpeta `frontend/` contiene la interfaz web, mientras que `backend/` contiene la API REST y la lógica de negocio.

La carpeta `kubernetes/` almacena los manifiestos utilizados para desplegar y administrar los componentes en los distintos entornos. Por su parte, `.github/workflows/` contiene los flujos de automatización de GitHub Actions.

## 5. Requisitos previos

Para trabajar con el proyecto en un entorno local se requieren las siguientes herramientas:

- Java JDK compatible con los proyectos.
- Apache Maven o Maven Wrapper incluido en cada componente.
- Node.js y npm para las tareas de generación de estilos del frontend.
- Docker Engine o Docker Desktop.
- Docker Compose.
- Git.

Para administrar el despliegue cloud también se utilizan:

- kubectl.
- Kustomize.
- Acceso autorizado al clúster K3s de Azure.
- Cuenta de GitHub con permisos sobre el repositorio y GitHub Container Registry.

## 6. Configuración de variables de entorno

La aplicación utiliza variables de entorno para definir los parámetros de conexión, seguridad y comunicación entre los componentes.

| Variable | Componente | Descripción |
|---|---|---|
| `DB_URL` | Backend | URL de conexión a PostgreSQL. |
| `DB_USERNAME` | Backend | Usuario de la base de datos. |
| `DB_PASSWORD` | Backend | Contraseña de la base de datos. |
| `JWT_SECRETO` | Backend | Clave utilizada para firmar los tokens JWT. |
| `MAIL_USERNAME` | Backend | Cuenta utilizada para el envío de correos. |
| `MAIL_PASSWORD` | Backend | Credencial del servicio de correo. |
| `MAIL_DESTINO` | Backend | Destinatario de notificaciones. |
| `APP_BASE_URL` | Frontend / Backend | URL pública de la aplicación. |
| `API_URL` | Frontend | Dirección de acceso al backend. |

Para configurar el entorno local se puede utilizar el archivo de ejemplo:

```bash
cp .env.example .env
```

Posteriormente, se deben completar los valores correspondientes de acuerdo con el entorno de ejecución.

**Importante:** no se deben publicar contraseñas, tokens, secretos ni archivos `.env` con credenciales reales en el repositorio.

## 7. Ejecución en entorno local

### 7.1. Ejecución sin contenedores

Para iniciar el backend, primero se debe disponer de una instancia PostgreSQL y configurar las variables de entorno correspondientes.

Desde la raíz del proyecto:

```bash
cd backend
./mvnw spring-boot:run
```

Para iniciar el frontend, en otra terminal:

```bash
cd frontend
./mvnw spring-boot:run
```

Los componentes utilizan los siguientes puertos:

- Frontend: `8080`.
- Backend: `8081`.
- PostgreSQL: `5432`.

### 7.2. Ejecución con Docker Compose

El proyecto incluye un archivo `docker-compose.yml` en la raíz del repositorio para coordinar los servicios durante el desarrollo y las pruebas locales.

Para construir las imágenes y levantar los servicios:

```bash
docker compose up --build -d
```

Para verificar el estado de los contenedores:

```bash
docker compose ps
```

Para consultar los registros:

```bash
docker compose logs -f
```

Para detener los servicios:

```bash
docker compose down
```

La configuración local permite ejecutar los componentes contenerizados sin necesidad de desplegarlos en el clúster cloud.

## 8. Pruebas de la aplicación

El proyecto utiliza Maven para ejecutar las pruebas de los componentes.

Pruebas del backend:

```bash
cd backend
./mvnw test
```

Pruebas del frontend:

```bash
cd frontend
./mvnw test
```

Las pruebas permiten validar las funcionalidades implementadas en cada componente, incluyendo operaciones de autenticación, gestión de usuarios, solicitudes y comunicación con la API.

## 9. Seguridad y autenticación

La solución incorpora mecanismos de seguridad para proteger el acceso a las funcionalidades de la aplicación.

Entre los principales mecanismos implementados se encuentran:

- Autenticación de usuarios mediante JWT.
- Validación de credenciales y estado de las cuentas.
- Control de acceso según roles y permisos.
- Autenticación de dos factores (2FA) para administradores mediante códigos TOTP.
- Comunicación entre frontend y backend mediante solicitudes autenticadas.
- Administración de credenciales mediante variables de entorno y Kubernetes Secrets.
- Publicación de la aplicación mediante HTTPS.

El administrador utiliza un proceso de autenticación en dos etapas. Primero obtiene un token temporal y, después de validar el código TOTP, recibe el token con los permisos correspondientes.

## 10. Despliegue en Microsoft Azure

La solución EZUR se desplegó en Microsoft Azure utilizando máquinas virtuales Ubuntu 24.04 LTS y K3s como plataforma de orquestación de contenedores.

### 10.1. Infraestructura K3s

El clúster está compuesto por tres máquinas virtuales:

| Nodo | Función |
|---|---|
| `ezur-k3s-server` | Nodo de control. |
| `ezur-worker-01` | Nodo trabajador. |
| `ezur-worker-02` | Nodo trabajador. |

Los componentes frontend y backend se ejecutan dentro del clúster Kubernetes en el namespace `ezur`.

### 10.2. Componentes desplegados

La infraestructura utiliza los siguientes recursos de Kubernetes:

- Deployments: administran las réplicas de frontend y backend.
- Pods: ejecutan los contenedores de la aplicación.
- Services: permiten la comunicación interna entre componentes.
- Ingress: administra el acceso externo a la aplicación.
- Traefik: recibe y enruta las solicitudes HTTP/HTTPS.
- Horizontal Pod Autoscaler: ajusta automáticamente la cantidad de réplicas según la utilización de CPU.
- ConfigMaps y Secrets: permiten administrar configuraciones y credenciales.

### 10.3. Base de datos administrada

La persistencia de información se realiza mediante Azure Database for PostgreSQL Flexible Server, utilizando PostgreSQL 16.15.

La base de datos se encuentra separada de los componentes contenerizados y es consumida por el backend mediante JDBC y una conexión protegida con SSL.

### 10.4. Acceso a la aplicación

La aplicación se publica mediante Traefik Ingress Controller y utiliza HTTPS para proteger las comunicaciones externas.

URL de acceso:

https://ezur-demo.chilecentral.cloudapp.azure.com

## 11. Integración y despliegue continuo (CI/CD)

El proyecto utiliza GitHub Actions para automatizar la integración, construcción y despliegue de los componentes.

El workflow definido en `.github/workflows/ci.yml` contempla las siguientes etapas:

1. **Integración continua:** compilación y validación de los módulos frontend y backend.
2. **Construcción de imágenes:** generación de las imágenes Docker correspondientes a cada componente.
3. **Publicación:** almacenamiento de las imágenes en GitHub Container Registry (GHCR).
4. **Despliegue:** actualización de las referencias de imágenes y aplicación de los manifiestos Kubernetes mediante Kustomize.
5. **Validación:** comprobación del estado de los Deployments y Pods en el clúster K3s.

Las imágenes se publican en las siguientes ubicaciones:

```text
ghcr.io/ezur-curso/ezur-web-curso/frontend
ghcr.io/ezur-curso/ezur-web-curso/backend
```

El despliegue automático en Azure se ejecuta mediante un runner autohospedado configurado para acceder al clúster K3s.

## 12. Monitoreo, disponibilidad y escalamiento

La solución incorpora mecanismos de supervisión y administración de los componentes desplegados.

Entre las configuraciones implementadas se encuentran:

- Health Checks mediante Spring Boot Actuator.
- Liveness Probe para comprobar que el backend continúa funcionando.
- Readiness Probe para determinar si el backend está preparado para recibir solicitudes.
- Recuperación automática de Pods mediante los controladores Deployment de Kubernetes.
- Distribución de las instancias entre los nodos trabajadores.
- Horizontal Pod Autoscaler para ajustar las réplicas de acuerdo con la utilización de CPU.

La configuración del HPA establece los siguientes parámetros:

| Componente | Réplicas mínimas | Réplicas máximas | CPU objetivo |
|---|---:|---:|---:|
| Backend | 2 | 4 | 70% |
| Frontend | 2 | 4 | 70% |

## 13. Autores

Proyecto desarrollado por estudiantes de la Universidad Tecnológica del Perú (UTP), como parte del curso Servicios Cloud.

**Empresa:** EZUR Transporte y Mudanzas.

**Grupo:** 2.

**Año:** 2026.