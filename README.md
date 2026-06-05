# NEXO 360 - Sistema ERP/CRM Integral

## Descripción del Proyecto

Sistema integral de gestión empresarial construido como una plataforma escalable que integra funcionalidades de ERP (Enterprise Resource Planning) y CRM (Customer Relationship Management). 

Diseñado para organizaciones que requieren:
- Gestión centralizada de usuarios, clientes y proveedores
- Control de inventario y productos
- Gestión de órdenes y servicios
- Administración de recursos humanos
- Módulos de cobranza y facturación
- Visibilidad completa a través de reportes y dashboards

---

## Problema Que Resolvía

La organización operaba con sistemas fragmentados que no comunicaban entre sí:

1. **Silos de Información**: Datos dispersos en múltiples bases de datos sin integración
2. **Procesos Manuales**: Flujos de trabajo requería entrada de datos duplicada
3. **Falta de Visibilidad**: Sin dashboards centralizados para toma de decisiones
4. **Escalabilidad Limitada**: Arquitectura monolítica imposibilitaba independencia operativa
5. **Mantenimiento Complejo**: Sistema heredado con deuda técnica acumulada

**Solución**: Arquitectura de microservicios moderna que permite:
- Integración centralizada de datos
- Automatización de procesos
- Análisis en tiempo real
- Escalabilidad por dominio
- Mantenimiento y evolución independiente

---

## Arquitectura Técnica

### Patrón de Arquitectura: Microservicios

```
[Frontend React] <--HTTP--> [API Gateway] <--HTTP--> [Microservicios]
                                  |
                            [Autenticación]
                              Keycloak
                                  |
                          [PostgreSQL Compartida]
                              [Kafka]
                          (Eventos Asíncronos)
```

### Decisiones Arquitectónicas Clave

#### 1. **Autenticación Híbrida (Keycloak + JWT Personalizado)**
- **Por qué**: Separación de responsabilidades entre identidad y autorización
- **Implementación**:
  - Keycloak: Gestión centralizada de identidades (OIDC/OAuth2)
  - Auth Service: Generación de JWT propios, gestión de sesiones con cookies HttpOnly
  - Pattern: BFF (Backend for Frontend) - máxima seguridad XSS/CSRF
  - Tokens en cookies HttpOnly (no en localStorage)
  - Refresh automático con refresh tokens (3 días)

#### 2. **Schema per Service (Base de Datos)**
- **Por qué**: Autonomía de datos con persistencia centralizada
- **Implementación**:
  - PostgreSQL única instancia con múltiples schemas
  - Cada microservicio propietario de su schema
  - Evita acoplamiento de BD mientras mantiene transacciones
  - Permite migraciones independientes

#### 3. **Comunicación Síncrona y Asíncrona**
- **Síncrona (REST HTTP)**:
  - Queries y operaciones CRUD
  - Requests real-time via API Gateway
  - Circuit breaker (Resilience4j) para resiliencia
  
- **Asíncrona (Apache Kafka)**:
  - Eventos de auditoría (`audit-events`)
  - Órdenes creadas (`orders-topic`)
  - Invalidación de caché distribuida (`crm-cache-evict`)
  - Desacoplamiento temporal entre servicios

#### 4. **Caché Distribuida (Redis)**
- **Por qué**: Reducir carga de BD para listados frecuentes
- **Estrategia**:
  - Caché en productos, servicios, clientes, proveedores, contratos
  - Serialización personalizada con Jackson (LocalDateTime + tipos genéricos)
  - Invalidación automática con `@CacheEvict` tras modificaciones
  - TTL: 10 minutos

#### 5. **Paginación Estándar y Filtrado Dinámico**
- **Por qué**: Escalabilidad con grandes volúmenes de datos
- **Implementación**:
  - Respuesta estándar `PagedResponse<T>` en todos los endpoints
  - Filtrado dinámico: búsqueda, estados, categorías, relaciones
  - Parámetros: `page`, `size`, `search`, filtros específicos
  - Índices de base de datos optimizados

#### 6. **Observabilidad Multinivel**
- **Stack ELK**: Logs estructurados (Elasticsearch, Logstash, Kibana)
- **Métricas**: Prometheus + Grafana para dashboards en vivo
- **Trazabilidad**: Zipkin para distributed tracing
- **Health Checks**: Spring Boot Actuator en cada servicio

---

## Stack Tecnológico Completo

### Backend

