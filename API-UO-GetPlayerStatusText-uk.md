# UO.GetPlayerStatusText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Формує короткий текст імені та здоров'я об'єкта.

## Точний синтаксис

```text
UO.GetPlayerStatusText(ObjID:Any) -> Any
```

## Параметри

- `ObjID` — Serial/ID конкретного об'єкта: Integer, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type.

## Повертає

String у форматі "ім'я HP/MaxHP". Наприклад, "Raven 75/100". Для невідомого об'єкта зазвичай " 0/0" з початковим пробілом. Це текст, а не структура, Boolean або відкритий статус-гамп.

## Поведінка

- Читаються GetName/GetHP/GetMaxHP без запиту на оновлення. Не розбирайте текст пробілу для отримання ID або HP: ім'я може містити пробіли, для чисел використовуйте окремі команди getter.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Формує короткий текст імені та здоров'я об'єкта. У цій стадії викликаються `GetName`, `GetHP`, `GetMaxHP`. Читаються GetName/GetHP/GetMaxHP без запиту на оновлення. Не розбирайте текст пробілу для отримання ID або HP: ім'я може містити пробіли, для чисел використовуйте окремі команди getter.

```csharp
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetName

Метод `GetName` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetName`.

#### 3. GetHP

Метод `GetHP` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetHP`.

#### 4. GetMaxHP

Метод `GetMaxHP` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetMaxHP`.

Підсумок зовнішньої команди: String у форматі "ім'я HP/MaxHP". Наприклад, "Raven 75/100". Для невідомого об'єкта зазвичай " 0/0" з початковим пробілом. Це текст, а не структура, Boolean або відкритий статус-гамп.


## Приклади

### Показати своє здоров'я

```vb
# Показати своє здоров'я
#
# Формує короткий текст імені та здоров'я об'єкта.
#
# String у форматі "ім'я HP/MaxHP". Наприклад, "Raven 75/100". Для невідомого об'єкта зазвичай "
# 0/0" з початковим пробілом. Це текст, а не структура, Boolean або відкритий статус-гамп.

SUB Main()
    # ObjID=self – поточний персонаж.
    # Print показує готовий текст у журналі.

    # ObjID=self – поточний персонаж.
    UO.Print(UO.GetPlayerStatusText('self'))
END SUB
```

**Пояснення параметрів і виконання:**

- ObjID=self – поточний персонаж.
- Print показує готовий текст у журналі.

### Перевірити ціль перед показом

```vb
# Перевірити ціль перед показом
#
# Формує короткий текст імені та здоров'я об'єкта.
#
# String у форматі "ім'я HP/MaxHP". Наприклад, "Raven 75/100". Для невідомого об'єкта зазвичай "
# 0/0" з початковим пробілом. Це текст, а не структура, Boolean або відкритий статус-гамп.

SUB Main()
    # ObjID=serial останньої мети.
    # Exists запобігає виведенню невідомого об'єкта як 0/0.

    # ObjID=serial останньої мети.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        UO.Print(UO.GetPlayerStatusText(target))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- ObjID=serial останньої мети.
- Exists запобігає виведенню невідомого об'єкта як 0/0.

### Зберегти два знімки

```vb
# Зберегти два знімки
#
# Формує короткий текст імені та здоров'я об'єкта.
#
# String у форматі "ім'я HP/MaxHP". Наприклад, "Raven 75/100". Для невідомого об'єкта зазвичай "
# 0/0" з початковим пробілом. Це текст, а не структура, Boolean або відкритий статус-гамп.

SUB Main()
    # 500 - мілісекунди між читаннями.
    # Порівнюється текст імені/HP, в повному обсязі характеристики персонажа.

    # 500 - мілісекунди між читаннями.
    VAR before = UO.GetPlayerStatusText('self')
    WAIT(500)
    VAR after = UO.GetPlayerStatusText('self')
    IF before <> after THEN
        UO.Print(after)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 500 - мілісекунди між читаннями.
- Порівнюється текст імені/HP, в повному обсязі характеристики персонажа.

---

[ru](API-UO-GetPlayerStatusText) · [en](API-UO-GetPlayerStatusText-en) · [uk](API-UO-GetPlayerStatusText-uk) · [de](API-UO-GetPlayerStatusText-de) · [fr](API-UO-GetPlayerStatusText-fr) · [it](API-UO-GetPlayerStatusText-it) · [es](API-UO-GetPlayerStatusText-es) · [zh-tw](API-UO-GetPlayerStatusText-zh-tw) · [ja](API-UO-GetPlayerStatusText-ja) · [ko](API-UO-GetPlayerStatusText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
