# UO.ClearUserStatics

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.ClearUserStatics();
```

Удаляет все пользовательские static записи runtime и локальные статические объекты менеджера.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- State.UserStatics и менеджерские объекты очищаются. Загруженные файлы карты и реальные серверные предметы не удаляются.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
