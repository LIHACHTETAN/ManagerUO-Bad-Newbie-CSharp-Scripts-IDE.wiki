[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# キャラクターと生物

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

クライアントがすでに知っているキャラクター、NPC、モンスター、ペット。シリアルは特定のクリーチャー、body/type そのグラフィックを定義します。これらは異なる意味です。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Players | [UO.GetMobiles](JA-API-UO-GetMobiles) · [UO.FindMobile](JA-API-UO-FindMobile) |
| NPC | [UO.IsNpc](JA-API-UO-IsNpc) · [UO.FindMobile](JA-API-UO-FindMobile) |
| Monsters | [UO.FindType](JA-API-UO-FindType) · [UO.FindMobile](JA-API-UO-FindMobile) |
| Pets | [UO.GetPetsCurrent](JA-API-UO-GetPetsCurrent) · [UO.GetPetsMax](JA-API-UO-GetPetsMax) |
| Followers | [UO.GetFollowers](JA-API-UO-GetFollowers) · [UO.GetFollowersMax](JA-API-UO-GetFollowersMax) |
| Name / Serial / Body | [UO.GetName](JA-API-UO-GetName) · [UO.GetSerial](JA-API-UO-GetSerial) · [UO.GetType](JA-API-UO-GetType) |
|座標 | [UO.GetX](JA-API-UO-GetX) · [UO.GetY](JA-API-UO-GetY) ​​· [UO.GetZ](JA-API-UO-GetZ) |
| Distance | [UO.GetDistance](JA-API-UO-GetDistance) |
| Notoriety | [UO.Notoriety](JA-API-UO-Notoriety) |
| Status | [UO.GetStatus](JA-API-UO-GetStatus) · [UO.Alive](JA-API-UO-Alive) · [UO.Dead](JA-API-UO-Dead) · [UO.Hidden](JA-API-UO-Hidden) · [UO.Poisoned](JA-API-UO-Poisoned) · [UO.Paralyzed](JA-API-UO-Paralyzed) |
| Rename | [UO.Rename](JA-API-UO-Rename) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### プレイヤー / NPC / モンスター

[UO.GetMobile](JA-API-UO-GetMobile) · [UO.GetMobiles](JA-API-UO-GetMobiles) · [UO.IsNpc](JA-API-UO-IsNpc)

### ペット / Followers

[UO.Followers](JA-API-UO-Followers) · [UO.GetFollowers](JA-API-UO-GetFollowers) · [UO.FollowersMax](JA-API-UO-FollowersMax) · [UO.GetFollowersMax](JA-API-UO-GetFollowersMax) · [UO.PetsCurrent](JA-API-UO-PetsCurrent) · [UO.GetPetsCurrent](JA-API-UO-GetPetsCurrent) · [UO.PetsMax](JA-API-UO-PetsMax) · [UO.GetPetsMax](JA-API-UO-GetPetsMax)

### Notoriety

[UO.Notoriety](JA-API-UO-Notoriety) · [UO.GetNotoriety](JA-API-UO-GetNotoriety)

### Rename

[UO.CanChangeName](JA-API-UO-CanChangeName) · [UO.MobileCanBeRenamed](JA-API-UO-MobileCanBeRenamed) · [UO.Rename](JA-API-UO-Rename) · [UO.RenameMobile](JA-API-UO-RenameMobile)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.GetMobiles

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetMobiles)

```csharp
var radius = 12;
var allyStatus = 2;
var anyBody = -1;
var maxHeight = 8;
dynamic nearestFirst = true;
dynamic includeMe = false;
dynamic livingOnly = true;
dynamic visibleOnly = true;
var allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly);
if (Truth(ArrayLength(allies) == 0))
{
    return null;
}
UO.AddObject("leader", allies[0]);
UO.Follow(allies[0], 2, false);

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetNotoriety

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetNotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```
