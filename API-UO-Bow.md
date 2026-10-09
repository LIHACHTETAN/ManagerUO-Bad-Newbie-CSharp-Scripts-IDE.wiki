# UO.Bow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Отправляет действие персонажа bow через GameActions.EmoteAction.

## Точный синтаксис

```text
UO.Bow() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Это анимация/действие персонажа. Команда не возвращает подтверждение сервера и не ждёт окончания анимации.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Отправляет действие персонажа bow через GameActions.EmoteAction. В этой стадии вызываются `Bow`. Это анимация/действие персонажа. Команда не возвращает подтверждение сервера и не ждёт окончания анимации.

```csharp
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. Bow

Метод `Bow` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Bow`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Поклон

```vb
# Поклон
#
# Отправляет действие персонажа bow через GameActions.EmoteAction.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Отправить один поклон.

    # Отправить один поклон.
    UO.Bow()
END SUB
```

**Разбор параметров и выполнения:**

- Отправить один поклон.

### Поклон при соединении

```vb
# Поклон при соединении
#
# Отправляет действие персонажа bow через GameActions.EmoteAction.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Проверка соединения предшествует отправке действия.

    # Проверка соединения предшествует отправке действия.
    IF UO.Connected THEN
        UO.Bow()
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Проверка соединения предшествует отправке действия.

### Процедура приветствия

```vb
# Процедура приветствия
#
# Отправляет действие персонажа bow через GameActions.EmoteAction.
#
# Unit — возвращаемого значения нет.

SUB Greet()
    # Отправляет один поклон без ожидания анимации.
    UO.Bow()
END SUB

SUB Main()
    # Полностью объявленная процедура отправляет то же действие.

    Greet()
END SUB
```

**Разбор параметров и выполнения:**

- Полностью объявленная процедура отправляет то же действие.

---

[ru](API-UO-Bow) · [en](API-UO-Bow-en) · [uk](API-UO-Bow-uk) · [de](API-UO-Bow-de) · [fr](API-UO-Bow-fr) · [it](API-UO-Bow-it) · [es](API-UO-Bow-es) · [zh-tw](API-UO-Bow-zh-tw) · [ja](API-UO-Bow-ja) · [ko](API-UO-Bow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
