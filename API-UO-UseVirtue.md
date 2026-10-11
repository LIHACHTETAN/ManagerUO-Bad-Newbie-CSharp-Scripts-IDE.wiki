# UO.UseVirtue

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.UseVirtue(object? arg0);
```

Запрашивает применение добродетели.

## Параметры

- `VirtueName` — Имя honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality без учёта регистра, с удалением крайних пробелов, либо decimal-текст ID 1..8.

## Возвращает

Integer Boolean: 1 — допустимый ID 1..8 отправлен через Send_InvokeVirtueRequest; 0 — неизвестное имя/неверный ID. Это не подтверждение эффекта сервера.

## Поведение

- Имена соответствуют ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing этой функции использует int.TryParse, не 0x-конвертацию.
- Сама команда не ставит последующую цель и не проверяет очки/доступность добродетели; это определяет сервер.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
