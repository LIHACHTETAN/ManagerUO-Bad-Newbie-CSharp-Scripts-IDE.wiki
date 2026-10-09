# UO.IsObjectExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Проверяет наличие не удалённого объекта в локальном мире клиента.

## Точный синтаксис

```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

## Параметры

- `id` — Обязательный serial/ID конкретного объекта: Integer, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает.
- `ObjID` — Обязательный serial/ID конкретного объекта: Integer, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает.

## Возвращает

Integer 1 — serial сейчас разрешается в загруженный предмет или mobile. Integer 0 — объект неизвестен клиенту, удалён либо алиас не установлен. Это не ответ сервера о существовании объекта: предмет вне видимой области может существовать на сервере и давать 0 здесь.

Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся состояние.

## Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После WAIT или другого действия объект и его флаги могут измениться.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Проверяет наличие не удалённого объекта в локальном мире клиента.

Зарегистрированные формы:
```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.

Проверенный фрагмент C#:
```csharp
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. Exists

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Результат относится к моменту чтения. После WAIT или другого действия объект и его флаги могут измениться.

Проверенный фрагмент C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exists`.

Integer 1 — serial сейчас разрешается в загруженный предмет или mobile. Integer 0 — объект неизвестен клиенту, удалён либо алиас не установлен. Это не ответ сервера о существовании объекта: предмет вне видимой области может существовать на сервере и давать 0 здесь.


## Примеры

### Проверить, доступен ли рюкзак

```vb
# Проверить, доступен ли рюкзак
#
# Проверяет наличие не удалённого объекта в локальном мире клиента.
#
# Integer 1 — serial сейчас разрешается в загруженный предмет или mobile. Integer 0 — объект
# неизвестен клиенту, удалён либо алиас не установлен. Это не ответ сервера о существовании
# объекта: предмет вне видимой области может существовать на сервере и давать 0 здесь.

SUB Main()
    # Аргумент backpack — алиас serial рюкзака собственного персонажа.
    # 1 не означает, что содержимое рюкзака уже полностью получено или что он открыт.

    VAR present = UO.IsObjectExists('backpack')
    IF present THEN
        UO.Print('Backpack is loaded')
    ELSE
        UO.Print('Backpack is unavailable')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Аргумент backpack — алиас serial рюкзака собственного персонажа.
- 1 не означает, что содержимое рюкзака уже полностью получено или что он открыт.

### Повторно проверить сохранённый serial

```vb
# Повторно проверить сохранённый serial
#
# Проверяет наличие не удалённого объекта в локальном мире клиента.
#
# Integer 1 — serial сейчас разрешается в загруженный предмет или mobile. Integer 0 — объект
# неизвестен клиенту, удалён либо алиас не установлен. Это не ответ сервера о существовании
# объекта: предмет вне видимой области может существовать на сервере и давать 0 здесь.

SUB Main()
    # target сохраняет конкретный serial. Новое значение lasttarget не подменит его.
    # После паузы 500 мс объект мог уйти из видимости, поэтому проверка выполняется заново.

    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.IsObjectExists(target) THEN
        UO.Print(UO.GetName(target))
    ELSE
        UO.Print('Saved target is no longer loaded')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- target сохраняет конкретный serial. Новое значение lasttarget не подменит его.
- После паузы 500 мс объект мог уйти из видимости, поэтому проверка выполняется заново.

### Отличить форматирование ID от наличия объекта

```vb
# Отличить форматирование ID от наличия объекта
#
# Проверяет наличие не удалённого объекта в локальном мире клиента.
#
# Integer 1 — serial сейчас разрешается в загруженный предмет или mobile. Integer 0 — объект
# неизвестен клиенту, удалён либо алиас не установлен. Это не ответ сервера о существовании
# объекта: предмет вне видимой области может существовать на сервере и давать 0 здесь.

SUB Main()
    # GetSerial форматирует число 1073746484 как 0x40001234, даже если объекта нет.
    # Только следующая проверка сообщает о наличии этого serial в текущем локальном мире.

    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.IsObjectExists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**Разбор параметров и выполнения:**

- GetSerial форматирует число 1073746484 как 0x40001234, даже если объекта нет.
- Только следующая проверка сообщает о наличии этого serial в текущем локальном мире.

---

[ru](API-UO-IsObjectExists) · [en](API-UO-IsObjectExists-en) · [uk](API-UO-IsObjectExists-uk) · [de](API-UO-IsObjectExists-de) · [fr](API-UO-IsObjectExists-fr) · [it](API-UO-IsObjectExists-it) · [es](API-UO-IsObjectExists-es) · [zh-tw](API-UO-IsObjectExists-zh-tw) · [ja](API-UO-IsObjectExists-ja) · [ko](API-UO-IsObjectExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
