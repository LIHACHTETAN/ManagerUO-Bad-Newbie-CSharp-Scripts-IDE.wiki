# CharacterTitle

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Идентификация](Runtime-API-07-Identification)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

## Синтаксис

```text
CharacterTitle() -> String
CharacterTitle -> String (чтение без скобок)
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

Связанное полное имя: [UO.CharacterTitle](API-UO-CharacterTitle). Состав перегрузок этого короткого имени указан выше; префикс нельзя автоматически удалять у любой команды.

## Допустимые значения

None; this command's registered overload takes no positional arguments.

## Пропущенные аргументы

No parameters; no argument defaults apply.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
VAR result = CharacterTitle()
UO.Print(CStr(result))
```

### 2. Обработка пустого текста

```vb
VAR result = CharacterTitle()
IF len(result) > 0 THEN
    UO.Print(result)
ELSE
    UO.Print('Empty')
END IF
```

### 3. Поиск текста в результате

```vb
VAR result = CharacterTitle()
IF contains(LCase(result), 'example') THEN
    UO.Print('Match')
END IF
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass40_0.<RegisterCharacterGetterAliases>b__40`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
