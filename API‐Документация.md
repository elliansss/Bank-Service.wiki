# API Документация

## Общая информация

REST API для банковской рекомендательной системы. Все эндпоинты возвращают данные в формате JSON.

### Базовый URL

http://localhost:8080/

### Коды ответов
| Код | Описание |
|-----|----------|
| 200 | Успешный запрос |
| 201 | Ресурс создан |
| 400 | Неверный запрос |
| 404 | Ресурс не найден |
| 500 | Внутренняя ошибка сервера |

## Эндпоинты

### 1. Получение рекомендаций (ТЗ-1)

#### `GET /api/recommendations/{userId}`
Возвращает список рекомендаций для указанного пользователя.

**Параметры:**
| Параметр | Тип | Обязательный | Описание |
|----------|-----|--------------|----------|
| userId | string (UUID) | Да | Идентификатор пользователя |

**Пример запроса:**
```bash
curl -X GET "http://localhost:8080/api/recommendations/cd515076-5d8a-44be-930e-8d4fcb79f42d"
Пример ответа:
{
  "userId": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": [
    {
      "id": "147f6a0f-3b91-413b-ab99-87f081d60d5a",
      "name": "Invest 500",
      "text": "Текст рекомендации..."
    }
  ],
  "timestamp": "2024-01-15T10:30:00Z"
}

2. Управление динамическими правилами (ТЗ-2)
GET /api/manager/v1/recommendation-rules
Возвращает список всех динамических правил.

POST /api/manager/v1/recommendation-rules
Создает новое динамическое правило.
Тело запроса:
{
  "name": "Новое правило",
  "description": "Описание правила",
  "text": "Текст рекомендации",
  "sqlQuery": "SELECT user_id FROM transactions WHERE amount > 1000"
}

GET /api/manager/v1/recommendation-rules/{ruleId}
Возвращает правило по его идентификатору.

PUT /api/manager/v1/recommendation-rules/{ruleId}
Обновляет существующее правило.

DELETE /api/manager/v1/recommendation-rules/{ruleId}
Удаляет правило.

3. Статистика срабатываний (ТЗ-3)
GET /rule/stats
Возвращает статистику срабатываний динамических правил.

Пример ответа:
{
  "stats": [
    {
      "ruleId": "550e8400-e29b-41d4-a716-446655440000",
      "count": 42
    }
  ],
  "totalRecommendations": 57,
  "generatedAt": "2024-01-15T10:30:00Z"
}
4. Управление кэшем (ТЗ-3)
POST /management/clear-caches
Сбрасывает все закешированные результаты.

5. Информация о сервисе (ТЗ-3)
GET /management/info
Возвращает информацию о сервисе.

Пример ответа:
{
  "name": "bank-recommendation-service",
  "version": "1.0.0",
  "buildTime": "2024-01-15T10:00:00Z",
  "environment": "development",
  "status": "UP"
}

Swagger UI
Интерактивная документация доступна после запуска приложения:
http://localhost:8080/swagger-ui.html

Ошибки
Формат ошибки:
{
  "timestamp": "2024-01-15T10:30:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Invalid UUID format",
  "path": "/api/recommendations/invalid-uuid"
}
← [[Архитектура]] | [[Развертывание]] →
