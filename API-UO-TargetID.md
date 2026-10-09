# UO.TargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает идентификатор текущего курсора цели.

## Точный синтаксис

```text
UO.TargetID() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Integer — 32 бита ID курсора, а не serial последнего объекта. При отсутствии курсора возвращается 0. Если старший бит установлен, Integer отрицателен; Int2Hex сохраняет его биты. Реальный cursorID=0 и локальный прицел также могут давать 0: проверяйте TargetPresent для определения активности. В этом клиенте специальная ненулевая подстановка для нулевого ID не используется.

## Поведение

- LastTarget/GetSerial("lasttarget") относятся к выбранному объекту, TargetID — к запросу цели. Эти значения нельзя подменять друг другом.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Читает идентификатор текущего курсора цели.

Зарегистрированные формы:
```text
UO.TargetID() -> Any
```

LastTarget/GetSerial("lasttarget") относятся к выбранному объекту, TargetID — к запросу цели. Эти значения нельзя подменять друг другом.

Проверенный фрагмент C#:
```csharp
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetTargetCursorId

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

LastTarget/GetSerial("lasttarget") относятся к выбранному объекту, TargetID — к запросу цели. Эти значения нельзя подменять друг другом.

Проверенный фрагмент C#:
```csharp
public int GetTargetCursorId() => Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetTargetCursorId`.

Integer — 32 бита ID курсора, а не serial последнего объекта. При отсутствии курсора возвращается 0. Если старший бит установлен, Integer отрицателен; Int2Hex сохраняет его биты. Реальный cursorID=0 и локальный прицел также могут давать 0: проверяйте TargetPresent для определения активности. В этом клиенте специальная ненулевая подстановка для нулевого ID не используется.


## Примеры

### Вывести ID активного курсора

```vb
# Вывести ID активного курсора
#
# Читает идентификатор текущего курсора цели.
#
# Integer — 32 бита ID курсора, а не serial последнего объекта. При отсутствии курсора
# возвращается 0. Если старший бит установлен, Integer отрицателен; Int2Hex сохраняет его биты.
# Реальный cursorID=0 и локальный прицел также могут давать 0: проверяйте TargetPresent для
# определения активности. В этом клиенте специальная ненулевая подстановка для нулевого ID не
# используется.

SUB Main()
    # Аргументов нет.
    # Int2Hex позволяет увидеть все биты ID, включая старший бит.

    IF UO.TargetPresent() THEN
        UO.Print(UO.Int2Hex(UO.TargetID()))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Аргументов нет.
- Int2Hex позволяет увидеть все биты ID, включая старший бит.

### Различить два вида ID

```vb
# Различить два вида ID
#
# Читает идентификатор текущего курсора цели.
#
# Integer — 32 бита ID курсора, а не serial последнего объекта. При отсутствии курсора
# возвращается 0. Если старший бит установлен, Integer отрицателен; Int2Hex сохраняет его биты.
# Реальный cursorID=0 и локальный прицел также могут давать 0: проверяйте TargetPresent для
# определения активности. В этом клиенте специальная ненулевая подстановка для нулевого ID не
# используется.

SUB Main()
    # cursor — ID прицела, object — serial объекта.
    # В TargetToObject передают object, а не cursor.

    VAR cursor = UO.TargetID()
    VAR object = UO.GetSerial('lasttarget')
    UO.Print('Cursor: ' + UO.Int2Hex(cursor))
    UO.Print('Object: ' + object)
END SUB
```

**Разбор параметров и выполнения:**

- cursor — ID прицела, object — serial объекта.
- В TargetToObject передают object, а не cursor.

### Проверить после ожидания

```vb
# Проверить после ожидания
#
# Читает идентификатор текущего курсора цели.
#
# Integer — 32 бита ID курсора, а не serial последнего объекта. При отсутствии курсора
# возвращается 0. Если старший бит установлен, Integer отрицателен; Int2Hex сохраняет его биты.
# Реальный cursorID=0 и локальный прицел также могут давать 0: проверяйте TargetPresent для
# определения активности. В этом клиенте специальная ненулевая подстановка для нулевого ID не
# используется.

SUB Main()
    # 1000 — тайм-аут ожидания в миллисекундах.
    # Признаком появления служит результат WaitForTarget; знак cursor для этого не проверяется.

    IF UO.WaitForTarget(1000) THEN
        VAR cursor = UO.TargetID()
        UO.Print('Request: ' + UO.Int2Hex(cursor))
    ELSE
        UO.Print('No cursor arrived')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 1000 — тайм-аут ожидания в миллисекундах.
- Признаком появления служит результат WaitForTarget; знак cursor для этого не проверяется.

---

[ru](API-UO-TargetID) · [en](API-UO-TargetID-en) · [uk](API-UO-TargetID-uk) · [de](API-UO-TargetID-de) · [fr](API-UO-TargetID-fr) · [it](API-UO-TargetID-it) · [es](API-UO-TargetID-es) · [zh-tw](API-UO-TargetID-zh-tw) · [ja](API-UO-TargetID-ja) · [ko](API-UO-TargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
