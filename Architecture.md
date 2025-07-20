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


*Алгоритм:*
1. Telegram-бот получает сообщение.
2. API вызывает Recommendation Engine.
3. Алгоритм анализирует транзакции пользователя.
4. Применяются статические и динамические правила.
5. Ответ с рекомендацией отправляется пользователю.
