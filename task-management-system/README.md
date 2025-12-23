# Task Management System

Простое RESTful веб-приложение для управления задачами, созданное с использованием Spring Boot.

## Функциональность

Приложение предоставляет REST API для управления задачами с поддержкой следующих операций:

- **GET /api/tasks** - Получить список всех задач
- **GET /api/tasks/{id}** - Получить задачу по ID
- **GET /api/tasks/status/{status}** - Получить задачи по статусу
- **POST /api/tasks** - Создать новую задачу
- **PUT /api/tasks/{id}** - Обновить задачу
- **DELETE /api/tasks/{id}** - Удалить задачу

## Технологии

- Spring Boot 3.4.0
- Spring Web
- Spring Data JPA
- H2 Database (встроенная база данных)
- Spring Security (HTTP Basic Authentication)
- Lombok
- Java 17

## Безопасность

Все эндпоинты защищены базовой аутентификацией:

- **Username:** admin
- **Password:** admin123

## Запуск приложения

1. Убедитесь, что у вас установлены Java 17 и Maven
2. Склонируйте репозиторий
3. Перейдите в директорию проекта
4. Запустите приложение:

```bash
mvn spring-boot:run
```

Приложение будет доступно по адресу: http://localhost:8080

## Консоль H2 Database

Для просмотра и управления данными в базе данных H2 используйте консоль по адресу:
http://localhost:8080/h2-console

Параметры подключения:
- JDBC URL: jdbc:h2:mem:taskdb
- User Name: sa
- Password: password

## Тестирование API

Для тестирования API можно использовать Postman, curl или любой другой HTTP-клиент.

Пример создания задачи:

```bash
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Basic YWRtaW46YWRtaW4xMjM=" \
  -d '{
    "title": "Test Task",
    "description": "This is a test task",
    "status": "Pending"
  }'
```

## Статусы задач

- Pending (В ожидании)
- In Progress (В процессе)
- Completed (Завершено)

## Структура проекта

```
src/
├── main/
│   ├── java/com/example/taskmanagementsystem/
│   │   ├── TaskManagementSystemApplication.java    # Главный класс приложения
│   │   ├── controller/TaskController.java          # REST контроллер
│   │   ├── model/Task.java                         # Модель задачи
│   │   ├── repository/TaskRepository.java          # Репозиторий задач
│   │   └── exception/TaskNotFoundException.java    # Исключение для несуществующих задач
│   └── resources/
│       └── application.yml                         # Конфигурация приложения
```

## Автор

[Ваше имя]

## Лицензия

Этот проект распространяется под лицензией MIT.
