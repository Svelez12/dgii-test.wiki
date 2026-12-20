# DGII · Consulta Fiscal

Sistema de consulta fiscal de contribuyentes y comprobantes electrónicos desarrollado con **Clean Architecture (.NET 10)**, **PostgreSQL 17**, **React + TypeScript + Vite** y **.NET Aspire**.

## Enlaces principales
- **Aplicación desplegada (Frontend + API):** https://dgii-test-production.up.railway.app
- **Healthcheck:** https://dgii-test-production.up.railway.app/health
- **Repositorio:** https://github.com/Svelez12/dgii-test

## Contenido de la Wiki
- [[Arquitectura]] — Estructura en capas, flujo de solicitudes y decisiones técnicas.
- [[Referencia-de-API]] — Endpoints `/api/*`, autenticación JWT, filtros y códigos de estado.
- [[Operacion-y-Despliegue]] — Variables de entorno, migraciones, Docker, Railway y CI/CD.
- [[Localizacion]] — Soporte de idiomas (`es` / `en`) y recursos `.resx`.
- [[Pruebas]] — Unitarias, arquitectura, integración (Testcontainers) y frontend (Vitest/RTL).