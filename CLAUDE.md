# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an ERP SaaS system for the building materials industry (ceramic tiles), built on **RuoYi-Vue-Plus** - a multi-tenant management framework from the Dromara organization. The system provides procurement, sales, inventory, and financial management with AI-powered features.

**Key Characteristics:**
- Multi-tenant SaaS architecture with complete tenant isolation
- Modular monolith design (can be adapted to microservices)
- Building materials industry-specific features (batch tracking, multi-specification management)
- AI/ML model integration for demand forecasting and intelligent purchasing

## Technology Stack

**Backend:**
- Java 17 + Spring Boot 3.5.9
- MyBatis-Plus 3.5.14 (ORM)
- Sa-Token 1.44.0 (authentication/authorization)
- MySQL 5.7+ (also supports Oracle, PostgreSQL, SQL Server)
- Redis + Redisson 3.52.0 (caching/distributed locks)
- SnailJob 1.9.0 (distributed scheduling)
- Warm-Flow 1.8.4 (workflow engine)
- SpringDoc 2.8.14 (API documentation)

**Frontend:**
- Vue 3.5.22 + TypeScript 5.9.3
- Element Plus 2.11.7 (UI components)
- Vite 6.4.1 (build tool)
- Pinia 3.0.3 (state management)
- ECharts 5.6.0 (charts)

## Development Commands

### Backend (Maven)

```bash
# Build entire project (tests skipped by default)
mvn clean install

# Build with specific profile
mvn clean install -P local   # local, dev, or prod

# Run application (requires JDK 17+)
mvn spring-boot:run -pl ruoyi-admin

# Package for deployment
mvn clean package -P prod
```

**Maven Profiles:**
- `local` - Local development
- `dev` - Development environment (default)
- `prod` - Production environment

### Frontend (npm)

```bash
# Install dependencies (use China mirror for faster download)
npm install --registry=https://registry.npmmirror.com

# Development server (runs on http://localhost:80)
npm run dev

# Production build
npm run build:prod

# Development build
npm run build:dev

# Lint and fix
npm run lint:eslint:fix

# Format code
npm run prettier
```

**Requirements:** Node.js 18.18.0+, npm 8.9.0+

### Database Initialization

```bash
# Import database schema (MySQL required)
mysql -u root -p < init.sql
```

Default database: `ry-vue`, default user: `root/root`

## Architecture

### Module Structure

```
erp/
├── ruoyi-admin/              # Main application entry point (Spring Boot)
├── ruoyi-common/             # Shared utilities (20+ sub-modules)
│   ├── ruoyi-common-tenant/  # Multi-tenant support
│   ├── ruoyi-common-satoken/ # Authentication/authorization
│   ├── ruoyi-common-mybatis/ # Database operations
│   ├── ruoyi-common-redis/   # Caching
│   ├── ruoyi-common-oss/     # File storage (S3-compatible)
│   └── ...
├── ruoyi-extend/             # Extended functionality
│   ├── ruoyi-monitor-admin/  # Application monitoring
│   └── ruoyi-snailjob-server/# Job scheduler server
├── ruoyi-modules/            # Business modules
│   ├── ruoyi-system/         # Core system (users, roles, tenants)
│   ├── ruoyi-generator/      # Code generation
│   ├── ruoyi-job/            # Scheduled tasks
│   ├── ruoyi-workflow/       # Workflow engine
│   └── ruoyi-demo/           # Demo module
└── plus-ui-ts/               # Vue 3 frontend
```

### Key Architecture Patterns

**1. Multi-Tenant Design**
- All business tables include `tenant_id` for tenant isolation
- Configure tenant exclusions in `tenant.excludes` (application.yml:127)
- Tenant context is automatically injected via AOP

**2. Database Layer (MyBatis-Plus)**
- Base classes: `BaseEntity` (common fields), `BaseEntity` + `BaseMapper`
- Mapper scan path: `org.dromara.**.mapper`
- XML locations: `classpath*:mapper/**/*Mapper.xml`
- Entity scan: `org.dromara.**.domain`
- Logical delete enabled globally (configure via `mybatis-plus.enableLogicDelete`)

**3. API Layer**
- REST controllers in `org.dromara.{module}.controller`
- SpringDoc API documentation at `/doc.html`
- API encryption/decryption support (configure via `api-decrypt.enabled`)
- Request validation via `@Validated`

**4. Security (Sa-Token)**
- Token-based authentication with JWT
- Multi-device login support (configure `sa-token.is-concurrent`)
- Role-based access control via `@SaCheckPermission`
- Data permissions via `@DataPermission` annotation

**5. Distributed Features**
- Redis caching with Redisson
- Distributed locks via Lock4j
- Scheduled tasks via SnailJob
- SSE/WebSocket for real-time push

## Adding New Business Modules

When adding new ERP business modules (procurement, sales, inventory, etc.):

1. **Create new module** under `ruoyi-modules/ruoyi-{module-name}/`
2. **Follow package structure:**
   ```
   org.dromara.{module}/
   ├── controller/   # REST endpoints
   ├── domain/       # Entities
   ├── mapper/       # MyBatis mappers
   ├── service/      # Business logic
   └── service/impl/ # Service implementations
   ```
3. **Add dependency** to `ruoyi-admin/pom.xml`
4. **Include `tenant_id`** in all business tables for multi-tenancy
5. **Use standard base classes:** Extend `BaseEntity` for entities, `BaseMapper` for mappers
6. **Register API docs** in application.yml under `springdoc.group-configs`

## Configuration Files

**Main configuration:** [ruoyi-admin/src/main/resources/application.yml](ruoyi-admin/src/main/resources/application.yml)

Key configuration areas:
- Server port: `server.port` (default 8080)
- Database: `spring.datasource.*`
- Multi-tenant: `tenant.*`
- MyBatis-Plus: `mybatis-plus.*`
- Sa-Token: `sa-token.*`
- SpringDoc: `springdoc.*`

Environment-specific configs: `application-{profile}.yml`

## Important Notes

**Multi-Database Support:**
- Default: MySQL (commented Oracle, PostgreSQL, SQL Server drivers in ruoyi-admin/pom.xml:26-46)
- To switch: uncomment corresponding JDBC driver dependency

**Code Generation:**
- Use the built-in generator at `/tool/gen` endpoint
- Supports multiple databases
- Generates Controller, Service, Mapper, Entity, Vue pages

**Workflow Engine:**
- Warm-Flow integration for workflow capabilities
- Designer UI at `/warm-flow-ui/config`
- Configure via `warm-flow.*` section

**Do NOT modify core framework code** in `ruoyi-common/` and `ruoyi-system/` when adding ERP features. Add new modules under `ruoyi-modules/`.

**AI Integration Points:**
- Model config table: `ai_model_config`
- Call logs: `ai_call_log`
- Prediction tasks: `ai_prediction_task`
- Supports OpenAI-compatible APIs

## Common Locations

- Main application class: [ruoyi-admin/src/main/java/org/dromara/RuoYiApplication.java](ruoyi-admin/src/main/java/org/dromara/RuoYiApplication.java)
- Startup banner: `banner.txt` in resources
- Logback config: `logback-plus.xml` in resources
- Frontend entry: [plus-ui-ts/src/main.ts](plus-ui-ts/src/main.ts)
- API base URL config: [plus-ui-ts/.env.development](plus-ui-ts/.env.development)
