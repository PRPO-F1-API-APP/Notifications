# Notifications

Mikrostoritev za obvestila uporabnikom v sistemu F1 Fantasy (predmet PRPO).

## Tehnološki sklad in moduli
- **Java:** 25 (Temurin), **Quarkus:** 3.40.1.2, **Gradnja:** Maven (`./mvnw`)
- **Baza:** PostgreSQL 19 (ločena baza `notifications`, migracije prek Liquibase)
- **API-first:** OpenAPI 3.0.3 (`notifications-api/src/main/resources/META-INF/openapi.yaml`) + `openapi-generator-maven-plugin` (`jaxrs-spec`)
- **Moduli:**
  - `notifications-persistance` – JPA entitete (`*Entiteta`), Panache repozitoriji, Jandex
  - `notifications-services` – poslovna logika (CDI zrna), Jandex
  - `notifications-api` – REST viri (`ObvestilaResource implements ObvestilaApi`), `application.properties`, `Dockerfile.jvm`

## Lokalni zagon (razvoj)
1. Generiranje virov in prevajanje:
   ```bash
   ./mvnw -B -ntp generate-sources test-compile