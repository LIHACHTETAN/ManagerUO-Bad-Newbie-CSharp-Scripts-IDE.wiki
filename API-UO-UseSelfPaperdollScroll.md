# UO.UseSelfPaperdollScroll

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.UseSelfPaperdollScroll();
```

Использует текущего персонажа, обычно открывая paperdoll.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteClientApiCompatibility вызывает bridge.UseObject(bridge.Self). Нет отдельного чтения или нажатия элемента paperdoll; это обычный запрос UseObject для self.
- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
