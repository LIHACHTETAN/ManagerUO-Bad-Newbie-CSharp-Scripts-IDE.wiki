# UO.SaveConfig

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.SaveConfig();
```

Сохраняет текущий профиль ClassicUO.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- SaveConfig вызывает ProfileManager.SaveCurrentProfile через Invoke. Команда записывает настройки локального профиля; путь берётся у ProfileManager.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
