# UO.EasyObject

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.EasyObject(object? arg0);
void UO.EasyObject(object? arg0, object? arg1);
```

Сохраняет имя объекта без интерактивного запроса target.

## Параметры

- `name` — Имя записи runtime Objects, преобразуемое в String.
- `object` — Необязательный serial/ссылка. Без него сохраняется GetLastObject.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- State.Objects.Set заменяет запись имени. Одноаргументная форма использует последний использованный объект, а не LastTarget. Наличие объекта в мире отдельно не проверяется этой веткой.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
