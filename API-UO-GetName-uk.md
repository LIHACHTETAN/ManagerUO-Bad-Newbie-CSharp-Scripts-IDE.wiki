# UO.GetName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає відоме клієнту ім'я предмета чи персонажа.

## Точний синтаксис

```text
UO.GetName() -> String
UO.GetName(ObjID:Any) -> Any
UO.GetName(id:Integer) -> String
UO.GetName(id:String) -> String
```

## Параметри

- `id` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використовується self.
- `ObjID` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використовується self.

## Повертає

String – ім'я об'єкта. Невідомий об'єкт або ще не одержане ім'я дають порожній рядок "". Це не serial, не type і не повний перелік властивостей із tooltip.

## Поведінка

- Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається.
- Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetName

Читає відоме клієнту ім'я предмета чи персонажа. У цій стадії викликаються `GetName`, `GetGraphics`, `GetColor`, `GetLayer`, `ContainerOf`. Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається. Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.

```csharp
return GetName("self");

            return "UNKNOWN";
        }

        public string GetName() => GetName("self");
        public string GetName(string id) => GetName(GetObject(id));
        public string GetName(int id) => bridge.GetName(id);

        public string GetGraphics() => GetGraphics(bridge.Self);
        public string GetGraphics(string id) => GetGraphics(GetObject(id));
        public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";

        public string GetColor() => GetColor(new InjectionValue(bridge.Self));
        public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
        public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
        public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));

        public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetName`.

#### 2. GetName

Метод `GetName` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string GetName() => GetName("self");
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetName`.

#### 3. GetName

Метод `GetName` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string GetName(string id) => GetName(GetObject(id));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetName`.

#### 4. GetName

Метод `GetName` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetName`.

```csharp
public string GetName(int id) => bridge.GetName(id);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetName`.

#### 5. ExecuteClientApiCompatibility

Метод `ExecuteClientApiCompatibility` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetName`.

```csharp
case "getname":
                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 6. GetName

Метод `GetName` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetName`.

#### 7. GetGraphics

Метод `GetGraphics` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetGraphics`.

#### 8. GetColor

Метод `GetColor` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetColor`.

#### 9. GetLayer

Метод `GetLayer` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetLayer`.

#### 10. ContainerOf

Метод `ContainerOf` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ContainerOf`.

Підсумок зовнішньої команди: String – ім'я об'єкта. Невідомий об'єкт або ще не одержане ім'я дають порожній рядок "". Це не serial, не type і не повний перелік властивостей із tooltip.


## Приклади

### Вивести ім'я персонажа

```vb
# Вивести ім'я персонажа
#
# Читає відоме клієнту ім'я предмета чи персонажа.
#
# String – ім'я об'єкта. Невідомий об'єкт або ще не одержане ім'я дають порожній рядок "". Це не
# serial, не type і не повний перелік властивостей із tooltip.

SUB Main()
    # Без аргументу використається self.
    # Результат – текст імені, його можна виводити безпосередньо.

    # Без аргументу використається self.
    VAR name = UO.GetName()
    UO.Print(name)
END SUB
```

**Пояснення параметрів і виконання:**

- Без аргументу використається self.
- Результат – текст імені, його можна виводити безпосередньо.

### Обробити невідоме ім'я мети

```vb
# Обробити невідоме ім'я мети
#
# Читає відоме клієнту ім'я предмета чи персонажа.
#
# String – ім'я об'єкта. Невідомий об'єкт або ще не одержане ім'я дають порожній рядок "". Це не
# serial, не type і не повний перелік властивостей із tooltip.

SUB Main()
    # lasttarget - аліас об'єкта. GetName не відкриває новий target.
    # Пусте ім'я не доводить відсутність об'єкта: спочатку могла прийти інформація про serial без
    # імені.

    # lasttarget - аліас об'єкта. GetName не відкриває новий target.
    VAR name = UO.GetName('lasttarget')
    IF name = '' THEN
        UO.Print('Name is not available')
    ELSE
        UO.Print('Target: ' + name)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- lasttarget - аліас об'єкта. GetName не відкриває новий target.
- Пусте ім'я не доводить відсутність об'єкта: спочатку могла прийти інформація про serial без імені.

### Порівняти ім'я без урахування регістру

```vb
# Порівняти ім'я без урахування регістру
#
# Читає відоме клієнту ім'я предмета чи персонажа.
#
# String – ім'я об'єкта. Невідомий об'єкт або ще не одержане ім'я дають порожній рядок "". Це не
# serial, не type і не повний перелік властивостей із tooltip.

SUB Main()
    # LCASE переводить рядок у нижній регістр для порівняння.
    # Ім'я задає сервер і може бути локалізовано. Для відбору за графічним типом використовуйте
    # FindType/GetGraphic.

    # LCASE переводить рядок у нижній регістр для порівняння.
    VAR name = UO.GetName('lastobject')
    IF LCASE(name) = 'gold' THEN
        UO.Print('Known name matches')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- LCASE переводить рядок у нижній регістр для порівняння.
- Ім'я задає сервер і може бути локалізовано. Для відбору за графічним типом використовуйте FindType/GetGraphic.

---

[ru](API-UO-GetName) · [en](API-UO-GetName-en) · [uk](API-UO-GetName-uk) · [de](API-UO-GetName-de) · [fr](API-UO-GetName-fr) · [it](API-UO-GetName-it) · [es](API-UO-GetName-es) · [zh-tw](API-UO-GetName-zh-tw) · [ja](API-UO-GetName-ja) · [ko](API-UO-GetName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
