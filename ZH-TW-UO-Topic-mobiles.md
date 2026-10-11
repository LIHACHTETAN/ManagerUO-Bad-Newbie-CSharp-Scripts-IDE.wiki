[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# 角色與生物

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

客戶已知的角色、NPC、怪物和寵物。 Serial定義了一個特定的生物，body/type其圖形；這些是不同的意義。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Players | [UO.GetMobiles](ZH-TW-API-UO-GetMobiles) · [UO.FindMobile](ZH-TW-API-UO-FindMobile) |
| NPC | [UO.IsNpc](ZH-TW-API-UO-IsNpc) · [UO.FindMobile](ZH-TW-API-UO-FindMobile) |
| Monsters | [UO.FindType](ZH-TW-API-UO-FindType) · [UO.FindMobile](ZH-TW-API-UO-FindMobile) |
| Pets | [UO.GetPetsCurrent](ZH-TW-API-UO-GetPetsCurrent) · [UO.GetPetsMax](ZH-TW-API-UO-GetPetsMax) |
| Followers | [UO.GetFollowers](ZH-TW-API-UO-GetFollowers) · [UO.GetFollowersMax](ZH-TW-API-UO-GetFollowersMax) |
| Name / Serial / Body | [UO.GetName](ZH-TW-API-UO-GetName) · [UO.GetSerial](ZH-TW-API-UO-GetSerial) · [UO.GetType](ZH-TW-API-UO-GetType) |
|座標| [UO.GetX](ZH-TW-API-UO-GetX) · [UO.GetY](ZH-TW-API-UO-GetY) ​​· [UO.GetZ](ZH-TW-API-UO-GetZ) |
| Distance | [UO.GetDistance](ZH-TW-API-UO-GetDistance) |
| Notoriety | [UO.Notoriety](ZH-TW-API-UO-Notoriety) |
| Status | [UO.GetStatus](ZH-TW-API-UO-GetStatus) · [UO.Alive](ZH-TW-API-UO-Alive) · [UO.Dead](ZH-TW-API-UO-Dead) · [UO.Hidden](ZH-TW-API-UO-Hidden) · [UO.Poisoned](ZH-TW-API-UO-Poisoned) · [UO.Paralyzed](ZH-TW-API-UO-Paralyzed) |
| Rename | [UO.Rename](ZH-TW-API-UO-Rename) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 玩家 / NPC / 怪物

[UO.GetMobile](ZH-TW-API-UO-GetMobile) · [UO.GetMobiles](ZH-TW-API-UO-GetMobiles) · [UO.IsNpc](ZH-TW-API-UO-IsNpc)

### 寵物 / Followers

[UO.Followers](ZH-TW-API-UO-Followers) · [UO.GetFollowers](ZH-TW-API-UO-GetFollowers) · [UO.FollowersMax](ZH-TW-API-UO-FollowersMax) · [UO.GetFollowersMax](ZH-TW-API-UO-GetFollowersMax) · [UO.PetsCurrent](ZH-TW-API-UO-PetsCurrent) · [UO.GetPetsCurrent](ZH-TW-API-UO-GetPetsCurrent) · [UO.PetsMax](ZH-TW-API-UO-PetsMax) · [UO.GetPetsMax](ZH-TW-API-UO-GetPetsMax)

### Notoriety

[UO.Notoriety](ZH-TW-API-UO-Notoriety) · [UO.GetNotoriety](ZH-TW-API-UO-GetNotoriety)

### Rename

[UO.CanChangeName](ZH-TW-API-UO-CanChangeName) · [UO.MobileCanBeRenamed](ZH-TW-API-UO-MobileCanBeRenamed) · [UO.Rename](ZH-TW-API-UO-Rename) · [UO.RenameMobile](ZH-TW-API-UO-RenameMobile)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.GetMobiles

[參數、結果及所有場景](ZH-TW-API-UO-GetMobiles)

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

[參數、結果及所有場景](ZH-TW-API-UO-GetNotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```
