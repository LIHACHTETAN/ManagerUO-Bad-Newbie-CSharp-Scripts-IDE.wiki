# UO.SetShowZ

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.SetShowZ(object? arg0);
```

Меняет локальный флаг showZ runtime.

## Параметры

- `stateValue` — 0 выключает; любое ненулевое целое включает.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Присваивает showZ значение 0 либо 1 после NumberConversions.ToInt. Эта функция сама не изменяет координаты и не отправляет пакет.
- Это compatibility-хранилище текущего runtime. В проекте нет потребителей private mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
