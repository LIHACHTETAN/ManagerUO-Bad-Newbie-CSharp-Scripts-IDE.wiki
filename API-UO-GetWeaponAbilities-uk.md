# UO.GetWeaponAbilities

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID у вихідному порядку.

## Точний синтаксис

```text
UO.GetWeaponAbilities() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Array позитивних Integer ID здібностей поточної зброї. Старший прапор 0x80 знято; нульові значення виключено. Без Player – порожній масив.

## Поведінка

- Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID у вихідному порядку. Повертає доступні ID, а не факт активного режиму та не імена.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. GetWeaponAbilities

Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID у вихідному порядку.

Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID у вихідному порядку. Повертає доступні ID, а не факт активного режиму та не імена.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetWeaponAbilities`.

#### 2. GetWeaponAbilities

Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID у вихідному порядку. Повертає доступні ID, а не факт активного режиму та не імена.

Array позитивних Integer ID здібностей поточної зброї. Старший прапор 0x80 знято; нульові значення виключено. Без Player – порожній масив.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetWeaponAbilities`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID в
# вихідному порядку.
#
# Array позитивних Integer ID здібностей поточної зброї. Старший прапор 0x80 знято; нульові
# значення виключено. Без Player – порожній масив.

Sub Main()
    # Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID в
    # вихідному порядку.

    # Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID у вихідному порядку.
    Dim abilities = UO.GetWeaponAbilities()
    UO.Print(UO.GetArrayLength(abilities))
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID у вихідному порядку.

### Явний варіант

```vb
# Явний варіант
#
# Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID в
# вихідному порядку.
#
# Array позитивних Integer ID здібностей поточної зброї. Старший прапор 0x80 знято; нульові
# значення виключено. Без Player – порожній масив.

Sub Main()
    # Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID в
    # вихідному порядку. Повертає доступні ID, а не факт активного режиму та не імена.

    # Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID у вихідному порядку. Повертає доступні ID, а не факт активного режиму та не імена.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.GetAbilityName(abilities[0]))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID у вихідному порядку. Повертає доступні ID, а не факт активного режиму та не імена.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Bridge читає Player.Abilities, застосовує ((byte)value & 0x7F), зберігає позитивні ID в
# вихідному порядку.
#
# Array позитивних Integer ID здібностей поточної зброї. Старший прапор 0x80 знято; нульові
# значення виключено. Без Player – порожній масив.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.GetWeaponAbilities()
    UO.Wait(500)
    Dim after = UO.GetWeaponAbilities()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-GetWeaponAbilities) · [en](API-UO-GetWeaponAbilities-en) · [uk](API-UO-GetWeaponAbilities-uk) · [de](API-UO-GetWeaponAbilities-de) · [fr](API-UO-GetWeaponAbilities-fr) · [it](API-UO-GetWeaponAbilities-it) · [es](API-UO-GetWeaponAbilities-es) · [zh-tw](API-UO-GetWeaponAbilities-zh-tw) · [ja](API-UO-GetWeaponAbilities-ja) · [ko](API-UO-GetWeaponAbilities-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
