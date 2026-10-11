[Українська](UO-Topic-record-playback) · [Русский](RU-UO-Topic-record-playback) · [English](EN-UO-Topic-record-playback) · [Deutsch](DE-UO-Topic-record-playback) · [Français](FR-UO-Topic-record-playback) · [Italiano](IT-UO-Topic-record-playback) · [Español](ES-UO-Topic-record-playback) · [繁體中文](ZH-TW-UO-Topic-record-playback) · [日本語](JA-UO-Topic-record-playback) · [한국어](KO-UO-Topic-record-playback)

# 錄音/回放

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

記錄並重複支援的操作。錄製和播放限制的構成是由命令的執行決定的。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| SetRec | [UO.SetRec](ZH-TW-API-UO-SetRec) |
| UseRec | [UO.UseRec](ZH-TW-API-UO-UseRec) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 記錄

[UO.SetRec](ZH-TW-API-UO-SetRec) · [UO.UseRec](ZH-TW-API-UO-UseRec)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.SetRec

[參數、結果及所有場景](ZH-TW-API-UO-SetRec)

```csharp
UO.SetRec();
UO.Light(15);
```

### UO.UseRec

[參數、結果及所有場景](ZH-TW-API-UO-UseRec)

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```
