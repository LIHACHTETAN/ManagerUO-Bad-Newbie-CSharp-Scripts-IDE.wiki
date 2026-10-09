# UO.GetStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Отправляет серверный запрос статуса указанного mobile.

## Точный синтаксис

```text
UO.GetStatus(id:Integer) -> Unit
UO.GetStatus(id:String) -> Unit
```

## Параметры

- `id` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- String-форма разрешает имя через GetObject; Integer-форма передаёт serial прямо. Bridge вызывает GameActions.RequestMobileStatus(world,serial,true). Команда не возвращает данные и не ждёт ответа. Читайте GetHP/GetMaxHP и другие getters отдельно после обновления мира.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetStatus

Отправляет серверный запрос статуса указанного mobile. String-форма разрешает имя через GetObject; Integer-форма передаёт serial прямо. Bridge вызывает GameActions.RequestMobileStatus(world,serial,true). Команда не возвращает данные и не ждёт ответа. Читайте GetHP/GetMaxHP и другие getters отдельно после обновления мира.

```csharp
public void GetStatus(string id) => GetStatus(GetObject(id));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetStatus`.

#### 2. GetStatus

Метод `GetStatus` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetStatus`.

```csharp
public void GetStatus(int id) => bridge.GetStatus(id);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetStatus`.

#### 3. GetStatus

Метод `GetStatus` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void GetStatus(int id)
        {
            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStatus`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Запрос статуса себя

```vb
# Запрос статуса себя
#
# Отправляет серверный запрос статуса указанного mobile.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Отправляется запрос статуса, без ожидания ответа.

    # Отправляется запрос статуса, без ожидания ответа.
    UO.GetStatus('self')
END SUB
```

**Разбор параметров и выполнения:**

- Отправляется запрос статуса, без ожидания ответа.

### Запрос по serial

```vb
# Запрос по serial
#
# Отправляет серверный запрос статуса указанного mobile.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Integer-форма направляет тот же запрос.

    # Integer-форма направляет тот же запрос.
    VAR id = UO.Self()
    UO.GetStatus(id)
END SUB
```

**Разбор параметров и выполнения:**

- Integer-форма направляет тот же запрос.

### Чтение после паузы

```vb
# Чтение после паузы
#
# Отправляет серверный запрос статуса указанного mobile.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Пауза не гарантирует новый ответ; getters возвращают текущую локальную модель.

    # Пауза не гарантирует новый ответ; getters возвращают текущую локальную модель.
    UO.GetStatus('self')
    WAIT(500)
    UO.Print(STR(UO.GetHP())+'/'+STR(UO.GetMaxHP()))
END SUB
```

**Разбор параметров и выполнения:**

- Пауза не гарантирует новый ответ; getters возвращают текущую локальную модель.

---

[ru](API-UO-GetStatus) · [en](API-UO-GetStatus-en) · [uk](API-UO-GetStatus-uk) · [de](API-UO-GetStatus-de) · [fr](API-UO-GetStatus-fr) · [it](API-UO-GetStatus-it) · [es](API-UO-GetStatus-es) · [zh-tw](API-UO-GetStatus-zh-tw) · [ja](API-UO-GetStatus-ja) · [ko](API-UO-GetStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
