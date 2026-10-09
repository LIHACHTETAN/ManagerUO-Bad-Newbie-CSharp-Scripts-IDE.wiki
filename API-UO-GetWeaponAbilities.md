# UO.GetWeaponAbilities

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке.

## Точный синтаксис

```text
UO.GetWeaponAbilities() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Array положительных Integer ID способностей текущего оружия. Старший флаг 0x80 снят; нулевые значения исключены. Без Player — пустой массив.

## Поведение

- Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке. Возвращает доступные ID, а не факт активного режима и не имена.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. GetWeaponAbilities

Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке.

Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке. Возвращает доступные ID, а не факт активного режима и не имена.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetWeaponAbilities`.

#### 2. GetWeaponAbilities

Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке. Возвращает доступные ID, а не факт активного режима и не имена.

Array положительных Integer ID способностей текущего оружия. Старший флаг 0x80 снят; нулевые значения исключены. Без Player — пустой массив.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetWeaponAbilities`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в
# исходном порядке.
#
# Array положительных Integer ID способностей текущего оружия. Старший флаг 0x80 снят; нулевые
# значения исключены. Без Player — пустой массив.

Sub Main()
    # Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в
    # исходном порядке.

    # Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке.
    Dim abilities = UO.GetWeaponAbilities()
    UO.Print(UO.GetArrayLength(abilities))
End Sub
```

**Разбор параметров и выполнения:**

- Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке.

### Явный вариант

```vb
# Явный вариант
#
# Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в
# исходном порядке.
#
# Array положительных Integer ID способностей текущего оружия. Старший флаг 0x80 снят; нулевые
# значения исключены. Без Player — пустой массив.

Sub Main()
    # Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в
    # исходном порядке. Возвращает доступные ID, а не факт активного режима и не имена.

    # Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке. Возвращает доступные ID, а не факт активного режима и не имена.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.GetAbilityName(abilities[0]))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке. Возвращает доступные ID, а не факт активного режима и не имена.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в
# исходном порядке.
#
# Array положительных Integer ID способностей текущего оружия. Старший флаг 0x80 снят; нулевые
# значения исключены. Без Player — пустой массив.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.GetWeaponAbilities()
    UO.Wait(500)
    Dim after = UO.GetWeaponAbilities()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-GetWeaponAbilities) · [en](API-UO-GetWeaponAbilities-en) · [uk](API-UO-GetWeaponAbilities-uk) · [de](API-UO-GetWeaponAbilities-de) · [fr](API-UO-GetWeaponAbilities-fr) · [it](API-UO-GetWeaponAbilities-it) · [es](API-UO-GetWeaponAbilities-es) · [zh-tw](API-UO-GetWeaponAbilities-zh-tw) · [ja](API-UO-GetWeaponAbilities-ja) · [ko](API-UO-GetWeaponAbilities-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
