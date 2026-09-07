# UO.BookGetPageText

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Сообщения клиента](Runtime-API-23-Client-Messages)

Reads page text from the currently open `ModernBookGump` first. If no live page text is available, the Yoko compatibility buffer is used as a fallback.

## Синтаксис

```text
UO.BookGetPageText(Page:Any) -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `Page` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Ограничения

The server may not have delivered every book page yet. Opening/navigating the book can cause ClassicUO to request missing page data.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = UO.BookGetPageText(1)
UO.Print(CStr(result))
```

### 2. Явные аргументы и сохранение результата

```vb
VAR arg1 = 1 # Page
VAR result = UO.BookGetPageText(arg1)
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR arg1 = 1 # Page
    VAR result = UO.BookGetPageText(arg1)
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass38_0.<RegisterStealthCompatibility>b__0`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
{
                    int pageNumber = Math.Max(1, Arg(0));
                    string liveText = bridge.BookGetPageText(pageNumber);
                    if (!string.IsNullOrEmpty(liveText))
                        return new InjectionValue(liveText);
                    int page = pageNumber - 1;
                    return new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty);
                }
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
