# UO.EmoteAction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Отправляет строковое имя действия/анимации персонажа в GameActions.EmoteAction.

## Точный синтаксис

```text
UO.EmoteAction(action:Any) -> Unit
```

## Параметры

- `action` — Имя действия, например bow или salute; преобразуется в String. Распознавание действия выполняет GameActions.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Это действие персонажа, не печать фразы в журнал. Команда не возвращает подтверждение сервера и не ждёт анимации.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteLegacyManualAlias

Отправляет строковое имя действия/анимации персонажа в GameActions.EmoteAction. В этой стадии вызываются `EmoteAction`. Это действие персонажа, не печать фразы в журнал. Команда не возвращает подтверждение сервера и не ждёт анимации.

```csharp
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. EmoteAction

Метод `EmoteAction` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void EmoteAction(string action) => Invoke(() => GameActions.EmoteAction(action ?? string.Empty));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `EmoteAction`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Поклон

```vb
# Поклон
#
# Отправляет строковое имя действия/анимации персонажа в GameActions.EmoteAction.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Передаётся имя действия bow.

    # Передаётся имя действия bow.
    UO.EmoteAction('bow')
END SUB
```

**Разбор параметров и выполнения:**

- Передаётся имя действия bow.

### Приветствие

```vb
# Приветствие
#
# Отправляет строковое имя действия/анимации персонажа в GameActions.EmoteAction.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Передаётся имя действия salute.

    # Передаётся имя действия salute.
    UO.EmoteAction('salute')
END SUB
```

**Разбор параметров и выполнения:**

- Передаётся имя действия salute.

### Имя из переменной

```vb
# Имя из переменной
#
# Отправляет строковое имя действия/анимации персонажа в GameActions.EmoteAction.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Строка action передаётся без назначения объектной цели.

    # Строка action передаётся без назначения объектной цели.
    VAR action = 'bow'
    UO.EmoteAction(action)
END SUB
```

**Разбор параметров и выполнения:**

- Строка action передаётся без назначения объектной цели.

---

[ru](API-UO-EmoteAction) · [en](API-UO-EmoteAction-en) · [uk](API-UO-EmoteAction-uk) · [de](API-UO-EmoteAction-de) · [fr](API-UO-EmoteAction-fr) · [it](API-UO-EmoteAction-it) · [es](API-UO-EmoteAction-es) · [zh-tw](API-UO-EmoteAction-zh-tw) · [ja](API-UO-EmoteAction-ja) · [ko](API-UO-EmoteAction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
