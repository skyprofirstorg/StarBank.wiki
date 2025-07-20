# Архитектура

## Диаграмма компонентов
```markdown
```mermaid
graph LR
    User --> |Telegram| Bot[Telegram Bot]
    Bot --> API[Spring Boot API]
    API --> Engine[Recommendation Engine]
    Engine --> DB[(PostgreSQL)]
    Engine --> Cache[(Redis)]
    ExternalSystem --> |Clear Cache| Cache


## Диаграмма деятельности (Activity Diagram)
```mermaid
flowchart LR
    User((User))
    Manager((Manager))
    External((External System))

    User --> |"Get Recommendations"| UC1([Get Recommendations])
    Manager --> |"Manage Rules"| UC2([Manage Dynamic Rules])
    Manager --> |"View Statistics"| UC3([View Statistics])
    External --> |"Clear Cache"| UC4([Clear Cache])


