# SMOService Telegram Bot - Полная документация

## 📋 Содержание

- [Обзор](#обзор)
- [Возможности](#возможности)
- [Установка](#установка)
- [Конфигурация](#конфигурация)
- [API для разработчиков](#api-для-разработчиков)
- [Структура проекта](#структура-проекта)
- [Мониторинг и логирование](#мониторинг-и-логирование)
- [Безопасность](#безопасность)
- [Разработка](#разработка)
- [Поддержка](#поддержка)

## 🚀 Обзор

**SMOService Telegram Bot** - это многофункциональный бот для управления SMM сервисами, криптовалютными операциями и различными утилитами. Бот предоставляет полный набор инструментов для работы с социальными сетями, SEO, криптовалютами и включает в себя API для внешних разработчиков.

### Основные технологии:
- **Python 3.11+**
- **aiogram 3.x** - Telegram Bot Framework
- **SQLite** - база данных
- **Redis** - кэширование и состояния
- **aiohttp** - веб-сервер для API
- **Jinja2** - шаблонизация

## ✨ Возможности

### Основные функции
- **Управление заказами** - создание, отслеживание, отмена
- **Кошелек** - управление балансом и платежами
- **Реферальная система** - привлечение пользователей
- **Чеки** - система ваучеров и промокодов
- **Мои боты** - управление подключенными ботами
- **Настройки** - персонализация интерфейса

### 🔓 Криптовалютные функции
- **Стейкинг** - заработок на стейкинге криптовалют
- **NFT** - работа с невзаимозаменяемыми токенами
- **IDO** - первичные предложения токенов
- **iGaming** - игровые платформы
- **Биржа** - торговля криптовалютами
- **Кошелек** - управление криптоактивами

### 🛠️ Утилиты (SMM + SEO)
#### SMM инструменты:
- **Анализ хештегов** - подбор оптимальных хештегов
- **Генератор постов** - создание контента
- **Планировщик контента** - планирование публикаций
- **Анализ конкурентов** - изучение конкурентов
- **Генератор идей** - идеи для контента

#### SEO инструменты:
- **Анализ ключевых слов** - подбор и анализ ключевиков
- **Генератор мета-тегов** - создание SEO-тегов
- **Анализ заголовков** - оптимизация заголовков
- **Проверка ссылок** - анализ ссылочной массы
- **SEO аудит** - комплексная проверка сайта
- **Генератор URL** - создание SEO-friendly ссылок

### API для разработчиков
- **REST API** - полный набор методов для интеграции
- **API ключи** - безопасная аутентификация
- **Rate limiting** - защита от перегрузки
- **Документация** - подробная техническая документация

### 👨‍💻 Административные функции
- **Статистика системы** - мониторинг производительности
- **Аудит безопасности** - проверка безопасности
- **Аналитика пользователей** - статистика и тренды
- **Настройки бота** - конфигурация системы
- **Резервное копирование** - управление бэкапами

## 🛠️ Установка

### Требования
- Python 3.11+
- Redis сервер
- SQLite (встроен в Python)

### Пошаговая установка

1. **Клонирование репозитория**
```bash
git clone https://github.com/SMOService/telegram-mini-app-bot.git
cd telegram-mini-app-bot
```

2. **Создание виртуального окружения**
```bash
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# или
.venv\Scripts\activate  # Windows
```

3. **Установка зависимостей**
```bash
pip install -r requirements.txt
```

4. **Настройка конфигурации**
```bash
cp .env.example .env
# Отредактируйте .env файл с вашими настройками
```

5. **Инициализация базы данных**
```bash
python scripts/init_db.py
```

6. **Запуск бота**
```bash
python main.py
```

## ⚙️ Конфигурация

### Основные переменные окружения (.env)

```env
# Telegram Bot Token
MAIN_BOT_TOKEN=your_bot_token_here

# Redis настройки
REDIS_HOST=localhost
REDIS_PORT=6379

# Веб-сервер
WEB_SERVER_HOST=127.0.0.1
WEB_SERVER_PORT=8002

# Логирование
LOG_LEVEL=INFO
LOG_FILE=logs/bot.log
```

### Структура конфигурации

```python
# core/config.py
class Config:
    MAIN_BOT_TOKEN: str
    REDIS_HOST: str = "localhost"
    REDIS_PORT: int = 6379
    WEB_SERVER_HOST: str = "127.0.0.1"
    WEB_SERVER_PORT: int = 8002
    STAKING_URL: str
    IDO_URL: str
```

## API для разработчиков

### Базовая информация
- **API URL**: `https://smoservice.media/api/v2`
- **HTTP Method**: POST
- **Response Format**: JSON
- **Authentication**: API Key в заголовке `X-API-Key`

### Получение API ключа
1. Откройте бота @SMOServiceBot
2. Перейдите в **Настройки** → ** API Ключи**
3. Нажмите **"Создать новый ключ"**
4. Введите название для ключа
5. Сохраните полученный ключ

### Доступные методы

#### Получение списка сервисов
```bash
curl -X POST https://smoservice.media/api/v2/services \
  -H "X-API-Key: your_api_key_here"
```

#### Создание заказа
```bash
curl -X POST https://smoservice.media/api/v2/add \
  -H "X-API-Key: your_api_key_here" \
  -d "service=1&link=https://instagram.com/username&quantity=100"
```

#### Получение статуса заказа
```bash
curl -X POST https://smoservice.media/api/v2/status \
  -H "X-API-Key: your_api_key_here" \
  -d "order=23501"
```

#### Получение баланса
```bash
curl -X POST https://smoservice.media/api/v2/balance \
  -H "X-API-Key: your_api_key_here"
```

### Примеры интеграции

#### Python
```python
import requests

API_URL = "https://smoservice.media/api/v2"
API_KEY = "your_api_key_here"

headers = {"X-API-Key": API_KEY}

# Получение сервисов
response = requests.post(f"{API_URL}/services", headers=headers)
services = response.json()

# Создание заказа
data = {
    "service": 1,
    "link": "https://instagram.com/username",
    "quantity": 100
}
response = requests.post(f"{API_URL}/add", headers=headers, data=data)
order = response.json()
```

#### PHP
```php
<?php
$api_url = "https://smoservice.media/api/v2";
$api_key = "your_api_key_here";

$headers = ["X-API-Key: $api_key"];

// Получение сервисов
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, "$api_url/services");
curl_setopt($ch, CURLOPT_POST, true);
curl_setopt($ch, CURLOPT_HTTPHEADER, $headers);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);

$response = curl_exec($ch);
$services = json_decode($response, true);
curl_close($ch);
?>
```

#### JavaScript
```javascript
const API_URL = "https://smoservice.media/api/v2";
const API_KEY = "your_api_key_here";

const headers = {
    "X-API-Key": API_KEY,
    "Content-Type": "application/x-www-form-urlencoded"
};

// Получение сервисов
fetch(`${API_URL}/services`, {
    method: "POST",
    headers: headers
})
.then(response => response.json())
.then(data => console.log(data));
```

### Ограничения API
- **Rate Limit**: 1000 запросов в час на один API ключ
- **Максимальный размер заказа**: Зависит от сервиса
- **Минимальный размер заказа**: Зависит от сервиса

## 📁 Структура проекта

```
telegram-mini-app-bot/
├── core/                          # Основная логика
│   ├── api/                       # API модуль
│   │   ├── models.py              # Модели API
│   │   ├── handlers.py            # Обработчики API
│   │   └── utils.py               # Утилиты API
│   ├── handlers/                  # Обработчики бота
│   │   ├── admin/                 # Административные функции
│   │   ├── crypto.py              # Криптовалютные функции
│   │   ├── utilities.py           # SMM/SEO утилиты
│   │   ├── email_verification.py  # Верификация email
│   │   └── api_keys.py            # Управление API ключами
│   ├── keyboards/                 # Клавиатуры
│   │   ├── crypto.py              # Клавиатура крипты
│   │   ├── utilities.py           # Клавиатура утилит
│   │   └── admin.py               # Админские клавиатуры
│   ├── config.py                  # Конфигурация
│   └── text_manager.py            # Управление текстами
├── database/                      # База данных
├── scripts/                       # Скрипты
│   ├── dev_tools/                 # Инструменты разработки
│   ├── monitoring/                # Мониторинг
│   └── backup/                    # Резервное копирование
├── logs/                          # Логи
├── static/                        # Статические файлы
├── main.py                        # Главный файл
├── requirements.txt               # Зависимости
└── README.md                      # Документация
```

## 📊 Мониторинг и логирование

### Система логирования
- **Уровни логирования**: DEBUG, INFO, WARNING, ERROR
- **Файлы логов**: `logs/bot.log`, `logs/errors.log`, `logs/warnings.log`
- **Ротация логов**: Автоматическая архивация старых логов

### Мониторинг системы
- **CPU и RAM** - мониторинг ресурсов
- **База данных** - размер и количество записей
- **API запросы** - статистика использования
- **Ошибки** - отслеживание и уведомления

### Метрики
```bash
# Запуск сбора метрик
python scripts/monitoring/metrics_collector.py

# Просмотр статистики
python scripts/monitoring/system_stats.py
```

## 🔒 Безопасность

### Защита данных
- **Шифрование API ключей** - SHA256 хеширование
- **Rate limiting** - защита от DDoS атак
- **Валидация входных данных** - проверка всех параметров
- **Логирование безопасности** - отслеживание подозрительной активности

### Верификация пользователей
- **Email верификация** - защита от ботов
- **Телефонная верификация** - дополнительная защита
- **Сквозное шифрование** - защита конфиденциальности

### Рекомендации по безопасности
1. Регулярно обновляйте API ключи
2. Используйте HTTPS для всех запросов
3. Не передавайте ключи третьим лицам
4. Мониторьте активность API
5. Отзывайте неиспользуемые ключи

## 🛠️ Разработка

### Настройка окружения разработки
```bash
# Установка инструментов разработки
pip install -r requirements-dev.txt

# Настройка pre-commit хуков
pre-commit install

# Запуск тестов
pytest tests/

# Проверка качества кода
python scripts/dev_tools/code_quality.py
```

### Инструменты разработки
- **Black** - форматирование кода
- **isort** - сортировка импортов
- **flake8** - линтинг
- **mypy** - проверка типов
- **pytest** - тестирование

### Добавление новых функций
1. Создайте обработчик в `core/handlers/`
2. Добавьте клавиатуру в `core/keyboards/`
3. Зарегистрируйте роутер в `main.py`
4. Напишите тесты
5. Обновите документацию

### Логирование изменений
```bash
# Логирование новой функции
python -c "from scripts.dev_tools.change_logger import log_feature_added; log_feature_added('Описание функции', ['файлы'], 'тип')"
```

## 📞 Поддержка

### Документация
- **API документация**: https://github.com/SMOService/telegram-mini-app-bot-api/wiki
- **Техническая поддержка**: [Telegram чат](https://t.me/SMOService)
- **Issues**: https://github.com/TegroTON/SMMPanel-SMOService-Telegram-Bot/issues

### Контакты
- **Email**: support@smoservice.ru
- **Telegram support**: @SMOServiceBot
- **Discord**: [Сервер поддержки](https://smoservice.media/support/)

### Часто задаваемые вопросы

**Q: Как получить API ключ?**
A: Откройте бота, перейдите в Настройки → API Ключи → Создать новый ключ

**Q: Какие лимиты у API?**
A: 1000 запросов в час на один API ключ

**Q: Как добавить новый сервис?**
A: Обратитесь в поддержку или создайте issue на GitHub

**Q: Поддерживается ли веб-хук?**
A: Да, бот поддерживает как polling, так и webhook режимы

## 📄 Лицензия

Этот проект распространяется под лицензией MIT. См. файл [LICENSE](LICENSE) для подробностей.

## Вклад в проект

Мы приветствуем вклад в развитие проекта! Пожалуйста, ознакомьтесь с [CONTRIBUTING.md](CONTRIBUTING.md) для получения подробной информации о том, как внести свой вклад.

---

**SMOService Telegram Bot** - мощный инструмент для управления SMM сервисами и криптовалютными операциями. 🚀