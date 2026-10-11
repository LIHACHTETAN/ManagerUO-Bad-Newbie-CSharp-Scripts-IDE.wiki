# UO.GetAbilityName

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
string UO.GetAbilityName(object? arg0);
```

Возвращает имя способности оружия по её ID каталога.

## Параметры

- `abilityId` — Integer: индексация ID начинается с 1; bridge читает AbilityData.Abilities[abilityId-1].

## Возвращает

String имени каталога. Для ID меньше 1 или больше длины каталога возвращается пустая строка.

## Поведение

- Чтение локальное и не активирует способность. ID каталога не означает, что способность присутствует у текущего оружия.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
