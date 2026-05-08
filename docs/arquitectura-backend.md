# Referencia de Arquitectura Backend — Desarrollo Adaptativo

> Documento de referencia que consolida las decisiones arquitectónicas estratégicas del proyecto. Presenta un stack tecnológico moderno, gratuito para entornos académicos y alineado con las tendencias de la industria corporativa actual.

---

## 1. Control de Versiones y Colaboración

**Herramienta elegida:** GitHub

**Justificación:** Es el estándar de la industria. Permite integración nativa y fluida con herramientas de CI/CD, cuenta con la mayor comunidad de desarrolladores y facilita gobernanza clara del código fuente mediante repositorios, pull requests y revisiones obligatorias.

---

## 2. Integración y Entrega Continua (CI/CD)

**Herramienta elegida:** GitHub Actions

**Justificación:** Solución serverless integrada directamente en el repositorio. Elimina la necesidad de mantener servidores de integración separados (como Jenkins) y permite definir flujos de trabajo en YAML puro de forma ágil, reduciendo drásticamente la carga operativa.

---

## 3. Stack Tecnológico del Backend

**Lenguaje y Framework:** TypeScript con NestJS

**Justificación:** Proporciona una arquitectura altamente estructurada (controladores, servicios, inyección de dependencias) que escala perfectamente en entornos empresariales. Combina el tipado seguro y estricto de TypeScript con la alta concurrencia del motor asíncrono de Node.js, ideal para APIs robustas.

---

## 4. Estrategia de Testing

Estrategia en tres capas exclusivas para el backend, manteniendo TypeScript/JavaScript como lenguaje transversal en todo el ciclo:

### Pruebas Unitarias — Jest
Herramienta nativa de NestJS, robusta y rápida para aislar la lógica de negocio y garantizar que cada función cumpla su objetivo de forma independiente.

### Pruebas Funcionales (E2E) — Supertest
Permite simular peticiones HTTP reales (GET, POST) a la API sin necesidad de levantar puertos de red físicos, agilizando enormemente los pipelines de CI/CD.

### Pruebas de Carga/Estrés — K6
Herramienta de nueva generación basada en JS para simular alta concurrencia y validar los límites de memoria y resiliencia del sistema con un consumo mínimo de recursos de infraestructura.

---

## 5. Infraestructura y Orquestación

### Contenerización — Docker
Empaqueta la aplicación y todas sus dependencias en contenedores inmutables, garantizando paridad absoluta entre el entorno local de desarrollo y los servidores de producción.

### Orquestación — Kubernetes (K8s)
El estándar definitivo para administrar despliegues a gran escala. Permite:
- Auto-escalado bajo demanda
- Self-healing (reinicio automático) de contenedores caídos
- Manejo avanzado de redes y namespaces (vital para aislar contextos en sistemas multi-tenant)

---

## 6. Calidad de Código y Seguridad

### Análisis Estático (SAST) — SonarCloud
Versión SaaS gratuita para repositorios públicos. Funciona como un Quality Gate automático que bloquea despliegues si detecta vulnerabilidades críticas, bugs o deuda técnica excesiva.

### Gestión de Secretos — GitHub Secrets + NestJS Config
Reemplazo táctico a HashiCorp Vault. Proporciona encriptación nativa para credenciales de producción sin costo operativo ni necesidad de configurar servidores de llaves adicionales, inyectando variables de entorno seguras directamente al momento del despliegue.

---

## 7. Observabilidad y Evolución AIOps

**Stack base:** Integración de Prometheus y Grafana para telemetría y métricas en tiempo real.

**Posicionamiento AIOps:** El concepto heredado de AIOps como herramienta externa ha sido sustituido. Hoy, la IA se capitaliza en la detección de anomalías nativa de las plataformas modernas de monitoreo, y como componente activo de la lógica de negocio, integrando LLMs directamente en la API para automatizar flujos corporativos pesados.

---

## Resumen Arquitectónico Ejecutivo

| Categoría | Herramienta Elegida | Ventaja Competitiva Principal |
|---|---|---|
| Control de Versiones | GitHub | Ecosistema líder y automatización nativa |
| CI/CD | GitHub Actions | Serverless, unificado en YAML |
| Backend y Framework | TypeScript + NestJS | Estructura empresarial escalable |
| Testing | Jest / Supertest / K6 | Ciclo de pruebas 100% homogenizado en JS/TS |
| Contenedores | Docker | Inmutabilidad y despliegue agnóstico |
| Orquestación | Kubernetes (K8s) | Escalado automático y alta disponibilidad |
| Calidad y SAST | SonarCloud | Integración gratuita, cero mantenimiento |
| Gestión de Secretos | GitHub Secrets | Despliegue rápido, alta seguridad sin servidores extra |
