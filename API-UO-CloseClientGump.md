# UO.CloseClientGump

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.CloseClientGump(object? arg0);
```

Удаляет локальные серверные gump, чей ServerSerial совпадает с переданным ID.

## Параметры

- `ID` — Integer/числовой ID gump, сравниваемый с ServerSerial. Это не индекс списка и не local serial.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Перебирает ServerGumpsUnsafe, создаёт снимок всех совпадений и вызывает Dispose. Не отправляет кнопку 0 или результат формы серверу. Если совпадений нет, ничего не меняет.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
