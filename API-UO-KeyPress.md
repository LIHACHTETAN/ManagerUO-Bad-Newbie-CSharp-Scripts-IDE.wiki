# UO.KeyPress

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние](Runtime-API-24-Persistent-State)

Эмулирует нажатие клавиши по Windows virtual-key коду. Необязательные count и delay задают число повторений и задержку после каждого нажатия: по умолчанию 1 и 105 мс. Press является алиасом KeyPress. Ввод получает активное окно ОС; команда сама не активирует клиент.

## Синтаксис

```text
UO.KeyPress(key:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer, delay:Integer) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `key` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `count` | Integer control/count/index value (Integer); exact zero/sentinel meaning is documented by this command. |
| `delay` | Delay/timeout in milliseconds; use a non-negative integer (for example 3000 = 3 seconds). |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.KeyPress(1)
```

### 2. Расширенная перегрузка: 3 аргументов

```vb
VAR arg1 = 1 # key
VAR arg2 = 2 # count
VAR arg3 = 100 # delay
UO.KeyPress(arg1, arg2, arg3)
```

### 3. Перегрузка: 2 аргументов

```vb
UO.KeyPress(1, 2)
```

### 4. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 1 # key
    UO.KeyPress(arg1)
END IF
```

### 5. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 1 # key
    UO.KeyPress(arg1)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.KeyPress`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
