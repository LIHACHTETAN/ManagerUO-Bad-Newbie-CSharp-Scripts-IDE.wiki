# UO.PartyMembersList

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.PartyMembersList();
```

Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.

## Параметры

Параметров нет.

## Возвращает

Array Integer serial участников из локального Party.Members. Пустые записи/Serial=0 исключаются. Массив может быть пустым.

## Поведение

- Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка. Вызов не обновляет группу с сервера и не приглашает участников.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
