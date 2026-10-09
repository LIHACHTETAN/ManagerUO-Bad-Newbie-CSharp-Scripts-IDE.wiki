# UO.CancelMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Отключает разрешение дальнейшего движения скриптом через MoveOff.

## Точный синтаксис

```text
UO.CancelMove() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Вызывает MoveOff, который переводит runtime/менеджер в состояние MoveEnabled=false. Чтобы снова разрешить движение, нужен MoveOn. Команда не откатывает уже отправленные шаги.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteLegacyManualAlias

Отключает разрешение дальнейшего движения скриптом через MoveOff. Вызывает MoveOff, который переводит runtime/менеджер в состояние MoveEnabled=false. Чтобы снова разрешить движение, нужен MoveOn. Команда не откатывает уже отправленные шаги.

```csharp
case "cancelmove": MoveOff(); break;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. MoveOff

Метод `MoveOff` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `EnableMove`.

```csharp
public void MoveOff() => bridge.EnableMove(false);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MoveOff`.

#### 3. EnableMove

Метод `EnableMove` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. Читается или изменяется состояние `MoveEnabled`.

```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `EnableMove`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Запретить движение

```vb
# Запретить движение
#
# Отключает разрешение дальнейшего движения скриптом через MoveOff.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Следующие команды движения учитывают выключенное разрешение.

    # Следующие команды движения учитывают выключенное разрешение.
    UO.CancelMove()
END SUB
```

**Разбор параметров и выполнения:**

- Следующие команды движения учитывают выключенное разрешение.

### Снова разрешить движение

```vb
# Снова разрешить движение
#
# Отключает разрешение дальнейшего движения скриптом через MoveOff.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # MoveOn явно восстанавливает разрешение.

    # MoveOn явно восстанавливает разрешение.
    UO.CancelMove()
    UO.MoveOn()
END SUB
```

**Разбор параметров и выполнения:**

- MoveOn явно восстанавливает разрешение.

### Защитная остановка при отсутствии соединения

```vb
# Защитная остановка при отсутствии соединения
#
# Отключает разрешение дальнейшего движения скриптом через MoveOff.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Отключённое соединение используется как условие для запрета последующих шагов.

    # Отключённое соединение используется как условие для запрета последующих шагов.
    IF NOT UO.Connected THEN
        UO.CancelMove()
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Отключённое соединение используется как условие для запрета последующих шагов.

---

[ru](API-UO-CancelMove) · [en](API-UO-CancelMove-en) · [uk](API-UO-CancelMove-uk) · [de](API-UO-CancelMove-de) · [fr](API-UO-CancelMove-fr) · [it](API-UO-CancelMove-it) · [es](API-UO-CancelMove-es) · [zh-tw](API-UO-CancelMove-zh-tw) · [ja](API-UO-CancelMove-ja) · [ko](API-UO-CancelMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
