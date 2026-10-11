# UO.GlobalChatActiveChannel

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.GlobalChatActiveChannel();
```

Читает ChatManager.CurrentChannelName.

## Параметры

Параметров нет.

## Возвращает

String — CurrentChannelName либо пустая строка, если канал не выбран.

## Поведение

- Читает ChatManager.CurrentChannelName. Пустая строка — отсутствие имени, не код ошибки; вход в канал сам не выполняется.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
