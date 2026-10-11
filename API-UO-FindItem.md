# UO.FindItem

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.FindItem();
```

Читает serial первого результата последнего обычного поиска.

## Параметры

Параметров нет.

## Возвращает

Integer — serial/ID первого найденного объекта, 0 при отсутствии результата. Это числовой serial, тогда как FindType возвращает hex-строку или пустую строку. Не возвращает type.

## Поведение

- Данные принадлежат последнему обычному поиску этого скрипта. FindType с 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround заменяют результаты. Расширенные фильтрованные команды персонажей не обязаны менять этот снимок.
- Новый поиск без совпадений обнуляет FindItem, FindCount и FindFullQuantity и очищает GetFoundItems. Чтение результата само по себе новый поиск не запускает.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
