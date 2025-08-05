# 3. Технический радар и роадмап

## Технический радар

![Технический радар компании «Будущее 2.0»](radar.png)

### Adopt
- PostgreSQL - замена SQL Server 2008
- Kafka - события между доменами
- Redis - кеширование
- Prometheus + Grafana - мониторинг
- Keycloak - аутентификация
- React + Node.js - BI-портал

### Trial
- Apache Iceberg - формат для Data Lake
- Apache Spark - большие данные
- ELK Stack - логирование
- API Gateway - единая точка входа

### Assess
- GraphQL - гибкие запросы
- Apache Airflow - ETL
- DataHub - каталог данных
- Kubernetes - контейнеры

### Hold
- SQL Server 2008 - устарел
- Power Builder - сложно поддерживать
- Apache Camel - заменяем на Kafka
- Legacy DWH - мигрируем

## Круговая диаграмма техрадара (Zalando style)

### Кольцо 1 (Adopt - активно используем)
- PostgreSQL
- Apache Kafka  
- Redis
- Prometheus + Grafana
- Keycloak
- React + Node.js

### Кольцо 2 (Trial - пробуем в пилотах)
- Apache Iceberg
- Apache Spark
- ELK Stack
- API Gateway

### Кольцо 3 (Assess - изучаем)
- GraphQL
- Apache Airflow
- DataHub
- Kubernetes

### Hold (отказываемся)
- SQL Server 2008
- Power Builder
- Apache Camel
- Legacy DWH

## Техрадар (таблица)

| Категория | Adopt | Trial | Assess | Hold |
|---|---|---|---|---|
| Базы данных | PostgreSQL | Apache Iceberg | | SQL Server 2008 |
| Очереди | Apache Kafka | | | Apache Camel |
| Кеширование | Redis | | | |
| Мониторинг | Prometheus + Grafana | ELK Stack | | |
| Аутентификация | Keycloak | | | |
| Frontend | React + Node.js | | | Power Builder |
| Обработка данных | Apache Spark | | | |
| API | | API Gateway | GraphQL | |
| Оркестрация | | | Kubernetes | |
| ETL | | | Apache Airflow | |
| Каталог данных | | | DataHub | |

## Роадмап

### Этап 1: Инфраструктура (1-2 месяца)
- Kafka кластеры
- Мониторинг (Prometheus + Grafana)
- Логирование (ELK)
- Аутентификация (Keycloak)

**Команды**: DevOps
**Ресурсы**: 3-4 инженера

### Этап 2: Домены (3-4 месяца)
- Медицинский домен (PostgreSQL)
- Финансовый домен (PostgreSQL)
- API для доменов
- Событийная архитектура

**Команды**: Backend, Data Engineers
**Ресурсы**: 6-8 разработчиков

### Этап 3: Витрина данных (2-3 месяца)
- BI-портал (React + Node.js)
- Интеграция с Data Lake
- Кеширование (Redis)
- Права доступа

**Команды**: Frontend, BI
**Ресурсы**: 4-5 разработчиков

### Этап 4: Data Lake (2-3 месяца)
- Data Lake (Apache Iceberg)
- Обработка данных (Spark)
- ETL-процессы
- Каталог данных

**Команды**: Data Engineers, Data Scientists
**Ресурсы**: 3-4 специалиста

### Этап 5: Миграция данных (1-2 месяца)
- Миграция медицинских данных
- Миграция финансовых данных
- Синхронизация систем
- Тестирование

**Команды**: Data Engineers, QA
**Ресурсы**: 2-3 специалиста

### Этап 6: Оптимизация (1 месяц)
- Оптимизация запросов
- Настройка алертов
- Документирование
- Обучение команд

**Команды**: DevOps, Data Engineers
**Ресурсы**: 2-3 специалиста

## Принципы

- Поэтапная миграция
- Обратная совместимость
- Безопасность данных
- Обучение команд
