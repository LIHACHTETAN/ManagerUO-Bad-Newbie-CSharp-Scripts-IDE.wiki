# UO.ClearShopList

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.ClearShopList();
```

Удаляет правила автоматической покупки и продажи активного профиля.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Очищает BackNewbieAutoBuyRules и BackNewbieAutoSellRules, выключает общие AutoBuy/AutoSell, обновляет OptionsGump и сохраняет профиль. Список лута не меняется; отсутствие профиля даёт пустое действие.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
