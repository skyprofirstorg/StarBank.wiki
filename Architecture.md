# Архитектура

## Диаграмма компонентов
![Component Diagram](./images/component_diagram.png)

**Компоненты:**
- Recomendation Controller (Spring Boot)
- Recommendation Service (логика рекомендаций)
- Rules (динамические/статические правила)
- PostgreSQL (данные транзакций)
- Spring framework CacheManager(кеш)
- Внешняя аналитическая система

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


