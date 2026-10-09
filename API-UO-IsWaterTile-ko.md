# UO.IsWaterTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

## 정확한 구문

```text
UO.IsWaterTile(x:Any, y:Any) -> Integer
```

## 매개변수

- `x` — 현재 카드의 Integer X 셀; 화면 픽셀이 아닌 세계 좌표.
- `y` — 현재 카드의 Integer Y 셀; 화면 픽셀이 아닌 세계 좌표.

## 반환값

Integer Boolean: 1 — 조건과 일치하는 객체가 발견되었습니다. 0 - 해당 개체가 없거나 셀/카드에 액세스할 수 없습니다.

## 동작

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsWaterTile: TileData.IsWet가 있는 Land 또는 유효한 static graphic 및 IsWet 플래그가 있는 객체.
- 검사에서는 로컬 tiledata/필터에 대해 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. IsWaterTile

로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsWaterTile: TileData.IsWet가 있는 Land 또는 유효한 static graphic 및 IsWet 플래그가 있는 객체.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `IsWaterTile`.

#### 2. IsWaterTile

AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsWaterTile: TileData.IsWet가 있는 Land 또는 유효한 static graphic 및 IsWet 플래그가 있는 객체.

검사에서는 로컬 tiledata/필터에 대해 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsWaterTile`.

#### 3. AnyTileAt

검사에서는 로컬 tiledata/필터에 대해 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

Integer Boolean: 1 — 조건과 일치하는 객체가 발견되었습니다. 0 - 해당 개체가 없거나 셀/카드에 액세스할 수 없습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `AnyTileAt`.

검사에서는 로컬 tiledata/필터에 대해 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.
#
# Integer Boolean: 1 — 조건과 일치하는 객체가 발견되었습니다. 0 - 그러한 객체가 없거나
# 휴대폰/카드를 사용할 수 없습니다.

Sub Main()
    # 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

    # 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.
    UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()))
End Sub
```

**매개변수 및 실행 설명:**

- 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.
#
# Integer Boolean: 1 — 조건과 일치하는 객체가 발견되었습니다. 0 - 그러한 객체가 없거나
# 휴대폰/카드를 사용할 수 없습니다.

Sub Main()
    # AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsWaterTile: Land 및 TileData.IsWet
    # 또는 유효한 static graphic 및 플래그 IsWet가 있는 객체입니다.

    # AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsWaterTile: TileData.IsWet가 있는 Land 또는 유효한 static graphic 및 IsWet 플래그가 있는 객체.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsWaterTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsWaterTile: TileData.IsWet가 있는 Land 또는 유효한 static graphic 및 IsWet 플래그가 있는 객체.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.
#
# Integer Boolean: 1 — 조건과 일치하는 객체가 발견되었습니다. 0 - 그러한 객체가 없거나
# 휴대폰/카드를 사용할 수 없습니다.

Sub Main()
    # 검사에서는 로컬 tiledata/필터에 대해 설명합니다. 채굴된 자원의 가용성을 약속하지 않습니다.
    # 채굴을 위한 통과 가능성, 범위 또는 서버 권한.

    # 검사에서는 로컬 tiledata/필터에 대해 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.
    Dim x = UO.GetX()
    Dim y = UO.GetY()
    Dim before = UO.IsWaterTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsWaterTile(x, y))
End Sub
```

**매개변수 및 실행 설명:**

- 검사에서는 로컬 tiledata/필터에 대해 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

---

[ru](API-UO-IsWaterTile) · [en](API-UO-IsWaterTile-en) · [uk](API-UO-IsWaterTile-uk) · [de](API-UO-IsWaterTile-de) · [fr](API-UO-IsWaterTile-fr) · [it](API-UO-IsWaterTile-it) · [es](API-UO-IsWaterTile-es) · [zh-tw](API-UO-IsWaterTile-zh-tw) · [ja](API-UO-IsWaterTile-ja) · [ko](API-UO-IsWaterTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
