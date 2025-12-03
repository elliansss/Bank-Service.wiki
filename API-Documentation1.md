Отлично! Теперь создайте страницу **"API-Документация"** в Wiki:

## 🔌 **СТРАНИЦА 4: API-Документация**

**В Wiki нажмите:** "New Page" → Название: `API-Документация`

**Скопируйте весь этот текст:**

```markdown
# API Документация

## Общая информация

REST API для банковской рекомендательной системы. Все эндпоинты возвращают данные в формате JSON.

### Базовый URL
```
http://localhost:8080
```

### Формат данных
- **Content-Type:** `application/json`
- **Ответы:** Все ответы в формате JSON
- **Кодировка:** UTF-8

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
```

**Пример успешного ответа (200 OK):**
```json
{
  "userId": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": [
    {
      "id": "147f6a0f-3b91-413b-ab99-87f081d60d5a",
      "name": "Invest 500",
      "text": "Откройте свой путь к успеху с индивидуальным инвестиционным счетом..."
    }
  ],
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### 2. Управление динамическими правилами (ТЗ-2)

#### `GET /api/manager/v1/recommendation-rules`
Возвращает список всех динамических правил.

**Пример запроса:**
```bash
curl -X GET "http://localhost:8080/api/manager/v1/recommendation-rules"
```

**Пример ответа (200 OK):**
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Инвестиционный продукт для опытных",
    "description": "Продукт для опытных инвесторов",
    "text": "Текст рекомендации",
    "sqlQuery": "SELECT user_id FROM transactions WHERE amount > 50000",
    "isActive": true,
    "createdAt": "2024-01-10T14:30:00Z",
    "updatedAt": "2024-01-12T09:15:00Z"
  }
]
```

#### `POST /api/manager/v1/recommendation-rules`
Создает новое динамическое правило.

**Тело запроса:**
```json
{
  "name": "Новое правило",
  "description": "Описание правила",
  "text": "Текст рекомендации",
  "sqlQuery": "SELECT user_id FROM transactions WHERE amount > 1000"
}
```

#### `GET /api/manager/v1/recommendation-rules/{ruleId}`
Возвращает правило по его идентификатору.

#### `PUT /api/manager/v1/recommendation-rules/{ruleId}`
Обновляет существующее правило.

#### `DELETE /api/manager/v1/recommendation-rules/{ruleId}`
Удаляет правило.

### 3. Статистика срабатываний (ТЗ-3)

#### `GET /rule/stats`
Возвращает статистику срабатываний динамических правил.

**Пример ответа (200 OK):**
```json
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
```

### 4. Управление кэшем (ТЗ-3)

#### `POST /management/clear-caches`
Сбрасывает все закешированные результаты.

**Пример запроса:**
```bash
curl -X POST "http://localhost:8080/management/clear-caches"
```

### 5. Информация о сервисе (ТЗ-3)

#### `GET /management/info`
Возвращает информацию о сервисе.

**Пример ответа (200 OK):**
```json
{
  "name": "bank-recommendation-service",
  "version": "1.0.0",
  "buildTime": "2024-01-15T10:00:00Z",
  "environment": "development",
  "status": "UP"
}
```

## Модели данных

### Recommendation (Рекомендация)
```json
{
  "id": "string (UUID)",
  "name": "string",
  "text": "string"
}
```

### RecommendationResponse (Ответ с рекомендациями)
```json
{
  "userId": "string (UUID)",
  "recommendations": "Array<Recommendation>",
  "timestamp": "string (date-time)"
}
```

### Rule (Правило)
```json
{
  "id": "string (UUID)",
  "name": "string",
  "description": "string",
  "text": "string",
  "sqlQuery": "string",
  "isActive": "boolean",
  "createdAt": "string (date-time)",
  "updatedAt": "string (date-time)"
}
```

### StatisticsResponse (Статистика)
```json
{
  "stats": [
    {
      "ruleId": "string (UUID)",
      "count": "integer"
    }
  ],
  "totalRecommendations": "integer",
  "generatedAt": "string (date-time)"
}
```

## Swagger UI

Интерактивная документация доступна после запуска приложения:

```
http://localhost:8080/swagger-ui.html
```

В Swagger UI можно:
- Просматривать все эндпоинты
- Тестировать API напрямую из браузера
- Скачивать OpenAPI спецификацию

## Примеры использования

### Получить рекомендации для пользователя
```bash
curl -X GET "http://localhost:8080/api/recommendations/cd515076-5d8a-44be-930e-8d4fcb79f42d" \
  -H "Content-Type: application/json"
```

### Создать новое правило
```bash
curl -X POST "http://localhost:8080/api/manager/v1/recommendation-rules" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Правило для активных пользователей",
    "description": "Рекомендация для пользователей с высокой активностью",
    "text": "На основе вашей активности мы рекомендуем...",
    "sqlQuery": "SELECT user_id FROM transactions GROUP BY user_id HAVING COUNT(*) > 100"
  }'
```

### Получить статистику
```bash
curl -X GET "http://localhost:8080/rule/stats" \
  -H "Content-Type: application/json"
```

## Ошибки

### Формат ошибки
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Invalid UUID format",
  "path": "/api/recommendations/invalid-uuid"
}
```

### Распространенные ошибки
| Код | Сообщение | Причина |
|-----|-----------|---------|
| 400 | Invalid UUID format | Неверный формат UUID |
| 404 | User not found | Пользователь не найден |
| 404 | Rule not found | Правило не найдено |
| 400 | SQL query is invalid | Невалидный SQL запрос в правиле |

---

← [[Архитектура]] | [[Развертывание]] →
```

**Создайте страницу и скажите "API-Документация готово"!** 🚀