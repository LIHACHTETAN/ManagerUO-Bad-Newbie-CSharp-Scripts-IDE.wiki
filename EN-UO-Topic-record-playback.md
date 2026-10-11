[Українська](UO-Topic-record-playback) · [Русский](RU-UO-Topic-record-playback) · [English](EN-UO-Topic-record-playback) · [Deutsch](DE-UO-Topic-record-playback) · [Français](FR-UO-Topic-record-playback) · [Italiano](IT-UO-Topic-record-playback) · [Español](ES-UO-Topic-record-playback) · [繁體中文](ZH-TW-UO-Topic-record-playback) · [日本語](JA-UO-Topic-record-playback) · [한국어](KO-UO-Topic-record-playback)

# Record / Playback

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Record and repeat supported actions. The composition of the recording and playback restrictions are determined by the implementation of the commands.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| SetRec | [UO.SetRec](EN-API-UO-SetRec) |
| UseRec | [UO.UseRec](EN-API-UO-UseRec) |

<a id="все-команды-темы"></a>
## All theme commands

### Recording

[UO.SetRec](EN-API-UO-SetRec) · [UO.UseRec](EN-API-UO-UseRec)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.SetRec

[Parameters, result and all scenarios](EN-API-UO-SetRec)

```csharp
UO.SetRec();
UO.Light(15);
```

### UO.UseRec

[Parameters, result and all scenarios](EN-API-UO-UseRec)

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```
