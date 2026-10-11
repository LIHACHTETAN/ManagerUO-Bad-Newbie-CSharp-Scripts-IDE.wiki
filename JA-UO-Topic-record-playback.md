[Українська](UO-Topic-record-playback) · [Русский](RU-UO-Topic-record-playback) · [English](EN-UO-Topic-record-playback) · [Deutsch](DE-UO-Topic-record-playback) · [Français](FR-UO-Topic-record-playback) · [Italiano](IT-UO-Topic-record-playback) · [Español](ES-UO-Topic-record-playback) · [繁體中文](ZH-TW-UO-Topic-record-playback) · [日本語](JA-UO-Topic-record-playback) · [한국어](KO-UO-Topic-record-playback)

# 録音・再生

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

サポートされているアクションを記録して繰り返します。記録および再生制限の構成は、コマンドの実装によって決まります。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| SetRec | [UO.SetRec](JA-API-UO-SetRec) |
| UseRec | [UO.UseRec](JA-API-UO-UseRec) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 録音

[UO.SetRec](JA-API-UO-SetRec) · [UO.UseRec](JA-API-UO-UseRec)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.SetRec

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-SetRec)

```csharp
UO.SetRec();
UO.Light(15);
```

### UO.UseRec

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-UseRec)

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```
