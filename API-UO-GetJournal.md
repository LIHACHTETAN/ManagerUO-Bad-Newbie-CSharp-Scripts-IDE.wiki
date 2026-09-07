# UO.GetJournal

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Чтение журнала](Runtime-API-40-Journal-Reading)

Возвращает текст сохранённой строки журнала. Индекс 0 — самая новая строка, далее в прошлое. Если индекс недоступен, возвращает пустую строку.

## Синтаксис

```text
UO.GetJournal(index:Integer) -> String
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `index` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Самая новая строка

```vb
UO.Print(UO.GetJournal(0))
```

### 2. Предыдущая строка с проверкой пустого текста

```vb
VAR text = UO.GetJournal(1)
IF len(text) > 0 THEN
    UO.Print(text)
END IF
```

### 3. Просмотреть последние пять строк

```vb
FOR index = 0 TO 4
    VAR text = UO.GetJournal(index)
    IF len(text) > 0 THEN
        UO.Print(text)
    END IF
NEXT
```

### 4. Обработка пустого текста

```vb
VAR arg1 = 0 # index
VAR result = UO.GetJournal(arg1)
IF len(result) > 0 THEN
    UO.Print(result)
ELSE
    UO.Print('Empty')
END IF
```

### 5. Поиск текста в результате

```vb
VAR arg1 = 0 # index
VAR result = UO.GetJournal(arg1)
IF contains(LCase(result), 'example') THEN
    UO.Print('Match')
END IF
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.GetJournalText`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
