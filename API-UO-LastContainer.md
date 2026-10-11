# UO.LastContainer

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.LastContainer();
```

Читает serial последнего контейнера.

## Параметры

Параметров нет.

## Возвращает

Integer — сохранённый serial; 0 означает, что serial не установлен. Это не Boolean и не graphic/type; ненулевой ID может уже отсутствовать в мире.

## Поведение

- Источник поля: _world.LastContainer. Команда не выбирает, не использует и не атакует объект.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
