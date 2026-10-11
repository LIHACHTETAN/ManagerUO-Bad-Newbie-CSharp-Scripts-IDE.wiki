# UO.MenuPresent

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.MenuPresent();
```

MenuPresent прямо вызывает WaitingMenu.

## Параметры

Параметров нет.

## Возвращает

Integer Boolean: 1 — есть server menu, 0 — нет.

## Поведение

- MenuPresent прямо вызывает WaitingMenu. Не проверяет GetGumpsCount, контекстные меню или зарегистрированные hooks.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
