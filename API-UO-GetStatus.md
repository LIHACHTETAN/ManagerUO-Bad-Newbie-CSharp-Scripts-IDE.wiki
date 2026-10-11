# UO.GetStatus

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.GetStatus(object? arg0);
```

Отправляет серверный запрос статуса указанного mobile.

## Параметры

- `id` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

## Возвращает

void — возвращаемого значения нет.

## Поведение

- String-форма разрешает имя через GetObject; Integer-форма передаёт serial прямо. Bridge вызывает GameActions.RequestMobileStatus(world,serial,true). Команда не возвращает данные и не ждёт ответа. Читайте GetHP/GetMaxHP и другие getters отдельно после обновления мира.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
