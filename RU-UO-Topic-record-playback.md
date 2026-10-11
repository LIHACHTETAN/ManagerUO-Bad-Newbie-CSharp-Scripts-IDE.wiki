[Українська](UO-Topic-record-playback) · [Русский](RU-UO-Topic-record-playback) · [English](EN-UO-Topic-record-playback) · [Deutsch](DE-UO-Topic-record-playback) · [Français](FR-UO-Topic-record-playback) · [Italiano](IT-UO-Topic-record-playback) · [Español](ES-UO-Topic-record-playback) · [繁體中文](ZH-TW-UO-Topic-record-playback) · [日本語](JA-UO-Topic-record-playback) · [한국어](KO-UO-Topic-record-playback)

# Запись/воспроизведение

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Запись и повтор поддерживаемых действий. Состав записи и ограничения воспроизведения определяются реализацией команд.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| SetRec | [UO.SetRec](RU-API-UO-SetRec) |
| UseRec | [UO.UseRec](RU-API-UO-UseRec) |

<a id="все-команды-темы"></a>
## Все команды темы

### Запись

[UO.SetRec](RU-API-UO-SetRec) · [UO.UseRec](RU-API-UO-UseRec)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.SetRec

[Параметры, результат и все сценарии](RU-API-UO-SetRec)

```csharp
UO.SetRec();
UO.Light(15);
```

### UO.UseRec

[Параметры, результат и все сценарии](RU-API-UO-UseRec)

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```
