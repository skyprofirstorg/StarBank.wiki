# StarBank Recommender Bot

## 1. Краткое описание проекта
Telegram-бот, который анализирует транзакции пользователя и рекомендует банковские продукты, используя динамические и статические правила.

### Стек технологий
- **Backend:** Java 21, Spring Boot
- **Database:** PostgreSQL
- **Cache:** Spring Framework CacheManager
- **Messaging:** pengrad
- **Build:** Maven || Gradle
- **API Docs:** OpenAPI/Swagger

---

## 2. Требования

### User Stories
- **US-1:** Как пользователь, я хочу получать персональные рекомендации банковских продуктов через Telegram-бота.
- **US-2:** Как менеджер, я хочу управлять динамическими правилами и видеть статистику использования.
- **US-3:** Как внешняя система, я хочу сбрасывать кеш приложения и собирать информацию о рекомендациях.

### Нефункциональные требования
- **NFR-1:** Приложение должно обрабатывать минимум 1000 запросов/мин.
- **NFR-2:** Доступность сервиса не ниже 99.9%.
- **NFR-3:** Поддержка масштабирования через Docker/Kubernetes.

---

## 3. Таблица отслеживания требований
| ID   | Тип             | Описание                        | GitHub Issue | Merge Request | Branch             |
|------|-----------------|---------------------------------|--------------|---------------|--------------------|
| US-1 | User Story      | Рекомендации                    | #3           | !3            | project            |
| US-2 | User Story      | Добавление динамических правил  | #7           | !7            | hotfix             |
| US-3 | User Story      | Добавление Телеграм Бота        | #9           | !9            | Dev/addbot         |

---

## 4. Архитектура

### Диаграмма компонентов
```mermaid
graph LR
    User --> |Telegram| Bot[Telegram Bot]
    Bot --> API[Spring Boot API]
    API --> Engine[Recommendation Engine]
    Engine --> DB[(PostgreSQL)]
    Engine --> Cache[(ManagerCache)]
    ExternalSystem --> |Clear Cache| Cache
```

### Диаграмма вариантов использования
```mermaid
flowchart LR
    User((User))
    Manager((Manager))
    External((External System))

    User --> UC1[Get Recommendations]
    Manager --> UC2[Manage Dynamic Rules]
    Manager --> UC3[View Statistics]
    External --> UC4[Clear Cache]
```

### Диаграмма деятельности
---
title: Activity Diagram
---
flowchart TD
    User([Пользователь]) --> |Запрос рекомендаций| Bot[Telegram Bot]
    Bot --> |Запрос транзакций| API[API Банка]
    API --> Bot
    Bot --> |Применение правил| Rules[Модуль правил]
    Rules --> Bot
    Bot --> |Отправка рекомендаций| User
    
    Manager([Менеджер]) --> |Изменение правил| Rules
    External([Внешняя система]) --> |Сброс кэша| Bot


---

## 5. REST API
Документация доступна по адресу:  
`http://localhost:8080/swagger-ui.html`

Примеры:
- **GET /api/v1/recommendations/{id}**
- **POST /api/v1/rule** — добавить новое правило.
- **POST /api/v1/Managament/clear-caches** — сбросить кеш.

---

## 6. Развертывание

### Необходимые сервисы
- PostgreSQL (версия >= 13)


### Сборка JAR maven
```bash
mvn clean package
```
### Сборка JAR gradle
```
gradle build
```

### Запуск maven
```bash
java -jar target/starbank-VERSION.jar
```

### Запуск gradle
```bash
java -jar build/libs/starbank-VERSION.jar
```

