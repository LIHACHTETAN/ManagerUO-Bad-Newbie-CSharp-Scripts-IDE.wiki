# UO.GameServerIPString

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.GameServerIPString();
```

Читает настроенный адрес сервера из глобальных настроек клиента.

## Параметры

Параметров нет.

## Возвращает

String — Settings.GlobalSettings.IP либо пустая строка, если значение отсутствует.

## Поведение

- GameServerAddress в текущем bridge читает глобальную настройку IP. Это не DNS/сетевой запрос и не проверка адреса фактического peer; менеджерская сессия может иметь собственные параметры соединения.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
