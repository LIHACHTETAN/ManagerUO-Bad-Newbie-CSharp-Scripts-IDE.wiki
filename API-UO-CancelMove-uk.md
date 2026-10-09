# UO.CancelMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Вимикає роздільну здатність подальшого руху скриптом через MoveOff.

## Точний синтаксис

```text
UO.CancelMove() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Викликає MoveOff, який переводить runtime/менеджер у стан MoveEnabled=false. Щоб знову дозволити рух, потрібний MoveOn. Команда не відкочує вже відправлених кроків.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteLegacyManualAlias

Вимикає роздільну здатність подальшого руху скриптом через MoveOff. Викликає MoveOff, який переводить runtime/менеджер у стан MoveEnabled=false. Щоб знову дозволити рух, потрібний MoveOn. Команда не відкочує вже відправлених кроків.

```csharp
case "cancelmove": MoveOff(); break;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. MoveOff

Метод `MoveOff` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `EnableMove`.

```csharp
public void MoveOff() => bridge.EnableMove(false);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `MoveOff`.

#### 3. EnableMove

Метод `EnableMove` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. Читається чи змінюється стан `MoveEnabled`.

```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `EnableMove`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Заборонити рух

```vb
# Заборонити рух
#
# Вимикає роздільну здатність подальшого руху скриптом через MoveOff.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Наступні команди руху враховують вимкнений дозвіл.

    # Наступні команди руху враховують вимкнений дозвіл.
    UO.CancelMove()
END SUB
```

**Пояснення параметрів і виконання:**

- Наступні команди руху враховують вимкнений дозвіл.

### Знову дозволити рух

```vb
# Знову дозволити рух
#
# Вимикає роздільну здатність подальшого руху скриптом через MoveOff.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # MoveOn явно відновлює роздільну здатність.

    # MoveOn явно відновлює роздільну здатність.
    UO.CancelMove()
    UO.MoveOn()
END SUB
```

**Пояснення параметрів і виконання:**

- MoveOn явно відновлює роздільну здатність.

### Захисна зупинка за відсутності з'єднання

```vb
# Захисна зупинка за відсутності з'єднання
#
# Вимикає роздільну здатність подальшого руху скриптом через MoveOff.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Вимкнене з'єднання використовується як умова для заборони наступних кроків.

    # Вимкнене з'єднання використовується як умова для заборони наступних кроків.
    IF NOT UO.Connected THEN
        UO.CancelMove()
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Вимкнене з'єднання використовується як умова для заборони наступних кроків.

---

[ru](API-UO-CancelMove) · [en](API-UO-CancelMove-en) · [uk](API-UO-CancelMove-uk) · [de](API-UO-CancelMove-de) · [fr](API-UO-CancelMove-fr) · [it](API-UO-CancelMove-it) · [es](API-UO-CancelMove-es) · [zh-tw](API-UO-CancelMove-zh-tw) · [ja](API-UO-CancelMove-ja) · [ko](API-UO-CancelMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
