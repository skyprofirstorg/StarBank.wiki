# Требования

## User Stories
- **US-1:** Как пользователь, я хочу получать персональные рекомендации банковских продуктов через Telegram-бота.
- **US-2:** Как менеджер, я хочу управлять динамическими правилами и видеть статистику использования.
- **US-3:** Как внешняя система, я хочу сбрасывать кеш приложения и собирать информацию о рекомендациях.

## Нефункциональные требования
- **NFR-1:** Приложение должно обрабатывать минимум 1000 запросов/мин.
- **NFR-2:** Доступность сервиса не ниже 99.9%.
- **NFR-3:** Поддержка масштабирования через Docker/Kubernetes.

## Диаграмма вариантов использования (Use Case Diagram)
```mermaid
flowchart LR
    User((User))
    Manager((Manager))
    External((External System))

    User --> |"Get Recommendations"| UC1([Get Recommendations])
    Manager --> |"Manage Rules"| UC2([Manage Dynamic Rules])
    Manager --> |"View Statistics"| UC3([View Statistics])
    External --> |"Clear Cache"| UC4([Clear Cache])


(Менеджер, Пользователь, Внешняя система)
