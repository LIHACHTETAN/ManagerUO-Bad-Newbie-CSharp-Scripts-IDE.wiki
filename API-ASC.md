# ASC

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние](Runtime-API-24-Persistent-State)

ASC(text) возвращает код первого UTF-16 символа или 0 для пустой строки. ASC(text,defaultValue) выполняет другую операцию: преобразует текст в Integer, а при ошибке возвращает defaultValue. Двухаргументная форма понимает шестнадцатеричные строки через NumberConversions.

## Синтаксис

```text
ASC(value:String) -> Integer
ASC(text:String, defaultValue:Integer) -> Integer
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `value` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `text` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `defaultValue` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Практический пример

```vb
UO.Print(CStr(ASC('A'))) # 65
UO.Print(CStr(ASC('0XFF', -1))) # 255
```

### 2. Расширенная перегрузка: 2 аргументов

```vb
VAR arg1 = 'example' # text
VAR arg2 = 2 # defaultValue
VAR result = ASC(arg1, arg2)
UO.Print(CStr(result))
```

### 3. Условие по полученному числу

```vb
VAR arg1 = 'example' # value
VAR result = ASC(arg1)
# Пример порога; выберите подходящий смыслу команды.
IF result > 0 THEN
    UO.Print(CStr(result))
END IF
```

### 4. Результат через собственную функцию

```vb
FUNCTION ReadResult()
    VAR arg1 = 'example' # value
    VAR result = ASC(arg1)
    RETURN result
END FUNCTION
VAR answer = ReadResult()
UO.Print(CStr(answer))
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApi.Asc`
- `InjectionScript.Runtime.InjectionApi.BasicAsc`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
