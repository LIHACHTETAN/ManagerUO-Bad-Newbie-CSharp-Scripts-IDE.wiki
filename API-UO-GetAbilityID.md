# UO.GetAbilityID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Разрешает имя способности оружия или числовую строку в ID каталога клиента.

## Точный синтаксис

```text
UO.GetAbilityID(abilityName:String) -> Integer
```

## Параметры

- `abilityName` — String: имя AbilityData, имя enum Ability или десятичный ID. Пробелы/пунктуация удаляются при сравнении имён, регистр не учитывается.

## Возвращает

Integer 1..AbilityData.Abilities.Length — известная способность; 0 — неизвестное имя, пустая нормализованная строка или числовой ID вне каталога.

## Поведение

- ResolveClassicUOAbilityId сначала разбирает десятичный int, затем сравнивает нормализованные имена каталога и enum. Команда не активирует способность и не проверяет соответствие текущему оружию.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetAbilityID

Разрешает имя способности оружия или числовую строку в ID каталога клиента. В этой стадии вызываются `ResolveAbility`. ResolveClassicUOAbilityId сначала разбирает десятичный int, затем сравнивает нормализованные имена каталога и enum. Команда не активирует способность и не проверяет соответствие текущему оружию.

```csharp
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetAbilityID`.

#### 2. ResolveAbility

Метод `ResolveAbility` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ResolveAbility`.

#### 3. ResolveClassicUOAbilityId

Метод `ResolveClassicUOAbilityId` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
internal static int ResolveClassicUOAbilityId(string abilityNameOrId)
        {
            string requested = (abilityNameOrId ?? string.Empty).Trim();
            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))
                return numericId >= 1 && numericId <= AbilityData.Abilities.Length ? numericId : 0;

            string normalized = NormalizeAbilityName(requested);
            if (normalized.Length == 0)
                return 0;

            for (int index = 0; index < AbilityData.Abilities.Length; index++)
            {
                if (NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized
                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized)
                    return index + 1;
            }

            return 0;
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ResolveClassicUOAbilityId`.

Итог внешней команды: Integer 1..AbilityData.Abilities.Length — известная способность; 0 — неизвестное имя, пустая нормализованная строка или числовой ID вне каталога.


## Примеры

### Разрешить имя

```vb
# Разрешить имя
#
# Разрешает имя способности оружия или числовую строку в ID каталога клиента.
#
# Integer 1..AbilityData.Abilities.Length — известная способность; 0 — неизвестное имя, пустая
# нормализованная строка или числовой ID вне каталога.

SUB Main()
    # Число обозначает ID каталога, а не применение способности.

    # Число обозначает ID каталога, а не применение способности.
    VAR id = UO.GetAbilityID('Armor Ignore')
    UO.Print(STR(id))
END SUB
```

**Разбор параметров и выполнения:**

- Число обозначает ID каталога, а не применение способности.

### Числовая строка

```vb
# Числовая строка
#
# Разрешает имя способности оружия или числовую строку в ID каталога клиента.
#
# Integer 1..AbilityData.Abilities.Length — известная способность; 0 — неизвестное имя, пустая
# нормализованная строка или числовой ID вне каталога.

SUB Main()
    # Строка 1 проходит числовой путь резолвера.

    # Строка 1 проходит числовой путь резолвера.
    VAR id = UO.GetAbilityID('1')
    UO.Print(STR(id))
END SUB
```

**Разбор параметров и выполнения:**

- Строка 1 проходит числовой путь резолвера.

### Неизвестное имя

```vb
# Неизвестное имя
#
# Разрешает имя способности оружия или числовую строку в ID каталога клиента.
#
# Integer 1..AbilityData.Abilities.Length — известная способность; 0 — неизвестное имя, пустая
# нормализованная строка или числовой ID вне каталога.

SUB Main()
    # Отсутствующее имя возвращает 0.

    # Отсутствующее имя возвращает 0.
    VAR id = UO.GetAbilityID('unknown-example-ability')
    UO.Print(STR(id))
END SUB
```

**Разбор параметров и выполнения:**

- Отсутствующее имя возвращает 0.

---

[ru](API-UO-GetAbilityID) · [en](API-UO-GetAbilityID-en) · [uk](API-UO-GetAbilityID-uk) · [de](API-UO-GetAbilityID-de) · [fr](API-UO-GetAbilityID-fr) · [it](API-UO-GetAbilityID-it) · [es](API-UO-GetAbilityID-es) · [zh-tw](API-UO-GetAbilityID-zh-tw) · [ja](API-UO-GetAbilityID-ja) · [ko](API-UO-GetAbilityID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
