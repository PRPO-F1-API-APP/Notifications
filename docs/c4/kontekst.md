# C4 – Sistemski kontekst (Notifications)

```mermaid
flowchart LR
    Uporabnik["Uporabnik / Odjemalec\n(Web / Swagger UI)"]
    Notif["Notifications\n(Quarkus, :8084/api/v1)"]
    DB[("PostgreSQL 19\n(baza: notifications)")]
    Fantasy["Fantasy\n(rezultati, lestvice)"]
    Agregator["Agregator\n(podatki o dirkah)"]
    UserInfo["user-info\n(profili, preference)"]

    Uporabnik -->|REST / JSON| Notif
    Notif -->|JDBC / Liquibase| DB
    Fantasy -.->|dogodki / poizvedbe - v dogovoru| Notif
    Agregator -.->|dogodki - v dogovoru| Notif
    Notif -.->|profili / ID-ji - v dogovoru| UserInfo