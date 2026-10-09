# UO.ConsoleEntryReply

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Відповідає текст на активний серверний prompt через MessageManager.SendServerPromptResponse.

## Точний синтаксис

```text
UO.ConsoleEntryReply(Text:Any) -> Unit
```

## Параметри

- `Text` — Значення, що перетворюється на рядок. Порожній рядок надсилається як порожня відповідь.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- Обидві команди направляються до ReplyServerPrompt. Тип пакету ASCII/Unicode вибирається за збереженим станом server prompt; Ім'я команди не змушує окреме кодування. За відсутності активного prompt менеджер не надсилає відповіді.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Відповідає текст на активний серверний prompt через MessageManager.SendServerPromptResponse. У цій стадії викликаються `ReplyServerPrompt`. Обидві команди направляються до ReplyServerPrompt. Тип пакету ASCII/Unicode вибирається за збереженим станом server prompt; Ім'я команди не змушує окреме кодування. За відсутності активного prompt менеджер не надсилає відповіді.

```csharp
case "consoleentryreply":
                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ReplyServerPrompt

Метод `ReplyServerPrompt` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void ReplyServerPrompt(string text) => Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ReplyServerPrompt`.

#### 3. SendServerPromptResponse

Метод `SendServerPromptResponse` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public void SendServerPromptResponse(string text)
        {
            if (PromptData.Prompt == ConsolePrompt.ASCII)
            {
                NetClient.Socket.Send_ASCIIPromptResponse(_world, text, text.Length < 1);
            }
            else if (PromptData.Prompt == ConsolePrompt.Unicode)
            {
                NetClient.Socket.Send_UnicodePromptResponse(_world, text, Settings.GlobalSettings.Language, text.Length < 1);
            }

            PromptData = default;
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/MessageManager.cs`; функція `SendServerPromptResponse`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Відповідь на prompt

```vb
# Відповідь на prompt
#
# Відповідає текст на активний серверний prompt через MessageManager.SendServerPromptResponse.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Надсилання відноситься до поточного серверного запиту введення.

    # Надсилання відноситься до поточного серверного запиту введення.
    UO.ConsoleEntryReply('reply')
END SUB
```

**Пояснення параметрів і виконання:**

- Надсилання відноситься до поточного серверного запиту введення.

### Порожня відповідь

```vb
# Порожня відповідь
#
# Відповідає текст на активний серверний prompt через MessageManager.SendServerPromptResponse.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Порожній текст передається менеджеру як порожня відповідь.

    # Порожній текст передається менеджеру як порожня відповідь.
    UO.ConsoleEntryReply('')
END SUB
```

**Пояснення параметрів і виконання:**

- Порожній текст передається менеджеру як порожня відповідь.

### Відповідь із змінної

```vb
# Відповідь із змінної
#
# Відповідає текст на активний серверний prompt через MessageManager.SendServerPromptResponse.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Ім'я змінної не впливає на вибраний формат server prompt.

    # Ім'я змінної не впливає на вибраний формат server prompt.
    VAR reply = 'New item name'
    UO.ConsoleEntryReply(reply)
END SUB
```

**Пояснення параметрів і виконання:**

- Ім'я змінної не впливає на вибраний формат server prompt.

---

[ru](API-UO-ConsoleEntryReply) · [en](API-UO-ConsoleEntryReply-en) · [uk](API-UO-ConsoleEntryReply-uk) · [de](API-UO-ConsoleEntryReply-de) · [fr](API-UO-ConsoleEntryReply-fr) · [it](API-UO-ConsoleEntryReply-it) · [es](API-UO-ConsoleEntryReply-es) · [zh-tw](API-UO-ConsoleEntryReply-zh-tw) · [ja](API-UO-ConsoleEntryReply-ja) · [ko](API-UO-ConsoleEntryReply-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
