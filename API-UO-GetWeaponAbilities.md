# UO.GetWeaponAbilities

**ClassicUO / Basic IDE**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Combat](UO-Topic-combat)

Возвращает массив положительных ID способностей оружия текущего персонажа. Флаг активной способности удаляется из ID. Если персонажа/способностей нет, массив пустой.

## Синтаксис

```text
UO.GetWeaponAbilities() -> Any
```

Регистр имени не важен. `Any` — динамическое значение Basic; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Примеры

Каждый блок — самостоятельный скрипт из мануала проекта. Параметры демонстрационного объекта/контейнера и условия действия необходимо сопоставить с вашей игровой ситуацией.

### Пример 1

```vb
SUB Main()
    VAR abilities = UO.GetWeaponAbilities()
    IF GetArrayLength(abilities) > 0 THEN
        UO.Print(CStr(abilities[0]))
    END IF
END SUB
```

### Пример 2

```vb
SUB Main()
    VAR result = UO.GetWeaponAbilities()
    UO.Print(CStr(result))
END SUB
```

### Пример 3

```vb
SUB ReadResult()
    VAR result = UO.GetWeaponAbilities()
    UO.Print(CStr(result))
END SUB

SUB Main()
    ReadResult()
END SUB
```

<details>
<summary>Реализация и проверка контракта </summary>

- `InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
