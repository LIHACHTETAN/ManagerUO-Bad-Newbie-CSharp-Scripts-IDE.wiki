# GetWeaponAbilities

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Способности оружия](Runtime-API-06-Weapon-Abilities)

Возвращает массив положительных ID способностей оружия текущего персонажа. Флаг активной способности удаляется из ID. Если персонажа/способностей нет, массив пустой.

## Синтаксис

```text
GetWeaponAbilities() -> Any
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

Связанное полное имя: [UO.GetWeaponAbilities](API-UO-GetWeaponAbilities). Состав перегрузок этого короткого имени указан выше; префикс нельзя автоматически удалять у любой команды.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Практический пример

```vb
VAR abilities = UO.GetWeaponAbilities()
IF GetArrayLength(abilities) > 0 THEN
    UO.Print(CStr(abilities[0]))
END IF
```

### 2. Явные аргументы и сохранение результата

```vb
VAR result = GetWeaponAbilities()
UO.Print(CStr(result))
```

### 3. Получение результата внутри процедуры

```vb
SUB ReadResult()
    VAR result = GetWeaponAbilities()
    UO.Print(CStr(result))
END SUB
ReadResult()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.NativeSubrutineDefinition.Call`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
