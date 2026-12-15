# dbt-базы: 12 команд, которые нужно знать

## Установка

```bash
pip install dbt-core dbt-sqlite
```

## Создание проекта

```bash
# Создать новый проект (выберите SQLite при выборе адаптера)
dbt init dbt_challenge

# Перейти в проект
cd dbt_challenge
```

## Основные команды

### 1. Установка зависимостей

```bash
# Установить пакеты из packages.yml (если есть)
dbt deps
```

> **Важно:** Это всегда первая команда после создания проекта или клонирования из репозитория, если там есть `packages.yml`.

### 2. Загрузка данных (seeds)

```bash
# Загрузить CSV-файлы из папки seeds/ в БД
dbt seed

# Использовать seed в модели
select * from {{ ref('patient_data') }}
```

> **Что такое seeds?** Это CSV-файлы с данными, которые dbt загружает в БД как обычные таблицы. В нашем челлендже — исходные справочники пациентов, врачей и услуг.

### 3. Запуск моделей

```bash
# Запустить все модели
dbt run

# Запустить конкретную модель
dbt run --model stg_patients

# Запустить модель с тегом
dbt run --select tag:staging
# Тег нужно задать в модели: {{ config(tags=['staging']) }}
```

### 4. Запуск моделей И тестов (самая удобная команда)

```bash
# Запустить модели и все тесты одной командой
dbt build
```

> `dbt build` = `dbt run` + `dbt test`. Это ваша основная команда для ежедневной работы.

### 5. Запуск только тестов

```bash
# Запустить все тесты
dbt test

# Запустить тесты для конкретной модели
dbt test --select stg_patients
```

### 6. Компиляция (проверка SQL без выполнения)

```bash
# Скомпилировать все SQL-запросы без выполнения
dbt compile

# Скомпилировать конкретную модель и посмотреть результат
dbt compile --select stg_patients
# Результат в target/compiled/dbt_challenge/<models/staging|marts>/
```

> Компиляция полезна, чтобы увидеть, какой SQL генерирует dbt из ваших моделей с Jinja-шаблонами.

### 7. Документация

```bash
# Сгенерировать документацию на основе schema.yml
dbt docs generate

# Запустить локальный сервер документации
dbt docs serve --port 8080
# Откройте http://localhost:8080 в браузере
```

### 8. Поиск ресурсов

```bash
# Посмотреть, какие модели попадут под селектор (без запуска)
dbt ls --select tag:staging

# Список всех моделей
dbt ls --resource-type model
```

### 9. Логирование

```bash
# Подробный лог для отладки
dbt run --log-level debug
```

### 10. Запуск с переменными

```bash
# Передать переменную в модели
dbt run --vars '{"start_date": "2024-01-01"}'

# Использовать переменную в модели: {{ var('start_date') }}
```

### 11. Очистка

```bash
# Очистить target-директорию (сгенерированные файлы, логи)
dbt clean
```

---

## Структура проекта

```
dbt_challenge/
├── dbt_project.yml          # Конфигурация проекта
├── profiles.yml             # Подключения к БД
├── models/
│   ├── staging/             # Стадия очистки данных
│   └── marts/               # Финальные модели (витрины)
├── seeds/                   # CSV-файлы с данными
├── macros/                  # Переиспользуемые SQL-макросы
└── tests/                   # (опционально, для кастомных SQL-тестов)
```

---

## profiles.yml для SQLite

```yaml
dbt_challenge:
  target: sqlite
  outputs:
    sqlite:
      type: sqlite
      database: ./db/challenge.db  # убедитесь, что папка db/ существует
      threads: 1
```

> **Важно:** 
> - `database` — путь к файлу БД. Можно указать абсолютный путь или относительный от profiles.yml.
> - В SQLite нет schema (как в PostgreSQL), поэтому параметр `schema` не нужен.
> - `threads: 1` — для SQLite всегда 1, она не поддерживает параллельные записи.

---

## Пример модели: models/staging/stg_patient.sql

```sql
{{ config(materialized='view') }}

select
    CODE_LPU,
    FAM,
    IM,
    OT,
    BIRTHDAY,
    case SEX
        when '01' then 'Male'
        when '02' then 'Female'
    end as sex_text
from {{ source('raw', 'patient') }}
where CODE_LPU is not null
```

> **Что здесь происходит:**
> - `{{ config(materialized='view') }}` — создать SQL-представление
> - `{{ source('raw', 'patient') }}` — ссылка на источник данных (нужен `sources.yml`)
> - Для CSV из `seeds/` используйте: `{{ ref('patient_data') }}`

---

## Пример тестов: models/staging/schema.yml

```yaml
version: 2

models:
  - name: stg_patient
    columns:
      - name: CODE_LPU
        tests:
          - unique
          - not_null
      - name: ENP
        tests:
          - unique
```

> **Доступные встроенные тесты:**
> - `unique` — значения должны быть уникальными
> - `not_null` — значения не должны быть NULL
> - `accepted_values` — значения должны быть из списка
> - `relationships` — ссылочная целостность

---

## Пример настройки dbt_project.yml

```yaml
name: 'dbt_challenge'
version: '1.0'
config-version: 2

profile: 'dbt_challenge'

model-paths: ["models"]
analysis-paths: []
test-paths: []
seed-paths: ["seeds"]
macro-paths: ["macros"]
asset-paths: []

target-path: "target/"
clean-targets:
  - "target"
  - "dbt_packages"
```

> **Ключевые параметры:**
> - `profile` — имя профиля из profiles.yml
> - `model-paths`, `seed-paths` и т.д. — пути к папкам с разными типами файлов
> - `target-path` — куда сохранять скомпилированные файлы и логи

---

## Макросы dbt

```jinja
{{ ref('model_name') }}          # Ссылка на другую модель или seed
{{ var('var_name') }}           # Переменная, переданная через --vars
{{ config(materialized='table') }}  # Конфигурация модели
{{ source('package', 'table') }}   # Ссылка на источник из sources.yml
```

> **ref() vs source():**
> - `{{ ref('model_name') }}` — для моделей и seeds, которые уже есть в проекте
> - `{{ source('package', 'table') }}` — для внешних источников, описанных в `sources.yml`
> - В нашем челлендже вы, скорее всего, будете использовать `ref()` для CSV из `seeds/`

---

## Типы materialization

| Тип | Описание |
|-----|----------|
| `table` | Полностью пересоздаваемая таблица |
| `view` | SQL-представление (легкое, не хранит данные) |
| `incremental` | Добавляет только новые записи |
| `ephemeral` | Подставляется как CTE в другие модели |

> **Что выбрать для нашего челленджа:**
> - **Staging-модели** — `view` или `table` (зависит от объёма данных)
> - **Marts-модели** — `table` (финальные витрины)
> - **Справочники** — `table` (dim_patient, dim_lpu и т.д.)
