# UO.GlobalChatChannelsList

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.GlobalChatChannelsList();
```

Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).

## Параметры

Параметров нет.

## Возвращает

Array строк имён каналов, отсортированный по имени. Пустая локальная таблица даёт пустой массив.

## Поведение

- Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name). Список известен клиенту и может быть неполным до серверного обновления.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
