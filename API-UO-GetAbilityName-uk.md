# UO.GetAbilityName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повертає ім'я здатності зброї за її каталогом ID.

## Точний синтаксис

```text
UO.GetAbilityName(abilityId:Integer) -> String
```

## Параметри

- `abilityId` — Integer: індексація ID починається із 1; bridge читає AbilityData.Abilities[abilityId-1].

## Повертає

String імені каталогу. Для ID менше 1 або більше довжини каталогу повертається порожній рядок.

## Поведінка

- Читання локальне та не активує здатність. ID каталогу не означає, що здатність є у поточної зброї.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetAbilityName

Повертає ім'я здатності зброї за її каталогом ID. У цій стадії викликаються `GetAbilityName`. Читання локальне та не активує здатність. ID каталогу не означає, що здатність є у поточної зброї.

```csharp
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetAbilityName`.

#### 2. GetAbilityName

Метод `GetAbilityName` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string GetAbilityName(int abilityId) => abilityId >= 1 && abilityId <= AbilityData.Abilities.Length
            ? AbilityData.Abilities[abilityId - 1].Name
            : string.Empty;
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetAbilityName`.

Підсумок зовнішньої команди String імені каталогу. Для ID менше 1 або більше довжини каталогу повертається порожній рядок.


## Приклади

### Перше ім'я

```vb
# Перше ім'я
#
# Повертає ім'я здатності зброї за її каталогом ID.
#
# String імені каталогу. Для ID менше 1 або більше довжини каталогу повертається порожній рядок.

SUB Main()
    # ID 1 відповідає першому елементу каталогу.

    # ID 1 відповідає першому елементу каталогу.
    VAR name = UO.GetAbilityName(1)
    UO.Print(name)
END SUB
```

**Пояснення параметрів і виконання:**

- ID 1 відповідає першому елементу каталогу.

### Зворотній дозвіл

```vb
# Зворотній дозвіл
#
# Повертає ім'я здатності зброї за її каталогом ID.
#
# String імені каталогу. Для ID менше 1 або більше довжини каталогу повертається порожній рядок.

SUB Main()
    # Ім'я повертається ID, знайденому резолвером.

    # Ім'я повертається ID, знайденому резолвером.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        UO.Print(UO.GetAbilityName(id))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Ім'я повертається ID, знайденому резолвером.

### Невірний ID

```vb
# Невірний ID
#
# Повертає ім'я здатності зброї за її каталогом ID.
#
# String імені каталогу. Для ID менше 1 або більше довжини каталогу повертається порожній рядок.

SUB Main()
    # ID 0 повертає рядок довжини 0.

    # ID 0 повертає рядок довжини 0.
    VAR name = UO.GetAbilityName(0)
    UO.Print(STR(Len(name)))
END SUB
```

**Пояснення параметрів і виконання:**

- ID 0 повертає рядок довжини 0.

---

[ru](API-UO-GetAbilityName) · [en](API-UO-GetAbilityName-en) · [uk](API-UO-GetAbilityName-uk) · [de](API-UO-GetAbilityName-de) · [fr](API-UO-GetAbilityName-fr) · [it](API-UO-GetAbilityName-it) · [es](API-UO-GetAbilityName-es) · [zh-tw](API-UO-GetAbilityName-zh-tw) · [ja](API-UO-GetAbilityName-ja) · [ko](API-UO-GetAbilityName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
