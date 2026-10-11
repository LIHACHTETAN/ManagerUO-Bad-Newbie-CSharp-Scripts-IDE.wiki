# UO.DeleteObject

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.DeleteObject(object? arg0);
```

Удаляет сохранённое имя объекта из таблицы runtime.

## Параметры

- `name` — String имени в таблице Objects; удаляется только эта запись.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- При найденном имени удаляет запись и печатает подтверждение; при отсутствующем имени печатает сообщение not found. Серверный объект и его содержимое не удаляются.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
