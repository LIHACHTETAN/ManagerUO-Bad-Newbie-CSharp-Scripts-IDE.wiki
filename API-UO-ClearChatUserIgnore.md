# UO.ClearChatUserIgnore

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.ClearChatUserIgnore();
```

Удаляет все регистронезависимые фильтры имён отправителей JournalManager.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Удаление фильтров не удаляет записи истории и не отменяет текстовые фильтры AddJournalIgnore.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
