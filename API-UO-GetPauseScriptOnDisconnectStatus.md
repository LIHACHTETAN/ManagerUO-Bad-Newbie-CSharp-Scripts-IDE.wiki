# UO.GetPauseScriptOnDisconnectStatus

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.GetPauseScriptOnDisconnectStatus();
```

Читает настройку паузы скриптов при отключении менеджера.

## Параметры

Параметров нет.

## Возвращает

Integer 1 — PauseScriptsOnDisconnect включён; 0 — выключен.

## Поведение

- Читает флаг менеджера, не текущую паузу отдельного скрипта. Сам вызов не ставит и не снимает паузу.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
