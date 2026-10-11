[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# 캐릭터와 생물

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

클라이언트가 이미 알고 있는 캐릭터, NPC, 몬스터 및 애완동물입니다. Serial은 특정 생물체, body/type 그래픽을 정의합니다. 이것은 다른 의미입니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Players | [UO.GetMobiles](KO-API-UO-GetMobiles) · [UO.FindMobile](KO-API-UO-FindMobile) |
| NPC | [UO.IsNpc](KO-API-UO-IsNpc) · [UO.FindMobile](KO-API-UO-FindMobile) |
| Monsters | [UO.FindType](KO-API-UO-FindType) · [UO.FindMobile](KO-API-UO-FindMobile) |
| Pets | [UO.GetPetsCurrent](KO-API-UO-GetPetsCurrent) · [UO.GetPetsMax](KO-API-UO-GetPetsMax) |
| Followers | [UO.GetFollowers](KO-API-UO-GetFollowers) · [UO.GetFollowersMax](KO-API-UO-GetFollowersMax) |
| Name / Serial / Body | [UO.GetName](KO-API-UO-GetName) · [UO.GetSerial](KO-API-UO-GetSerial) · [UO.GetType](KO-API-UO-GetType) |
| 좌표 | [UO.GetX](KO-API-UO-GetX) · [UO.GetY](KO-API-UO-GetY) · [UO.GetZ](KO-API-UO-GetZ) |
| Distance | [UO.GetDistance](KO-API-UO-GetDistance) |
| Notoriety | [UO.Notoriety](KO-API-UO-Notoriety) |
| Status | [UO.GetStatus](KO-API-UO-GetStatus) · [UO.Alive](KO-API-UO-Alive) · [UO.Dead](KO-API-UO-Dead) · [UO.Hidden](KO-API-UO-Hidden) · [UO.Poisoned](KO-API-UO-Poisoned) · [UO.Paralyzed](KO-API-UO-Paralyzed) |
| Rename | [UO.Rename](KO-API-UO-Rename) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 플레이어 / NPC / 몬스터

[UO.GetMobile](KO-API-UO-GetMobile) · [UO.GetMobiles](KO-API-UO-GetMobiles) · [UO.IsNpc](KO-API-UO-IsNpc)

### 애완동물 / Followers

[UO.Followers](KO-API-UO-Followers) · [UO.GetFollowers](KO-API-UO-GetFollowers) · [UO.FollowersMax](KO-API-UO-FollowersMax) · [UO.GetFollowersMax](KO-API-UO-GetFollowersMax) · [UO.PetsCurrent](KO-API-UO-PetsCurrent) · [UO.GetPetsCurrent](KO-API-UO-GetPetsCurrent) · [UO.PetsMax](KO-API-UO-PetsMax) · [UO.GetPetsMax](KO-API-UO-GetPetsMax)

### Notoriety

[UO.Notoriety](KO-API-UO-Notoriety) · [UO.GetNotoriety](KO-API-UO-GetNotoriety)

### Rename

[UO.CanChangeName](KO-API-UO-CanChangeName) · [UO.MobileCanBeRenamed](KO-API-UO-MobileCanBeRenamed) · [UO.Rename](KO-API-UO-Rename) · [UO.RenameMobile](KO-API-UO-RenameMobile)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetMobiles

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetMobiles)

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

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetNotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```
