# UO.ConsoleEntryUnicodeReply

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.

## Точный синтаксис

```text
UO.ConsoleEntryUnicodeReply(Text:Any) -> Unit
```

## Параметры

- `Text` — Значение, преобразуемое в строку. Пустая строка отправляется как пустой ответ.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Обе команды направляются в ReplyServerPrompt. Тип пакета ASCII/Unicode выбирается по сохранённому состоянию server prompt; имя команды не принуждает отдельную кодировку. При отсутствии активного prompt менеджер не отправляет ответ.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse. В этой стадии вызываются `ReplyServerPrompt`. Обе команды направляются в ReplyServerPrompt. Тип пакета ASCII/Unicode выбирается по сохранённому состоянию server prompt; имя команды не принуждает отдельную кодировку. При отсутствии активного prompt менеджер не отправляет ответ.

```csharp
case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ReplyServerPrompt

Метод `ReplyServerPrompt` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void ReplyServerPrompt(string text) => Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ReplyServerPrompt`.

#### 3. SendServerPromptResponse

Метод `SendServerPromptResponse` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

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

Исходник проекта: `src/ClassicUO.Client/Game/Managers/MessageManager.cs`; функция `SendServerPromptResponse`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Ответ на prompt

```vb
# Ответ на prompt
#
# Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Отправка относится к текущему серверному запросу ввода.

    # Отправка относится к текущему серверному запросу ввода.
    UO.ConsoleEntryUnicodeReply('reply')
END SUB
```

**Разбор параметров и выполнения:**

- Отправка относится к текущему серверному запросу ввода.

### Пустой ответ

```vb
# Пустой ответ
#
# Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Пустой текст передаётся менеджеру как пустой ответ.

    # Пустой текст передаётся менеджеру как пустой ответ.
    UO.ConsoleEntryUnicodeReply('')
END SUB
```

**Разбор параметров и выполнения:**

- Пустой текст передаётся менеджеру как пустой ответ.

### Ответ из переменной

```vb
# Ответ из переменной
#
# Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Имя переменной не влияет на выбранный формат server prompt.

    # Имя переменной не влияет на выбранный формат server prompt.
    VAR reply = 'New item name'
    UO.ConsoleEntryUnicodeReply(reply)
END SUB
```

**Разбор параметров и выполнения:**

- Имя переменной не влияет на выбранный формат server prompt.

---

[ru](API-UO-ConsoleEntryUnicodeReply) · [en](API-UO-ConsoleEntryUnicodeReply-en) · [uk](API-UO-ConsoleEntryUnicodeReply-uk) · [de](API-UO-ConsoleEntryUnicodeReply-de) · [fr](API-UO-ConsoleEntryUnicodeReply-fr) · [it](API-UO-ConsoleEntryUnicodeReply-it) · [es](API-UO-ConsoleEntryUnicodeReply-es) · [zh-tw](API-UO-ConsoleEntryUnicodeReply-zh-tw) · [ja](API-UO-ConsoleEntryUnicodeReply-ja) · [ko](API-UO-ConsoleEntryUnicodeReply-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
