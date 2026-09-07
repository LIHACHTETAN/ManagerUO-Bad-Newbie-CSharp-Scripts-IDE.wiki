# MemoryStream

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Файлы](Runtime-API-36-Files)

Создаёт пустой двоичный поток в памяти. Методы: Clear(), Length(), Position(), Rewind(), ReadByte(), ToArray(), SaveToFile(path). ReadByte возвращает -1 в конце. Поток можно передать в HTTP_Get; отдельного метода WriteByte в данной реализации нет.

## Синтаксис

```text
MemoryStream() -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = MemoryStream()
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
VAR result = MemoryStream()
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR result = MemoryStream()
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApi.MemoryStream`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
