# UO.LastMessage

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
string UO.LastMessage();
```

Читает текст самой новой записи локального журнала.

## Параметры

Параметров нет.

## Возвращает

String — текст новой записи; пустая строка, если журнала нет или сама запись содержит пустой текст.

## Поведение

- Этот getter читает новую запись, но сохраняет прежний выбор GetFoundedText/Line*. Для выбора последней записи используйте LastJournalMessage или Journal(0).
- Первичный справочник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
