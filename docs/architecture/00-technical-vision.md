# Visión técnica

## Objetivo técnico

Construir un sistema modular, escalable y mantenible con foundation SaaS multi-tenant,
frontend administrativo, shell operativa responsive, backend API y PostgreSQL.

## Foundation actual

- Frontend único con shells `/admin` y `/operator`
- Backend NestJS como modular monolith
- PostgreSQL local como datastore canónico
- Startup canónico con Docker Compose para servicios y `npm run dev` para apps
- Healthcheck y readiness con conectividad real a PostgreSQL
- Tenant context baseline antes de auth completa

## Principios técnicos activos

- TypeScript en frontend y backend
- `Tenant` como límite SaaS por empresa
- `User` como identidad global
- `TenantUser` como membresía con rol por tenant
- `tenant_id` por defecto para futuras entidades de negocio
- IDs internos globales
- códigos visibles únicos por tenant
- preparación para PostgreSQL RLS

## Fuera de alcance en foundation

- lógica de negocio de warehouse
- QR/RFID real
- billing y commercial plans
- self-service tenant onboarding
- RLS productivo completo

