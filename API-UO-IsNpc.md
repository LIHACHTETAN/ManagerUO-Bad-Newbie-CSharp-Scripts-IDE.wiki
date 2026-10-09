# UO.IsNpc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Проверяет, является ли объект mobile: NPC, монстр или персонаж игрока, включая self.

## Точный синтаксис

```text
UO.IsNpc() -> Integer
UO.IsNpc(ObjID:Any) -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
```

## Параметры

- `id` — Обязательный serial/ID конкретного объекта: Integer, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Только у IsNpc также зарегистрирована форма без аргументов: используется self.
- `ObjID` — Обязательный serial/ID конкретного объекта: Integer, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Только у IsNpc также зарегистрирована форма без аргументов: используется self.

## Возвращает

Integer 1 — загруженный, не удалённый mobile. Integer 0 — предмет, неизвестный serial или удалённый объект. Название IsNPC не означает «только неигровой персонаж»: собственный персонаж и другие игроки тоже дают 1.

Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся состояние.

## Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После WAIT или другого действия объект и его флаги могут измениться.
- IsNpc и IsNPC — одно имя без учёта регистра. По этому результату нельзя надёжно отличить игрока от NPC; правила такого различения зависят от сервера.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. IsNpc

Проверяет, является ли объект mobile: NPC, монстр или персонаж игрока, включая self.

Зарегистрированные формы:
```text
UO.IsNpc() -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
UO.IsNPC(ObjID:Any) -> Integer
```

Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.

Проверенный фрагмент C#:
```csharp
public int IsNpc() => IsNpc(bridge.Self);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `IsNpc`.

#### 2. IsNpc

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Результат относится к моменту чтения. После WAIT или другого действия объект и его флаги могут измениться.

Проверенный фрагмент C#:
```csharp
public int IsNpc(string id) => IsNpc(GetObject(id));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `IsNpc`.

#### 3. IsNpc

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

IsNpc и IsNPC — одно имя без учёта регистра. По этому результату нельзя надёжно отличить игрока от NPC; правила такого различения зависят от сервера.

Проверенный фрагмент C#:
```csharp
public int IsNpc(int id) => bridge.IsNpc(id);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `IsNpc`.

#### 4. ExecuteClientApiCompatibility

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

IsNpc и IsNPC — одно имя без учёта регистра. По этому результату нельзя надёжно отличить игрока от NPC; правила такого различения зависят от сервера.

Проверенный фрагмент C#:
```csharp
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 5. IsNpc

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

IsNpc и IsNPC — одно имя без учёта регистра. По этому результату нельзя надёжно отличить игрока от NPC; правила такого различения зависят от сервера.

Проверенный фрагмент C#:
```csharp
public int IsNpc(int id) => Invoke(() =>
            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsNpc`.

Integer 1 — загруженный, не удалённый mobile. Integer 0 — предмет, неизвестный serial или удалённый объект. Название IsNPC не означает «только неигровой персонаж»: собственный персонаж и другие игроки тоже дают 1.


## Примеры

### Проверить собственного персонажа

```vb
# Проверить собственного персонажа
#
# Проверяет, является ли объект mobile: NPC, монстр или персонаж игрока, включая self.
#
# Integer 1 — загруженный, не удалённый mobile. Integer 0 — предмет, неизвестный serial или
# удалённый объект. Название IsNPC не означает «только неигровой персонаж»: собственный персонаж
# и другие игроки тоже дают 1.

SUB Main()
    # Пустые скобки выбирают self. mobile — 1/0, а не serial персонажа.
    # Своего персонажа эта команда не исключает.

    VAR mobile = UO.IsNpc()
    IF mobile THEN
        UO.Print('Self is a loaded mobile')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Пустые скобки выбирают self. mobile — 1/0, а не serial персонажа.
- Своего персонажа эта команда не исключает.

### Различить mobile, предмет и неизвестную цель

```vb
# Различить mobile, предмет и неизвестную цель
#
# Проверяет, является ли объект mobile: NPC, монстр или персонаж игрока, включая self.
#
# Integer 1 — загруженный, не удалённый mobile. Integer 0 — предмет, неизвестный serial или
# удалённый объект. Название IsNPC не означает «только неигровой персонаж»: собственный персонаж
# и другие игроки тоже дают 1.

SUB Main()
    # lasttarget должен быть выбран заранее. Exists сначала отделяет неизвестный объект.
    # Вторая проверка получает serial target. Она не классифицирует игрока как врага.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) = 0 THEN
        UO.Print('Target is not loaded')
    ELSE
        IF UO.IsNPC(target) THEN
            UO.Print('Mobile: NPC or player')
        ELSE
            UO.Print('Loaded item')
        END IF
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- lasttarget должен быть выбран заранее. Exists сначала отделяет неизвестный объект.
- Вторая проверка получает serial target. Она не классифицирует игрока как врага.

### Читать хиты только у mobile

```vb
# Читать хиты только у mobile
#
# Проверяет, является ли объект mobile: NPC, монстр или персонаж игрока, включая self.
#
# Integer 1 — загруженный, не удалённый mobile. Integer 0 — предмет, неизвестный serial или
# удалённый объект. Название IsNPC не означает «только неигровой персонаж»: собственный персонаж
# и другие игроки тоже дают 1.

SUB Main()
    # Сначала проверяется тип объекта, затем читаются известные клиенту поля HP.
    # Чужие хиты могут быть нормализованы сервером. IsNpc не запрашивает полный статус.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR hits = UO.GetHP(target)
        VAR maximum = UO.GetMaxHP(target)
        UO.Print('Known hits: ' + STR(hits) + '/' + STR(maximum))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Сначала проверяется тип объекта, затем читаются известные клиенту поля HP.
- Чужие хиты могут быть нормализованы сервером. IsNpc не запрашивает полный статус.

---

[ru](API-UO-IsNpc) · [en](API-UO-IsNpc-en) · [uk](API-UO-IsNpc-uk) · [de](API-UO-IsNpc-de) · [fr](API-UO-IsNpc-fr) · [it](API-UO-IsNpc-it) · [es](API-UO-IsNpc-es) · [zh-tw](API-UO-IsNpc-zh-tw) · [ja](API-UO-IsNpc-ja) · [ko](API-UO-IsNpc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
