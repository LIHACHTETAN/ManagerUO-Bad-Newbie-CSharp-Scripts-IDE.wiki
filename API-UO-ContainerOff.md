# UO.ContainerOff

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.ContainerOff();
```

Сбрасывает назначенный получающий контейнер runtime.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- Вызывает UnsetReceivingContainer и записывает State.ReceivingContainer=0. Следующие операции Grab без явного назначения используют рюкзак, если он доступен. Предметы не перемещаются и окно контейнера не закрывается.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
