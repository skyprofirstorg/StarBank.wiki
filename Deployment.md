# Развертывание приложения

## Необходимые сервисы
- PostgreSQL (версия >= 13)
- Redis
- Docker (опционально для контейнеризации)

## Сборка JAR maven
mvn clean package
## Сборка JAR gradle
gradle build

## Запуск maven
java -jar target/starbank-*VERSION*
## Запуск gradle
java -jar build/libs/starbank-*VERSION*