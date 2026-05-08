# Proyecto Backend — Desarrollo Adaptativo

## Contexto del Proyecto

Backend empresarial construido con **TypeScript + NestJS**, siguiendo la arquitectura de referencia documentada en `docs/arquitectura-backend.md`. Antes de realizar cambios arquitectónicos, **siempre pregunta por confirmación**.

## Stack Tecnológico

- **Lenguaje:** TypeScript (strict mode)
- **Framework:** NestJS
- **Testing:** Jest (unitario), Supertest (E2E), K6 (carga)
- **Contenedores:** Docker
- **Orquestación:** Kubernetes (K8s)
- **CI/CD:** GitHub Actions
- **Calidad:** SonarCloud
- **Secretos:** GitHub Secrets + NestJS Config Module
- **Observabilidad:** Prometheus + Grafana

## Estructura de Directorios Esperada

```
src/
├── modules/          # Módulos de negocio (cada uno con controller, service, dto, entity)
├── common/           # Guards, interceptors, decorators, filters compartidos
├── config/           # Configuración de entorno con @nestjs/config
└── main.ts           # Bootstrap de la aplicación

test/
├── unit/             # Pruebas Jest
└── e2e/              # Pruebas Supertest

k8s/                  # Manifiestos de Kubernetes
.github/workflows/    # Pipelines de GitHub Actions
```

## Convenciones de Código

- **Tipado estricto:** No usar `any` salvo casos justificados con comentario
- **Inyección de dependencias:** Siempre a través del sistema de módulos de NestJS
- **DTOs:** Validar con `class-validator` y `class-transformer` en todos los endpoints
- **Variables de entorno:** Nunca hardcodear; usar `ConfigService` de `@nestjs/config`
- **Nomenclatura:** camelCase para variables/funciones, PascalCase para clases, kebab-case para archivos

## Comandos Comunes

```bash
# Desarrollo
npm run start:dev

# Build
npm run build

# Testing
npm run test              # Jest unitario
npm run test:e2e          # Supertest E2E
npm run test:cov          # Cobertura

# Docker
docker build -t backend-app .
docker compose up -d

# Linting
npm run lint
```

## Estándares de Testing

- **Unitario (Jest):** Aislar lógica de negocio; mockear dependencias externas con `jest.mock()`
- **E2E (Supertest):** Probar flujos HTTP completos; usar base de datos de prueba separada
- **Cobertura mínima:** 80% en servicios del dominio

## CI/CD — GitHub Actions

Los pipelines deben:
1. Ejecutar lint y tests en cada PR
2. Pasar el quality gate de SonarCloud antes de merge a `main`
3. Construir imagen Docker y publicar en registry en merge a `main`
4. Nunca hacer deploy directo sin pasar las gates de calidad

## Gestión de Secretos

- **Desarrollo local:** Archivo `.env` (nunca comiteado, en `.gitignore`)
- **Producción:** GitHub Secrets inyectados como variables de entorno en el pipeline
- Usar `@nestjs/config` con validación de esquema (`Joi` o `zod`) al arrancar la app

## Referencia de Arquitectura

Ver `docs/arquitectura-backend.md` para las decisiones arquitectónicas completas y su justificación.
