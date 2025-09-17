# 🍽️ Figueira Hideaway - Sistema de Gestión de Restaurante

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=flat&logo=react&logoColor=%2361DAFB)
![Node.js](https://img.shields.io/badge/node.js-6DA55F?style=flat&logo=node.js&logoColor=white)

## 📋 Descripción

Figueira Hideaway es un sistema completo de gestión de restaurante desarrollado con arquitectura de microservicios. El sistema permite la gestión eficiente de pedidos, inventario y operaciones de cocina a través de una interfaz web moderna y APIs robustas.

### ✨ Características Principales

- 🏗️ **Arquitectura de Microservicios**: Servicios independientes y escalables
- 🍳 **Gestión de Cocina**: Sistema automatizado de procesamiento de pedidos
- 📦 **Control de Inventario**: Gestión inteligente de ingredientes y stock
- 🌐 **Interfaz Web Moderna**: Frontend responsive con React y TypeScript
- 🔄 **Comunicación Asíncrona**: Integración con RabbitMQ para mensajería
- 🐳 **Containerización**: Despliegue completo con Docker
- 📊 **Base de Datos**: PostgreSQL para persistencia de datos

## 🏛️ Arquitectura del Sistema

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│                 │    │                 │    │                 │
│    Frontend     │    │ Kitchen Service │    │ Pantry Service  │
│   (React/TS)    │    │   (Node.js/TS)  │    │   (Node.js/TS)  │
│                 │    │                 │    │                 │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          │              ┌───────▼──────┐               │
          │              │              │               │
          └──────────────►   RabbitMQ   ◄───────────────┘
                         │   (Message   │
                         │    Broker)   │
                         └──────────────┘
                                │
                         ┌──────▼──────┐
                         │             │
                         │ PostgreSQL  │
                         │ (Database)  │
                         │             │
                         └─────────────┘
```

### 🔧 Servicios

1. **Frontend**: Interfaz de usuario construida con React, TypeScript y Tailwind CSS
2. **Kitchen Service**: Gestiona pedidos y operaciones de cocina
3. **Pantry Service**: Controla inventario y disponibilidad de ingredientes
4. **PostgreSQL**: Base de datos principal
5. **RabbitMQ**: Sistema de mensajería para comunicación entre servicios

## 🚀 Instalación y Despliegue Local

### 📋 Prerrequisitos

Antes de comenzar, asegúrate de tener instalado:

- [Docker](https://www.docker.com/get-started) (versión 20.10 o superior)
- [Docker Compose](https://docs.docker.com/compose/install/) (versión 2.0 o superior)
- [Git](https://git-scm.com/downloads)
- [Node.js](https://nodejs.org/) (versión 18 o superior) - *Opcional para desarrollo*

### 📥 Clonación del Repositorio

```bash
git clone git@github.com:Figueira205/Figueira_hideaway_system.git
cd Figueira_hideaway_system
```

### 🐳 Despliegue con Docker (Recomendado)

1. **Construir e iniciar todos los servicios:**
   ```bash
   docker-compose up --build -d
   ```

2. **Verificar que todos los contenedores estén ejecutándose:**
   ```bash
   docker-compose ps
   ```

3. **Ver logs de los servicios (opcional):**
   ```bash
   # Ver todos los logs
   docker-compose logs -f
   
   # Ver logs de un servicio específico
   docker-compose logs -f kitchen-service
   ```

### 🌐 Acceso a la Aplicación

Una vez que todos los servicios estén ejecutándose:

- **Aplicación Web**: http://localhost:8080
- **Kitchen Service API**: http://localhost:8081
- **Pantry Service API**: http://localhost:8082
- **RabbitMQ Management**: http://localhost:15672 (usuario: `guest`, contraseña: `guest`)

### 🛑 Detener los Servicios

```bash
# Detener servicios
docker-compose down

# Detener servicios y eliminar volúmenes
docker-compose down -v
```

## 📖 Guía de Uso

### 🍽️ Gestión de Pedidos

1. **Crear Pedidos**:
   - Accede a la aplicación web en http://localhost:8080
   - Utiliza el botón "Crear Pedidos" para generar pedidos automáticamente
   - Especifica la cantidad de pedidos a crear

2. **Monitoreo de Pedidos**:
   - Los pedidos se procesan automáticamente a través del sistema
   - El Kitchen Service gestiona la preparación
   - El Pantry Service verifica la disponibilidad de ingredientes

### 🔧 APIs Disponibles

#### Kitchen Service (Puerto 8081)

```bash
# Crear pedidos
POST /orders
Content-Type: application/json
{
  "bulk": 5  # Número de pedidos a crear
}

# Obtener estado de pedidos
GET /orders
```

#### Pantry Service (Puerto 8082)

```bash
# Verificar inventario
GET /inventory

# Obtener ingredientes disponibles
GET /ingredients
```

### 📊 Monitoreo del Sistema

1. **RabbitMQ Management**:
   - URL: http://localhost:15672
   - Monitorea colas de mensajes y comunicación entre servicios

2. **Logs de Docker**:
   ```bash
   # Ver logs en tiempo real
   docker-compose logs -f
   
   # Ver logs de un servicio específico
   docker-compose logs -f [nombre-servicio]
   ```

## 🛠️ Desarrollo

### 📁 Estructura del Proyecto

```
Figueira_hideaway_system/
├── frontend/                 # Aplicación React
│   ├── src/                 # Código fuente
│   ├── Dockerfile           # Imagen Docker
│   └── package.json         # Dependencias
├── kitchen-service/         # Servicio de cocina
│   ├── src/                 # Código fuente TypeScript
│   ├── Dockerfile           # Imagen Docker
│   └── package.json         # Dependencias
├── pantry-service/          # Servicio de inventario
│   ├── src/                 # Código fuente TypeScript
│   ├── Dockerfile           # Imagen Docker
│   └── package.json         # Dependencias
├── database/                # Scripts de base de datos
│   └── init.sql            # Inicialización de BD
├── docker-compose.yml       # Configuración de servicios
└── README.md               # Este archivo
```

### 🔧 Desarrollo Local

Para desarrollo local sin Docker:

1. **Instalar dependencias en cada servicio:**
   ```bash
   # Frontend
   cd frontend && npm install
   
   # Kitchen Service
   cd kitchen-service && npm install
   
   # Pantry Service
   cd pantry-service && npm install
   ```

2. **Configurar variables de entorno** (crear archivos `.env` según sea necesario)

3. **Ejecutar servicios individualmente:**
   ```bash
   # En terminales separadas
   cd frontend && npm run dev
   cd kitchen-service && npm run dev
   cd pantry-service && npm run dev
   ```

## 🐛 Solución de Problemas

### Problemas Comunes

1. **Puerto ya en uso**:
   ```bash
   # Verificar puertos ocupados
   netstat -tulpn | grep :8080
   
   # Detener servicios conflictivos
   docker-compose down
   ```

2. **Problemas de permisos con Docker**:
   ```bash
   # En Linux/Mac, agregar usuario al grupo docker
   sudo usermod -aG docker $USER
   ```

3. **Base de datos no inicializada**:
   ```bash
   # Recrear volúmenes
   docker-compose down -v
   docker-compose up --build -d
   ```

4. **Servicios no se comunican**:
   - Verificar que RabbitMQ esté ejecutándose
   - Revisar logs de los servicios
   - Confirmar configuración de red de Docker

### 📋 Logs Útiles

```bash
# Ver logs de todos los servicios
docker-compose logs

# Ver logs de un servicio específico
docker-compose logs kitchen-service
docker-compose logs pantry-service
docker-compose logs frontend

# Seguir logs en tiempo real
docker-compose logs -f
```

## 🤝 Contribución

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👥 Autor

- **Figueira205** - [GitHub](https://github.com/Figueira205)

## 🙏 Agradecimientos

- Comunidad de Docker por la excelente documentación
- Equipo de React por el framework
- Contribuidores de RabbitMQ y PostgreSQL

---

⭐ **¡Si este proyecto te fue útil, no olvides darle una estrella!** ⭐