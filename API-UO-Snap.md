# UO.Snap

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние](Runtime-API-24-Persistent-State)

Сохраняет снимок клиента через TakeScreenshot. Без аргументов выбираются стандартное имя, quality=100 и includeUi=1. quality ограничивается 1–100; includeUi определяет включение интерфейса. Возвращает результат клиентской операции сохранения.

## Синтаксис

```text
UO.Snap() -> Integer
UO.Snap(name:String) -> Integer
UO.Snap(name:String, quality:Integer) -> Integer
UO.Snap(file:Any, quality:Any, includeUI:Any) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `name` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `quality` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `file` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `includeUI` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.Snap()
UO.Print(CStr(result))
```

### 2. Расширенная перегрузка: 3 аргументов

```vb
VAR arg1 = 'example.txt' # file
VAR arg2 = 2 # quality
VAR arg3 = 3 # includeUI
VAR result = UO.Snap(arg1, arg2, arg3)
UO.Print(CStr(result))
```

### 3. Перегрузка: 1 аргументов

```vb
VAR result = UO.Snap('example')
UO.Print(CStr(result))
```

### 4. Перегрузка: 2 аргументов

```vb
VAR result = UO.Snap('example', 2)
UO.Print(CStr(result))
```

### 5. Условие по полученному числу

```vb
VAR result = UO.Snap()
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 6. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR result = UO.Snap()
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.<Register>b__37_13`
- `InjectionScript.Runtime.InjectionApiUO.Snap`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
