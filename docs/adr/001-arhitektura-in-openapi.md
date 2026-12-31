```markdown
# ADR 001: Arhitekturni okvir, večmodulnost in API-first pogodba

- **Status:** Sprejeto (za lokalni razvoj in PR #1; odprte točke se usklajujejo na ravni skupine)
- **Kontekst:** Mikrostoritev `Notifications` mora biti skladna z ostalimi storitvami v ekosistemu F1 Fantasy (`Fantasy`, `Agregator`, `user-info`), da je mogoče združevanje in CI/CD brez prilagajanja.

## Odločitve
1. **Enakomeren sklad:** Java 25, Quarkus 3.40.1.2, Maven Wrapper (`./mvnw`), PostgreSQL 19.
2. **Trije moduli in enosmerne odvisnosti:** `notifications-api` → `notifications-services` → `notifications-persistance` (le `*-api` ima pakiranje `quarkus`; prva dva imata Jandex).
3. **API-first:** Pogodba je v `notifications-api/src/main/resources/META-INF/openapi.yaml`. Vmesniki in modeli se generirajo v `target/` (ne gredo v Git); razredi v `api/` jih samo implementirajo.
4. **Podatkovna izolacija:** Lastna baza `notifications`, imena v slovenščini brez šumnikov / `snake_case` v bazi, `camelCase` v JSON, čas v UTC, brez tujih ključev čez storitve.
5. **Omrežne nastavitve:** Korenska pot `/api/v1`, privzeti port `8084`, konfiguracija prek okoljskih spremenljivk s privzetimi vrednostmi.

## Posledice
- Prvi PR z REST vmesniki uporablja mock podatke v pomnilniku, da je pogodba preverljiva v Swagger UI pred dodajanjem persistence/services.