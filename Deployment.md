# Развертывание системы

## Требования к окружению

### Обязательные компоненты
| Компонент | Минимальная версия | Рекомендуемая версия | Назначение |
|-----------|-------------------|----------------------|------------|
| Java | 17 | 17 или выше | Запуск Spring Boot приложения |
| Maven | 3.6 | 3.8+ | Сборка проекта |
| Git | 2.20 | 2.40+ | Клонирование репозитория |

### Опциональные компоненты
| Компонент | Назначение |
|-----------|------------|
| Docker 20.10+ | Контейнеризация |
| PostgreSQL 14+ | Продакшен база данных |
| Redis 6+ | Распределенный кэш |

## Локальное развертывание (для разработки)

### Шаг 1: Клонирование репозитория
```bash
git clone https://github.com/elliansss/Bank-Service.git
cd Bank-Service

Шаг 2: Сборка проекта
# Сборка JAR-архива
mvn clean package

# Или без тестов
mvn clean package -DskipTests

После сборки JAR файл будет доступен по пути:
target/bank-service-1.0.0.jar

Шаг 3: Запуск приложения
# Базовый запуск
java -jar target/bank-service-1.0.0.jar

# С указанием профиля
java -jar target/bank-service-1.0.0.jar --spring.profiles.active=dev

# С дополнительной памятью
java -Xmx512m -Xms256m -jar target/bank-service-1.0.0.jar

Шаг 4: Проверка работоспособности
# Проверка health-check
curl http://localhost:8080/actuator/health

# Проверка информации о сервисе
curl http://localhost:8080/management/info

# Открытие Swagger UI в браузере
open http://localhost:8080/swagger-ui.html

Конфигурация Spring Boot
### Основные переменные окружения:
- `SPRING_PROFILES_ACTIVE` - Активный профиль (по умолчанию: `default`)
- `SERVER_PORT` - Порт приложения (по умолчанию: `8080`)
- `DATASOURCE_TRANSACTION_URL` - URL БД транзакций (обязательно)
- `DATASOURCE_TRANSACTION_USERNAME` - Пользователь БД транзакций (обязательно)
- `DATASOURCE_TRANSACTION_PASSWORD` - Пароль БД транзакций (обязательно)
- `DATASOURCE_RULES_URL` - URL БД правил (обязательно)
- `DATASOURCE_RULES_USERNAME` - Пользователь БД правил (обязательно)
- `DATASOURCE_RULES_PASSWORD` - Пароль БД правил (обязательно)
- `TELEGRAM_BOT_TOKEN` - Токен Telegram бота (для бота)
- `TELEGRAM_BOT_USERNAME` - Имя Telegram бота (по умолчанию: `BankRecommendationBot`)
- `CACHE_TTL_MINUTES` - Время жизни кэша (по умолчанию: `5`)
- `CACHE_MAX_SIZE` - Макс. размер кэша (по умолчанию: `1000`)

Пример файла .env
# Database Configuration
DATASOURCE_TRANSACTION_URL=jdbc:h2:file:./data/transaction
DATASOURCE_TRANSACTION_USERNAME=sa
DATASOURCE_TRANSACTION_PASSWORD=password

DATASOURCE_RULES_URL=jdbc:h2:file:./data/rules
DATASOURCE_RULES_USERNAME=sa
DATASOURCE_RULES_PASSWORD=password

# Telegram Bot
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
TELEGRAM_BOT_USERNAME=BankRecommendationBot

# Cache Configuration
CACHE_TTL_MINUTES=5
CACHE_MAX_SIZE=1000

# Application
SPRING_PROFILES_ACTIVE=dev
SERVER_PORT=8080

Запуск с переменными окружения
# Linux/Mac
export TELEGRAM_BOT_TOKEN="your_token"
export SPRING_PROFILES_ACTIVE=prod
java -jar target/bank-service-1.0.0.jar

# Windows (PowerShell)
$env:TELEGRAM_BOT_TOKEN="your_token"
$env:SPRING_PROFILES_ACTIVE="prod"
java -jar target/bank-service-1.0.0.jar

Развертывание с помощью Docker
Шаг 1: Сборка Docker образа
# Сборка образа
docker build -t bank-recommendation-service:1.0.0 .
Шаг 2: Запуск контейнера
docker run -d \
  --name bank-service \
  -p 8080:8080 \
  -e TELEGRAM_BOT_TOKEN="your_token" \
  -e SPRING_PROFILES_ACTIVE=prod \
  bank-recommendation-service:1.0.0
Шаг 3: Проверка контейнера
# Просмотр логов
docker logs bank-service

# Проверка статуса
docker ps | grep bank-service

# Остановка контейнера
docker stop bank-service

Продакшен развертывание
Конфигурация для production
1. База данных (PostgreSQL вместо H2)
# application-production.properties
spring.datasource.transaction.url=jdbc:postgresql://localhost:5432/transaction_db
spring.datasource.transaction.username=transaction_user
spring.datasource.transaction.password=strong_password

spring.datasource.rules.url=jdbc:postgresql://localhost:5432/rules_db
spring.datasource.rules.username=rules_user
spring.datasource.rules.password=strong_password
2. Redis для распределенного кэша
spring.cache.type=redis
spring.redis.host=localhost
spring.redis.port=6379
spring.redis.password=redis_password
Запуск в production
java -jar target/bank-service-1.0.0.jar \
  --spring.profiles.active=production \
  --server.port=8080

Мониторинг и логирование
Health Checks
# Проверка состояния приложения
curl http://localhost:8080/actuator/health

# Детальная информация
curl http://localhost:8080/actuator/health/details

# Информация о приложении
curl http://localhost:8080/actuator/info

Метрики Prometheus
http://localhost:8080/actuator/prometheus

Логирование
# Настройки логирования в application.properties
logging.level.com.bank=INFO
logging.level.org.springframework.web=DEBUG
logging.file.name=logs/application.log

Устранение неполадок
Распространенные проблемы
Проблема 1: Не запускается приложение
# Проверка порта
netstat -an | grep 8080

# Проверка Java версии
java -version

# Просмотр логов
tail -f logs/application.log
Проблема 2: Ошибки подключения к БД
# Проверка доступности БД
telnet localhost 5432

# Проверка учетных данных
psql -h localhost -U transaction_user -d transaction_db
Проблема 3: Telegram бот не работает
# Проверка токена
echo $TELEGRAM_BOT_TOKEN

# Тестирование API Telegram
curl https://api.telegram.org/bot{YOUR_TOKEN}/getMe
Проблема 4: Недостаточно памяти
# Увеличение памяти JVM
java -Xmx1024m -Xms512m -jar target/bank-service-1.0.0.jar

Логи для отладки
# Просмотр логов приложения
tail -f logs/application.log

# Поиск ошибок
grep -i error logs/application.log

# Мониторинг запросов
grep "GET /api/recommendations" logs/application.log

Обновление версии
Шаг 1: Остановка текущей версии
# Найти PID процесса
jps -l | grep bank-service

# Остановить приложение
kill -15 <PID>
Шаг 2: Обновление кода
git pull origin main
mvn clean package
Шаг 3: Запуск новой версии
java -jar target/bank-service-1.0.0.jar
Шаг 4: Проверка обновления
curl http://localhost:8080/management/info | jq .version

Резервное копирование
База данных правил
# Экспорт данных
pg_dump -h localhost -U rules_user rules_db > rules_backup_$(date +%Y%m%d).sql

# Импорт данных
psql -h localhost -U rules_user rules_db < rules_backup.sql

Конфигурация
# Копирование конфигурационных файлов
cp -r config/ backup/config_$(date +%Y%m%d)/

Полезные команды
# Просмотр использования памяти
jstat -gc <PID>

# Дамп памяти при утечке
jmap -dump:live,format=b,file=heap.bin <PID>

# Профилирование CPU
jstack <PID>

Контакты для поддержки
При возникновении проблем:

Проверьте логи в logs/application.log

Убедитесь в доступности всех зависимостей

Проверьте конфигурацию переменных окружения

Обратитесь к документации или создайте Issue в репозитории

← [[API-Документация]] | [[Отслеживание-требований]] →