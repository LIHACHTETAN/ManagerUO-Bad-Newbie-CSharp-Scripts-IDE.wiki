# UO.Dump

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.Dump();
void UO.Dump(object? arg0);
```

Печатает диагностический снимок известного клиенту объекта.

## Параметры

- `object` — Необязательный serial/ссылка. Без аргумента используется bridge.LastTarget.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Сообщение содержит serial как 0xXXXXXXXX, имя, graphic/type, hue и X/Y/Z. Поля читаются из локальной модели; отсутствующий объект даёт пустое имя и нулевые поля. Команда не запрашивает свежие server properties.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
