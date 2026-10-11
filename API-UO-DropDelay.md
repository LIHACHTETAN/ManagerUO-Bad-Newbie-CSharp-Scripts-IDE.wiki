# UO.DropDelay

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? arg0);
```

Читает или меняет задержку GrabDelay runtime, используемую переносами предметов.

## Параметры

- `value` — Необязательная задержка в миллисекундах; bridge ограничивает до 50..10000.

## Возвращает

Без аргумента Integer с текущей GrabDelay. Форма записи возвращает Unit, хотя метаданные обеих форм содержат Any.

## Поведение

- SetDropDelay и GetDropDelay используют State.GrabDelay. Настройка задаёт клиентскую задержку переносов, а не подтверждение их завершения сервером.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