| Capa | Tecnología | Versión | Propósito |
|------|-----------|---------|----------|
| **Framework** | Spring Boot | 3.5.6 | Microservicios |
| **Cloud** | Spring Cloud | 2025.0.0 | Descubrimiento, configuración, gateway |
| **Lenguaje** | Java | 17 | Tipado estático, JVM |
| **Build** | Maven | 3.6+ | Compilación y dependencias |
| **Autenticación** | Keycloak | 25.0.6 | OIDC/OAuth2 |
| **JWT** | JJWT | 0.12.6 | Tokens personalizados |
| **BD** | PostgreSQL | 15 | Persistencia relacional |
| **Caché** | Redis | 7.2 | Distributed caching |
| **Mensajería** | Apache Kafka | 7.4.0 | Eventos asíncronos |
| **Resiliencia** | Resilience4j | - | Circuit breaker, retry |
| **Logs** | Logback + SLF4J | - | Logging structured |
| **Testing** | JUnit 5, Mockito | - | Tests unitarios/integración |
| **BD Testing** | H2 | - | In-memory para tests |

### Frontend

| Capa | Tecnología | Versión | Propósito |
|------|-----------|---------|----------|
| **Framework** | Refine | 5.44.0 | Admin framework |
| **UI Lib** | React | 18.0.0 | Component library |
| **Lenguaje** | TypeScript | 5.4.2 | Type safety |
| **Build** | Vite | 4.3.1 | Fast dev server |
| **Router** | React Router | 7.6.2 | SPA routing |
| **UI Kit** | Ant Design | 5.17.0 | Component system |
| **HTTP** | Axios | - | API client |
| **Charts** | Recharts | - | Data visualization |
| **Testing** | Vitest | 0.34.6 | Fast unit tests |
| **RTL** | React Testing Library | - | Component testing |

### Infraestructura

| Componente | Tecnología | Propósito |
|-----------|-----------|----------|
| **Containerización** | Docker | Aislamiento de servicios |
| **Orquestación** | Docker Compose | Orquestación local |
| **CI/CD** | GitHub Actions | Automatización de tests/builds |
| **Service Discovery** | Eureka Server | Registro dinámico de servicios |
| **Config Server** | Spring Cloud Config | Configuración centralizada |
| **API Gateway** | Spring Cloud Gateway | Enrutamiento, autenticación |
| **Monitoreo** | Prometheus + Grafana | Métricas y dashboards |
| **Logging** | ELK Stack | Logs centralizados |
| **Trazabilidad** | Zipkin | Distributed tracing |
| **Orquestación Eventos** | Zookeeper | Coordinación Kafka |

---

## Módulos Implementados (Scope)

### 1. Servicios de Infraestructura

#### **API Gateway** (Puerto 8090)
- Punto único de entrada al sistema
- Autenticación JWT en cada request
- Enrutamiento inteligente a microservicios
- CORS y protección contra ataques

#### **Auth Service** (Puerto 8095)
- Login/Logout con Keycloak (OIDC)
- Generación de JWT y Refresh Tokens
- Gestión segura de cookies HttpOnly
- Sincronización automática de usuarios en primer login

#### **Discovery Server (Eureka)** (Puerto 8761)
- Registro automático de servicios
- Health checks continuos
- Client-side load balancing

#### **Config Server** (Puerto 9292)
- Configuración centralizada por entorno
- Integración con Git para versionado
- Actualización dinámica de propiedades

### 2. Microservicios de Dominio

#### **Users Service** (Puerto 8091)
**Responsabilidad**: Gestión centralizada de usuarios, roles y tipos

**Funcionalidades**:
- CRUD de usuarios (Funcionarios, Clientes, Proveedores)
- Gestión de roles y tipos de usuario
- Sincronización automática de roles con Keycloak (para funcionarios)
- Campos de socio y descuento para clientes
- Historial de auditoría completo
- Campos bancarios y de contacto para proveedores
- Filtrado optimizado con índices (`is_socio`, `is_active`)

**Novedades v2.6.0**:
- Caché Redis para listados (`users`)
- Publicación de eventos Kafka al eliminar usuarios
- Validación contra catálogos de roles y tipos

#### **Orders Service** (Puerto 8082)
**Responsabilidad**: Gestión de órdenes y pedidos

**Funcionalidades**:
- Creación y seguimiento de órdenes
- Items de orden (productos o servicios)
- Integración con inventario
- Circuit breaker para resiliencia
- Publicación de eventos en Kafka

#### **Products Service** (Puerto 8083)
**Responsabilidad**: Catálogo centralizado de productos

**Funcionalidades**:
- CRUD de productos y categorías
- Gestión de almacenes
- Stock management
- Caché Redis para listados
- Optimización batch queries (evitar N+1)

#### **Services Service** (Puerto 8087)
**Responsabilidad**: Catálogo de servicios especializados

