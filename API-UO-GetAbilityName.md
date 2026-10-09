# UO.GetAbilityName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Возвращает имя способности оружия по её ID каталога.

## Точный синтаксис

```text
UO.GetAbilityName(abilityId:Integer) -> String
```

## Параметры

- `abilityId` — Integer: индексация ID начинается с 1; bridge читает AbilityData.Abilities[abilityId-1].

## Возвращает

String имени каталога. Для ID меньше 1 или больше длины каталога возвращается пустая строка.

## Поведение

- Чтение локальное и не активирует способность. ID каталога не означает, что способность присутствует у текущего оружия.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetAbilityName

Возвращает имя способности оружия по её ID каталога. В этой стадии вызываются `GetAbilityName`. Чтение локальное и не активирует способность. ID каталога не означает, что способность присутствует у текущего оружия.

```csharp
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetAbilityName`.

#### 2. GetAbilityName

Метод `GetAbilityName` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public string GetAbilityName(int abilityId) => abilityId >= 1 && abilityId <= AbilityData.Abilities.Length
            ? AbilityData.Abilities[abilityId - 1].Name
            : string.Empty;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetAbilityName`.

Итог внешней команды: String имени каталога. Для ID меньше 1 или больше длины каталога возвращается пустая строка.


## Примеры

### Первое имя

```vb
# Первое имя
#
# Возвращает имя способности оружия по её ID каталога.
#
# String имени каталога. Для ID меньше 1 или больше длины каталога возвращается пустая строка.

SUB Main()
    # ID 1 соответствует первому элементу каталога.

    # ID 1 соответствует первому элементу каталога.
    VAR name = UO.GetAbilityName(1)
    UO.Print(name)
END SUB
```

**Разбор параметров и выполнения:**

- ID 1 соответствует первому элементу каталога.

### Обратное разрешение

```vb
# Обратное разрешение
#
# Возвращает имя способности оружия по её ID каталога.
#
# String имени каталога. Для ID меньше 1 или больше длины каталога возвращается пустая строка.

SUB Main()
    # Имя возвращается по ID, найденному резолвером.

    # Имя возвращается по ID, найденному резолвером.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        UO.Print(UO.GetAbilityName(id))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Имя возвращается по ID, найденному резолвером.

### Неверный ID

```vb
# Неверный ID
#
# Возвращает имя способности оружия по её ID каталога.
#
# String имени каталога. Для ID меньше 1 или больше длины каталога возвращается пустая строка.

SUB Main()
    # ID 0 возвращает строку длины 0.

    # ID 0 возвращает строку длины 0.
    VAR name = UO.GetAbilityName(0)
    UO.Print(STR(Len(name)))
END SUB
```

**Разбор параметров и выполнения:**

- ID 0 возвращает строку длины 0.

---

[ru](API-UO-GetAbilityName) · [en](API-UO-GetAbilityName-en) · [uk](API-UO-GetAbilityName-uk) · [de](API-UO-GetAbilityName-de) · [fr](API-UO-GetAbilityName-fr) · [it](API-UO-GetAbilityName-it) · [es](API-UO-GetAbilityName-es) · [zh-tw](API-UO-GetAbilityName-zh-tw) · [ja](API-UO-GetAbilityName-ja) · [ko](API-UO-GetAbilityName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
