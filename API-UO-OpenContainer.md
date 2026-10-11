# UO.OpenContainer

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.OpenContainer(object? arg0);
void UO.OpenContainer(object? arg0, object? arg1);
```

Запрашивает открытие контейнера.

## Параметры

- `id` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `timeout` — Необязательный Integer, миллисекунды; по умолчанию 0. Отрицательное значение не добавляет ожидания.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge.OpenContainer вызывает UseObject(id), затем Wait(timeout), только если timeout>0. Пауза фиксированная; наличие/содержимое контейнера не проверяется.
- Без timeout паузы нет. Не следует считать окончание паузы доказательством открытия или полной загрузки содержимого.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
