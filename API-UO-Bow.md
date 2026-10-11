# UO.Bow

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.Bow();
```

Отправляет действие персонажа bow через GameActions.EmoteAction.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Это анимация/действие персонажа. Команда не возвращает подтверждение сервера и не ждёт окончания анимации.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
