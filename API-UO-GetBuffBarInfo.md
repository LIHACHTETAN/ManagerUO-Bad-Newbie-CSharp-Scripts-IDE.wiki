# UO.GetBuffBarInfo

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.GetBuffBarInfo();
```

Возвращает снимок buff icons текущего персонажа.

## Параметры

Параметров нет.

## Возвращает

Array строк формата type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 для Timer=uint.MaxValue; иначе max(0,Timer-Time.Ticks). Нет персонажа/иконок — пустой массив.

## Поведение

- Данные берутся из Player.BuffIcons.Values, без запроса серверу. Значение remainingMilliseconds относится к клиентскому таймеру и может быть устаревшим; -1 обозначает неограниченный таймер, а не ошибку. Text может содержать символы |, поэтому не предполагается ровно четыре простых слова.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
