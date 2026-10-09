# UO.ContainerOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Сбрасывает назначенный получающий контейнер runtime.

## Точный синтаксис

```text
UO.ContainerOff() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Вызывает UnsetReceivingContainer и записывает State.ReceivingContainer=0. Следующие операции Grab без явного назначения используют рюкзак, если он доступен. Предметы не перемещаются и окно контейнера не закрывается.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. UnsetReceivingContainer

Сбрасывает назначенный получающий контейнер runtime. В этой стадии вызываются `UnsetReceivingContainer`. Вызывает UnsetReceivingContainer и записывает State.ReceivingContainer=0. Следующие операции Grab без явного назначения используют рюкзак, если он доступен. Предметы не перемещаются и окно контейнера не закрывается.

```csharp
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

Метод `UnsetReceivingContainer` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. Читается или изменяется состояние `ReceivingContainer`.

```csharp
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UnsetReceivingContainer`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Сбросить назначение

```vb
# Сбросить назначение
#
# Сбрасывает назначенный получающий контейнер runtime.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Состояние ReceivingContainer становится 0.

    # Состояние ReceivingContainer становится 0.
    UO.ContainerOff()
END SUB
```

**Разбор параметров и выполнения:**

- Состояние ReceivingContainer становится 0.

### Сброс после назначения

```vb
# Сброс после назначения
#
# Сбрасывает назначенный получающий контейнер runtime.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Назначение очищается; действие не перемещает содержимое.

    # Назначение очищается; действие не перемещает содержимое.
    UO.SetReceivingContainer('backpack')
    UO.ContainerOff()
END SUB
```

**Разбор параметров и выполнения:**

- Назначение очищается; действие не перемещает содержимое.

### Повторный сброс

```vb
# Повторный сброс
#
# Сбрасывает назначенный получающий контейнер runtime.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Нулевое состояние допускает повторный сброс.

    # Нулевое состояние допускает повторный сброс.
    UO.ContainerOff()
    UO.ContainerOff()
END SUB
```

**Разбор параметров и выполнения:**

- Нулевое состояние допускает повторный сброс.

---

[ru](API-UO-ContainerOff) · [en](API-UO-ContainerOff-en) · [uk](API-UO-ContainerOff-uk) · [de](API-UO-ContainerOff-de) · [fr](API-UO-ContainerOff-fr) · [it](API-UO-ContainerOff-it) · [es](API-UO-ContainerOff-es) · [zh-tw](API-UO-ContainerOff-zh-tw) · [ja](API-UO-ContainerOff-ja) · [ko](API-UO-ContainerOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
