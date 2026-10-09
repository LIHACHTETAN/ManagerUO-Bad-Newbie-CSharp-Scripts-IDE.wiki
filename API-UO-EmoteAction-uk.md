# UO.EmoteAction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Відправляє рядкове ім'я дії/анімації персонажа GameActions.EmoteAction.

## Точний синтаксис

```text
UO.EmoteAction(action:Any) -> Unit
```

## Параметри

- `action` — Ім'я дії, наприклад, bow або salute; перетворюється на String. Розпізнавання дії виконує GameActions.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Це дія персонажа, не друкування фрази в журнал. Команда не повертає підтвердження сервера і не чекає на анімацію.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteLegacyManualAlias

Відправляє рядкове ім'я дії/анімації персонажа GameActions.EmoteAction. У цій стадії викликаються `EmoteAction`. Це дія персонажа, не друкування фрази в журнал. Команда не повертає підтвердження сервера і не чекає на анімацію.

```csharp
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. EmoteAction

Метод `EmoteAction` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void EmoteAction(string action) => Invoke(() => GameActions.EmoteAction(action ?? string.Empty));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `EmoteAction`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Уклін

```vb
# Уклін
#
# Відправляє рядкове ім'я дії/анімації персонажа GameActions.EmoteAction.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Передається ім'я дії bow.

    # Передається ім'я дії bow.
    UO.EmoteAction('bow')
END SUB
```

**Пояснення параметрів і виконання:**

- Передається ім'я дії bow.

### Вітання

```vb
# Вітання
#
# Відправляє рядкове ім'я дії/анімації персонажа GameActions.EmoteAction.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Передається ім'я дії salute.

    # Передається ім'я дії salute.
    UO.EmoteAction('salute')
END SUB
```

**Пояснення параметрів і виконання:**

- Передається ім'я дії salute.

### Ім'я зі змінної

```vb
# Ім'я зі змінної
#
# Відправляє рядкове ім'я дії/анімації персонажа GameActions.EmoteAction.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Рядок action передається без призначення об'єктної мети.

    # Рядок action передається без призначення об'єктної мети.
    VAR action = 'bow'
    UO.EmoteAction(action)
END SUB
```

**Пояснення параметрів і виконання:**

- Рядок action передається без призначення об'єктної мети.

---

[ru](API-UO-EmoteAction) · [en](API-UO-EmoteAction-en) · [uk](API-UO-EmoteAction-uk) · [de](API-UO-EmoteAction-de) · [fr](API-UO-EmoteAction-fr) · [it](API-UO-EmoteAction-it) · [es](API-UO-EmoteAction-es) · [zh-tw](API-UO-EmoteAction-zh-tw) · [ja](API-UO-EmoteAction-ja) · [ko](API-UO-EmoteAction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
