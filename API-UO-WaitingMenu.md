# UO.WaitingMenu

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
int UO.WaitingMenu();
```

Читает _world.ServerMenus.Snapshot().Length != 0.

## Параметры

Параметров нет.

## Возвращает

Integer Boolean: 1 — в ServerMenus есть хотя бы одно меню, 0 — нет. Это наличие меню, не ожидание скрипта.

## Поведение

- Читает _world.ServerMenus.Snapshot().Length != 0. Legacy server menus отделены от обычных серверных gumps и контекстного меню.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