**Funcionalidades**:
- Catálogo simplificado (campos básicos)
- 5 tipos de servicio: Asistenciales, Médicos, Traslados, Planes, Otros
- Historial de precios con auditoría
- Parámetros específicos configurables al solicitar
- Caché Redis

#### **Inventory Service** (Puerto 8086)
**Responsabilidad**: Control de inventario y stock

**Funcionalidades**:
- Verificación de disponibilidad individual
- Verificación de stock múltiple (batch)
- Movimientos de stock
- Alertas de stock bajo

#### **CRM Service** (Puerto 8093)
**Responsabilidad**: Gestión de relaciones con clientes

**Funcionalidades**:
- Listados de clientes y proveedores (paginados, filtrados)
- **Radios de Cobranza**: Catálogo de métodos de cobro (COBRADOR, OFICINA, BPS, ABITAB, BROU, etc.)
- **Asignación de Métodos**: Relación M:N entre clientes socios y métodos de cobro
- **Contratos de Afiliación**: Gestión completa de contratos con promotores, cobradores, direcciones
- **Historial de Eventos Separado**: `client_event_history` para auditoría de clientes socios
- Caché Redis para clientes, proveedores, contratos
- Invalidación coordinada con users-service vía Kafka

#### **RRHH Service** (Puerto 8092)
**Responsabilidad**: Gestión de recursos humanos

**Funcionalidades**:
- Gestión de empleados/funcionarios
- Control de asistencia
- Información salarial
- Legajos de funcionarios

#### **Notification Service** (Puerto 8084)
**Responsabilidad**: Procesamiento de eventos y auditoría

**Funcionalidades**:
- Consumo de eventos Kafka (auditoría, órdenes)
- Logging de eventos en Elasticsearch
- Base para futuras notificaciones (email, push)
- Stateless (sin BD propia)

#### **Categories Service** (Puerto 8085)
**Responsabilidad**: Gestión de categorías y tipos

**Funcionalidades**:
- CRUD de categorías
- Tipos de categoría (PRODUCTO, SERVICIO, etc.)
- Filtrado optimizado

### 3. Aplicación Frontend

**Stack**: Refine (v5) + React (v18) + TypeScript + Ant Design (v5) + Vite

**Módulos Implementados**:

#### **Dashboard**
- Vista principal del sistema
- Métricas y KPIs centralizados
- Resumen de actividades

#### **Gestión** (Menú Principal)

**RRHH**:
- Listado de funcionarios
- Creación/edición de funcionarios
- Registro manual en Keycloak
- Sincronización automática de roles

**Clientes y Proveedores**:
- Listado paginado con búsqueda
- Datos de contacto y bancarios
- Gestión de socios y descuentos
- Historial de movimientos

**Mantenimiento**:
- Categorías (CRUD)
- Productos (CRUD, caché)
- Servicios (Catálogo, historial de precios)
- Almacenes/Depósitos

**Radios de Cobranzas**:
- Catálogo de métodos de cobro
- Asignación múltiple a clientes socios
- Búsqueda y paginación optimizadas

#### **Servicio de Acompañantes**
- Solicitud de servicios
- Asignación de acompañante
- Servicios activos
- Supervisiones
- Historial de servicios

#### **Facturación y Cobros**
- Factura de venta/compra
- Facturación mensual
- Cobranzas
- Caja

#### **Equipos Médicos**
- Alquiler
- Venta
- Renovaciones
- Devoluciones
- Inventario

#### **Centro de Calidad de Vida (CCV)**
- Registro de actividades
- Inscripción y asistencia
- Asignación de profesores
- Historial de participación

#### **Administración**
- Gestión de usuarios
- Auditoría

#### **Reportes**
- Reportes Comerciales (Ventas, Cobranza, Equipos, etc.)
- Reportes Operativos (Acompañantes, Supervisiones, CCV, etc.)

### 4. Características Transversales

#### **Autenticación y Autorización**
- Sistema de roles granular: ADMIN, ADMINISTRATIVO, SUPERVISOR, ACOMPAÑANTE, CHOFER, COBRADOR, COORDINADOR, VENDEDOR
- Control de permisos en frontend (hooks) y backend (@PreAuthorize)
- Logout sincronizado entre pestañas del navegador

#### **Auditoría**
- Historial de eventos para todos los tipos de usuario
- Motivos de cambio: CAMBIO_DESCUENTO, ACTIVACION_SOCIO, DESACTIVACION_SOCIO, MODIFICACION_USUARIO
- Tabla separada para clientes socios: `client_event_history`

#### **Validación de Catálogos**
- Tablas de catálogo: `user_role_catalog`, `user_type_catalog`
- Prevención de valores inválidos
- Endpoints de catálogo para dropdowns

