# UO.ContainerOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Скидає призначений одержуючий контейнер runtime.

## Точний синтаксис

```text
UO.ContainerOff() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Викликає UnsetReceivingContainer та записує State.ReceivingContainer=0. Наступні операції Grab без явного призначення використовують рюкзак, якщо він доступний. Предмети не переміщуються та вікно контейнера не закривається.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. UnsetReceivingContainer

Скидає призначений одержуючий контейнер runtime. У цій стадії викликаються `UnsetReceivingContainer`. Викликає UnsetReceivingContainer та записує State.ReceivingContainer=0. Наступні операції Grab без явного призначення використовують рюкзак, якщо він доступний. Предмети не переміщуються та вікно контейнера не закривається.

```csharp
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

Метод `UnsetReceivingContainer` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. Читається чи змінюється стан `ReceivingContainer`.

```csharp
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UnsetReceivingContainer`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### скинути призначення

```vb
# скинути призначення
#
# Скидає призначений одержуючий контейнер runtime.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Стан ReceivingContainer стає 0.

    # Стан ReceivingContainer стає 0.
    UO.ContainerOff()
END SUB
```

**Пояснення параметрів і виконання:**

- Стан ReceivingContainer стає 0.

### Скидання після призначення

```vb
# Скидання після призначення
#
# Скидає призначений одержуючий контейнер runtime.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Призначення очищується; дія не переміщує вміст.

    # Призначення очищується; дія не переміщує вміст.
    UO.SetReceivingContainer('backpack')
    UO.ContainerOff()
END SUB
```

**Пояснення параметрів і виконання:**

- Призначення очищується; дія не переміщує вміст.

### Повторне скидання

```vb
# Повторне скидання
#
# Скидає призначений одержуючий контейнер runtime.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Нульовий стан допускає повторне скидання.

    # Нульовий стан допускає повторне скидання.
    UO.ContainerOff()
    UO.ContainerOff()
END SUB
```

**Пояснення параметрів і виконання:**

- Нульовий стан допускає повторне скидання.

---

[ru](API-UO-ContainerOff) · [en](API-UO-ContainerOff-en) · [uk](API-UO-ContainerOff-uk) · [de](API-UO-ContainerOff-de) · [fr](API-UO-ContainerOff-fr) · [it](API-UO-ContainerOff-it) · [es](API-UO-ContainerOff-es) · [zh-tw](API-UO-ContainerOff-zh-tw) · [ja](API-UO-ContainerOff-ja) · [ko](API-UO-ContainerOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
