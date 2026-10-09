# UO.ClearUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера.

## Точный синтаксис

```text
UO.ClearUserStatics() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- State.UserStatics и менеджерские объекты очищаются. Загруженные файлы карты и реальные серверные предметы не удаляются.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера. В этой стадии вызываются `ClearUserStatics`. Читается или изменяется состояние `UserStatics`. State.UserStatics и менеджерские объекты очищаются. Загруженные файлы карты и реальные серверные предметы не удаляются.

```csharp
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ClearUserStatics

Метод `ClearUserStatics` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ClearUserStatics`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Очистить состояние

```vb
# Очистить состояние
#
# Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера.

    # Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера.
    UO.ClearUserStatics()
END SUB
```

**Разбор параметров и выполнения:**

- Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера.

### Очистить после настройки

```vb
# Очистить после настройки
#
# Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Добавить локальный статик на текущей клетке, затем удалить все пользовательские статики.

    # Добавить локальный статик на текущей клетке, затем удалить все пользовательские статики.
    VAR localStatic = UO.AddUserStatic(0x0CCA,UO.GetX(),UO.GetY(),UO.GetZ(),0,UO.WorldNum())
    UO.ClearUserStatics()
END SUB
```

**Разбор параметров и выполнения:**

- Добавить локальный статик на текущей клетке, затем удалить все пользовательские статики.

### Повторная очистка

```vb
# Повторная очистка
#
# Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Очистка пустого набора допустима и не создаёт новую настройку.

    # Очистка пустого набора допустима и не создаёт новую настройку.
    UO.ClearUserStatics()
    UO.ClearUserStatics()
END SUB
```

**Разбор параметров и выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

---

[ru](API-UO-ClearUserStatics) · [en](API-UO-ClearUserStatics-en) · [uk](API-UO-ClearUserStatics-uk) · [de](API-UO-ClearUserStatics-de) · [fr](API-UO-ClearUserStatics-fr) · [it](API-UO-ClearUserStatics-it) · [es](API-UO-ClearUserStatics-es) · [zh-tw](API-UO-ClearUserStatics-zh-tw) · [ja](API-UO-ClearUserStatics-ja) · [ko](API-UO-ClearUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
