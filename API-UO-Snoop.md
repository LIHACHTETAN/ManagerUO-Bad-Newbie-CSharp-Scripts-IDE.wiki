# UO.Snoop

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.Snoop();
void UO.Snoop(object? arg0);
```

Использует контейнер/объект, обычно запрашивая его открытие.

## Параметры

- `container` — Необязательный serial/алиас. По умолчанию bridge.LastTarget. Команда не проверяет IsContainer или принадлежность.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает bridge.UseObject(Arg(0,bridge.LastTarget)). Это обычный double-click запрос, а не отдельный клиентский алгоритм навыка Snooping.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
