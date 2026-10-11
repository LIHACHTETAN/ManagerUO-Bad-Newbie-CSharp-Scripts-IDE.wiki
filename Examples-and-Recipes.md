# Примеры C#-скриптов

Все примеры сохраняются как `.csx`. Они используют игровые данные текущей сессии.

## Локальное сообщение

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
```

## Несколько проверок координат

```csharp
for (int i = 0; i < 3; i++)
{
    UO.Print($"Position: {UO.GetX()}, {UO.GetY()}, {UO.GetZ()}");
    await WaitAsync(500);
}
```

## Коллекции и расчёты

```csharp
var values = new List<int> { 2, 3, 4 };
int total = values.Sum();
UO.Print($"Total = {total}");
```

## Аргументы запуска

```csharp
string message = Args.Length > 0 ? Args[0] : "No arguments";
UO.Print(message);
```

Синтаксис, async, вызовы UO и разделение аргументов проверяются автоматическим C#-probe. Проверка реального ответа сервера проводится отдельно.
