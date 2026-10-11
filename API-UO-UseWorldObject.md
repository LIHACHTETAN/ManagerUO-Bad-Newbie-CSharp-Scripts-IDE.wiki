# UO.UseWorldObject

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.UseWorldObject(object? arg0);
```

Разрешает serialOrName через GetObject и вызывает UseObject. Строковое имя — алиас объекта, не имя graphic/type.

## Параметры

- `id` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `ObjID` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `serialOrName` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- В metadata зарегистрирована прямо на UserObject. Это обычное использование serial, а не поиск во всём серверном мире.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
