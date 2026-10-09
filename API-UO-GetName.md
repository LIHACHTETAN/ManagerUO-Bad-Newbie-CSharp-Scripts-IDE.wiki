# UO.GetName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает известное клиенту имя предмета или персонажа.

## Точный синтаксис

```text
UO.GetName() -> String
UO.GetName(ObjID:Any) -> Any
UO.GetName(id:Integer) -> String
UO.GetName(id:String) -> String
```

## Параметры

- `id` — Serial/ID объекта, а не graphic/type. Число, hex-строка, стандартное имя self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse или имя AddObject. Алиас должен быть установлен; существование проверяется Exists. В зарегистрированной форме без аргументов используется self.
- `ObjID` — Serial/ID объекта, а не graphic/type. Число, hex-строка, стандартное имя self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse или имя AddObject. Алиас должен быть установлен; существование проверяется Exists. В зарегистрированной форме без аргументов используется self.

## Возвращает

String — имя объекта. Неизвестный объект или ещё не полученное имя дают пустую строку "". Это не serial, не type и не полный список свойств из tooltip.

## Поведение

- Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется.
- Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetName

Читает известное клиенту имя предмета или персонажа. В этой стадии вызываются `GetName`, `GetGraphics`, `GetColor`, `GetLayer`, `ContainerOf`. Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется. Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.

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

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetName`.

#### 2. GetName

Метод `GetName` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public string GetName() => GetName("self");
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetName`.

#### 3. GetName

Метод `GetName` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public string GetName(string id) => GetName(GetObject(id));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetName`.

#### 4. GetName

Метод `GetName` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetName`.

```csharp
public string GetName(int id) => bridge.GetName(id);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetName`.

#### 5. ExecuteClientApiCompatibility

Метод `ExecuteClientApiCompatibility` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetName`.

```csharp
case "getname":
                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 6. GetName

Метод `GetName` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetName`.

#### 7. GetGraphics

Метод `GetGraphics` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetGraphics`.

#### 8. GetColor

Метод `GetColor` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetColor`.

#### 9. GetLayer

Метод `GetLayer` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLayer`.

#### 10. ContainerOf

Метод `ContainerOf` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ContainerOf`.

Итог внешней команды: String — имя объекта. Неизвестный объект или ещё не полученное имя дают пустую строку "". Это не serial, не type и не полный список свойств из tooltip.


## Примеры

### Вывести имя персонажа

```vb
# Вывести имя персонажа
#
# Читает известное клиенту имя предмета или персонажа.
#
# String — имя объекта. Неизвестный объект или ещё не полученное имя дают пустую строку "". Это
# не serial, не type и не полный список свойств из tooltip.

SUB Main()
    # Без аргумента используется self.
    # Результат — текст имени, его можно выводить напрямую.

    # Без аргумента используется self.
    VAR name = UO.GetName()
    UO.Print(name)
END SUB
```

**Разбор параметров и выполнения:**

- Без аргумента используется self.
- Результат — текст имени, его можно выводить напрямую.

### Обработать неизвестное имя цели

```vb
# Обработать неизвестное имя цели
#
# Читает известное клиенту имя предмета или персонажа.
#
# String — имя объекта. Неизвестный объект или ещё не полученное имя дают пустую строку "". Это
# не serial, не type и не полный список свойств из tooltip.

SUB Main()
    # lasttarget — алиас объекта. GetName не открывает новый target.
    # Пустое имя не доказывает отсутствие объекта: сначала могла прийти информация о serial без
    # имени.

    # lasttarget — алиас объекта. GetName не открывает новый target.
    VAR name = UO.GetName('lasttarget')
    IF name = '' THEN
        UO.Print('Name is not available')
    ELSE
        UO.Print('Target: ' + name)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- lasttarget — алиас объекта. GetName не открывает новый target.
- Пустое имя не доказывает отсутствие объекта: сначала могла прийти информация о serial без имени.

### Сравнить имя без учёта регистра

```vb
# Сравнить имя без учёта регистра
#
# Читает известное клиенту имя предмета или персонажа.
#
# String — имя объекта. Неизвестный объект или ещё не полученное имя дают пустую строку "". Это
# не serial, не type и не полный список свойств из tooltip.

SUB Main()
    # LCASE переводит строку в нижний регистр для сравнения.
    # Имя задаёт сервер и оно может быть локализовано. Для отбора по графическому типу используйте
    # FindType/GetGraphic.

    # LCASE переводит строку в нижний регистр для сравнения.
    VAR name = UO.GetName('lastobject')
    IF LCASE(name) = 'gold' THEN
        UO.Print('Known name matches')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- LCASE переводит строку в нижний регистр для сравнения.
- Имя задаёт сервер и оно может быть локализовано. Для отбора по графическому типу используйте FindType/GetGraphic.

---

[ru](API-UO-GetName) · [en](API-UO-GetName-en) · [uk](API-UO-GetName-uk) · [de](API-UO-GetName-de) · [fr](API-UO-GetName-fr) · [it](API-UO-GetName-it) · [es](API-UO-GetName-es) · [zh-tw](API-UO-GetName-zh-tw) · [ja](API-UO-GetName-ja) · [ko](API-UO-GetName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