#### **Optimizaciones de Performance**
- Batch queries para evitar problema N+1
- Paginación estándar en todos los listados
- Caché Redis con invalidación inteligente
- Índices de base de datos optimizados
- Lazy loading en frontend

#### **Documentación Automática**
- Swagger/OpenAPI en cada servicio
- DTOs tipados
- Ejemplos de request/response

---

## Métricas y Observabilidad

### Monitoreo Implementado

- **Prometheus**: Scraping cada 15s de 8 microservicios
- **Grafana**: Dashboards en vivo de CPU, memoria, latencia, errores
- **Elasticsearch**: Almacenamiento de logs (últimos 3 días, UTC-3)
- **Kibana**: Análisis avanzado y alertas de logs
- **Zipkin**: Trazabilidad distribuida entre servicios
- **Health Checks**: Spring Boot Actuator en cada servicio

### Circuit Breaker (Resilience4j)

- Sliding window: 5 llamadas
- Failure threshold: 50%
- Wait duration: 10s en estado OPEN
- Permitted calls: 3 en HALF_OPEN

---

## Decisiones de Diseño y Trade-offs

### ✅ Elegido: Microservicios
- **Ventaja**: Independencia operativa, escalabilidad por dominio
- **Trade-off**: Complejidad operacional, consistencia eventual

### ✅ Elegido: PostgreSQL Centralizada con Schema per Service
- **Ventaja**: Transacciones, consultas complejas, un solo SGBD
- **Trade-off**: Acoplamiento potencial de BD (mitigado con schemas)

### ✅ Elegido: Kafka para Asincronía
- **Ventaja**: Desacoplamiento temporal, garantía de entrega
- **Trade-off**: Overhead operacional, complejidad de debugging

### ✅ Elegido: BFF Pattern (Auth Service + Cookies HttpOnly)
- **Ventaja**: Máxima seguridad XSS/CSRF, no tokens en JS
- **Trade-off**: Complejidad adicional en autenticación

### ✅ Elegido: Caché Redis con Invalidación Automática
- **Ventaja**: Reducción drástica de carga en BD
- **Trade-off**: Staleness posible, overhead de serialización

### ✅ Elegido: Refine como Framework Frontend
- **Ventaja**: Productividad CRUD, integración con Ant Design
- **Trade-off**: Menos flexible para UX customizada

---

## Estadísticas del Proyecto

| Métrica | Valor |
|---------|-------|
| Microservicios | 13 (8 de dominio + 5 de infraestructura) |
| Endpoints REST | 100+ |
| Tablas de BD | 50+ |
| Schemas PostgreSQL | 8 |
| Tópicos Kafka | 3 |
| Módulos Frontend | 8 principales |
| Lenguajes | Java, TypeScript, SQL |
| Contenedores Docker | 25+ |
| Versión v2.6.0 | Caché Redis + Paginación Estándar |

---

## Resultados Clave

### Antes (Arquitectura Anterior)
- ❌ Sistemas desintegrados
- ❌ Procesos manuales y duplicados
- ❌ Sin visibilidad centralizada
- ❌ Difícil de escalar

### Después (NEXO 360)
- ✅ Integración completa de datos
- ✅ Automatización de flujos
- ✅ Dashboards y reportes en vivo
- ✅ Escalabilidad por dominio
- ✅ Observabilidad multinivel
- ✅ 13 microservicios independientes
- ✅ 8 módulos frontend fully funcionales
- ✅ Auditoría completa de todos los cambios

---

## Notas para Recruiters

### Aspectos Técnicos Destacados

1. **Arquitectura Moderna**: Microservicios con patrón BFF, ideal para equipos distribuidos
2. **Decisiones Informadas**: Cada componente responde a un problema real (caché, eventos, seguridad)
3. **Observabilidad de Clase Enterprise**: ELK Stack + Prometheus para producción
4. **Full-Stack**: Java backend, TypeScript frontend, PostgreSQL, Kafka
5. **DevOps**: Docker, GitHub Actions, health checks automáticos

### Capacidades Demostradas

- Diseño de microservicios escalables
- Integración de múltiples tecnologías
- Seguridad en capas (autenticación, autorización, auditoría)
- Optimización de performance (caché, batch queries, índices)
- Observabilidad y debugging en sistemas distribuidos
- Full-stack development (backend + frontend)
- Documentación técnica profesional

### Indicadores de Calidad

- Tests unitarios e integración (H2, Vitest)
- Code review con GitHub (conventional commits)
- Documentación de API (Swagger/OpenAPI)
- Monitoreo en tiempo real (Prometheus, ELK)
- CI/CD pipeline automatizado

---

**Proyecto desarrollado con excelencia técnica y atención al detalle en arquitectura, seguridad y operabilidad.**
