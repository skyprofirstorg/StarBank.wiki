# Архитектура приложения

## Диаграмма компонентов
```mermaid
graph LR
    User --> |Telegram| Bot[Telegram Bot]
    Bot --> API[Spring Boot API]
    API --> Engine[Recommendation Engine]
    Engine --> DB[(PostgreSQL)]
    Engine --> Cache[(CacheManager)]
    ExternalSystem --> |Clear Cache| Cache
