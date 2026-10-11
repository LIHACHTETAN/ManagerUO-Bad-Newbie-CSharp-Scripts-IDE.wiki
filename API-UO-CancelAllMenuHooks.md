# UO.CancelAllMenuHooks

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.CancelAllMenuHooks();
```

Удаляет все зарегистрированные автоматические hooks старых серверных меню клиента.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Вызывает ClearMenuHooks менеджера. Удаляются однократные и постоянные правила выбора, включая AutoMenu и WaitMenu. Уже открытые меню эта команда не закрывает; для этого служит CloseMenu.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
