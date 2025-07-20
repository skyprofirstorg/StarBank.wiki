# Развертывание приложения

## Необходимые сервисы
- PostgreSQL (версия >= 13)
- Redis
- Docker (опционально для контейнеризации)

## Сборка JAR
mvn clean package
gradle build

## Запуск 
java -jar target/starbank-*VERSION*
java -jar build/libs/starbank-*VERSION*