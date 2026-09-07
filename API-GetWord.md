# GetWord

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Постоянное состояние](Runtime-API-24-Persistent-State)

Разбивает строку на слова и возвращает слово с индексом ОТ НУЛЯ. Без delimiter используются пробельные символы, пустые части удаляются. Недоступный индекс возвращает пустую строку.

## Синтаксис

```text
GetWord(value:String, wordIndex:Integer) -> String
GetWord(value:String, wordIndex:Integer, delimiter:String) -> String
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

Связанное полное имя: [UO.GetWord](API-UO-GetWord). Состав перегрузок этого короткого имени указан выше; префикс нельзя автоматически удалять у любой команды.

## Параметры

| Имя | Назначение |
| --- | --- |
| `value` | Значение для данной позиции; назначение и поддерживаемые варианты показаны в описании и примерах. |
| `wordIndex` | Integer control/count/index value (Integer); exact zero/sentinel meaning is documented by this command. |
| `delimiter` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Практический пример

```vb
UO.Print(GetWord('one two three', 1)) # two
```

### 2. Расширенная перегрузка: 3 аргументов

```vb
VAR arg1 = 'example' # value
VAR arg2 = 0 # wordIndex
VAR arg3 = 'example' # delimiter
VAR result = GetWord(arg1, arg2, arg3)
UO.Print(CStr(result))
```

### 3. Обработка пустого текста

```vb
VAR arg1 = 'example' # value
VAR arg2 = 0 # wordIndex
VAR result = GetWord(arg1, arg2)
IF len(result) > 0 THEN
    UO.Print(result)
ELSE
    UO.Print('Empty')
END IF
```

### 4. Поиск текста в результате

```vb
VAR arg1 = 'example' # value
VAR arg2 = 0 # wordIndex
VAR result = GetWord(arg1, arg2)
IF contains(LCase(result), 'example') THEN
    UO.Print('Match')
END IF
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApi.GetWord`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
