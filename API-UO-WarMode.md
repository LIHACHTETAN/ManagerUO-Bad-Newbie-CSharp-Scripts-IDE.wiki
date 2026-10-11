# UO.WarMode

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
int UO.WarMode();
void UO.WarMode(object? arg0);
```

Читает или запрашивает боевой режим персонажа.

## Параметры

- `mode` — Необязательный Integer: 0 выключает, любое ненулевое значение включает. Форма без аргументов только читает.

## Возвращает

Без аргументов Integer Boolean: 1 — текущий Player в боевом режиме, 0 — мирный режим/нет Player. С mode — Unit, результата нет.

## Поведение

- WarMode() читает Player.InWarMode локально. WarMode(mode) вызывает GameActions.ToggleWarMode с выбранным режимом; без Player запрос не выполняется.
- Не присваивайте результат формы с аргументом переменной. Немедленное повторное чтение не является сетевым подтверждением.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
