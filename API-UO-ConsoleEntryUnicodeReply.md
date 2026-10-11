# UO.ConsoleEntryUnicodeReply

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.ConsoleEntryUnicodeReply(object? arg0);
```

Отвечает текстом на активный серверный prompt через MessageManager.SendServerPromptResponse.

## Параметры

- `Text` — Значение, преобразуемое в строку. Пустая строка отправляется как пустой ответ.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Обе команды направляются в ReplyServerPrompt. Тип пакета ASCII/Unicode выбирается по сохранённому состоянию server prompt; имя команды не принуждает отдельную кодировку. При отсутствии активного prompt менеджер не отправляет ответ.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
