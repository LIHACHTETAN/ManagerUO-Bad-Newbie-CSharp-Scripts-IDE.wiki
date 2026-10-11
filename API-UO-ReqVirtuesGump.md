# UO.ReqVirtuesGump

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.ReqVirtuesGump();
```

Запрашивает окно добродетелей персонажа.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- RequestVirtuesGump при наличии Player вызывает ReplyGump с gumpID=0x1CD, button=1 и serial персонажа. Без Player запроса нет.
- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
