# UO.GetARStatus

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.GetARStatus();
```

Читает флаг автоматического переподключения текущей менеджерской сессии или глобального клиента.

## Параметры

Параметров нет.

## Возвращает

Integer 1 — автоматический reconnect включён; 0 — выключен.

## Поведение

- SessionControl.AutoReconnect имеет приоритет. При отсутствии SessionControl используется Settings.GlobalSettings.Reconnect. Это настройка, а не состояние текущего соединения или число попыток.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
