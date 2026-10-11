# UO.Forget

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.Forget(object? arg0);
```

Без сообщения удаляет сохранённое имя из runtime Objects.

## Параметры

- `name` — Имя записи, преобразуемое в String.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Ветка вызывает state.Objects.Remove. В отличие от DeleteObject, эта форма не печатает подтверждение и не сообщает об отсутствующем имени. Объект игрового мира не удаляется.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
