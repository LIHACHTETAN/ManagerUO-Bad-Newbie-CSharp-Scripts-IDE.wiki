# UO.ReceiveObjectName

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.ReceiveObjectName(object? arg0);
void UO.ReceiveObjectName(object? arg0, object? arg1);
```

Запрашивает имя объекта single-click запросом.

## Параметры

- `id` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `timeout` — Необязательный Integer, миллисекунды; по умолчанию 0. Отрицательное значение не добавляет ожидания.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge.ReceiveObjectName вызывает Click(id), затем ждёт до max(0,timeout), пока GetName(id) пусто; паузы не больше 25 ms. Уже известное имя завершает ожидание сразу.
- Без timeout выполняется только Click. Возвращаемого имени нет: прочитайте GetName отдельно; окончание ожидания может означать timeout.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
