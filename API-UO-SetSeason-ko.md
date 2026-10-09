# UO.SetSeason

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

표시된 계절을 로컬에서 변경합니다.

## 정확한 구문

```text
UO.SetSeason(season:Any) -> Unit
```

## 매개변수

- `season` — Integer: 0..4; 0 미만/4 이상의 값은 가장 가까운 경계로 제한됩니다. 번호는 클라이언트의 enum Season에 해당합니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge.SetSeason는 _world.ChangeSeason((Season)clamp(season,0,4), -1)를 호출합니다. 이것은 클라이언트의 세계를 보여주는 것이지, 서버 시즌을 변경하라는 요청이 아닙니다.
- 서버 데이터로 인해 나중에 시즌이 다시 변경될 수 있습니다. 이 명령은 지도, 서버 날씨 또는 달력 날짜를 변경하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

표시된 계절을 로컬에서 변경합니다.

Bridge.SetSeason는 _world.ChangeSeason((Season)clamp(season,0,4), -1)를 호출합니다. 이것은 클라이언트의 세계를 보여주는 것이지, 서버 시즌을 변경하라는 요청이 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. SetSeason

Bridge.SetSeason는 _world.ChangeSeason((Season)clamp(season,0,4), -1)를 호출합니다. 이것은 클라이언트의 세계를 보여주는 것이지, 서버 시즌을 변경하라는 요청이 아닙니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetSeason`.

서버 데이터로 인해 나중에 시즌이 다시 변경될 수 있습니다. 이 명령은 지도, 서버 날씨 또는 달력 날짜를 변경하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 표시된 계절을 로컬에서 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 표시된 계절을 로컬에서 변경합니다.

    # 표시된 계절을 로컬에서 변경합니다.
    UO.SetSeason(0)
End Sub
```

**매개변수 및 실행 설명:**

- 표시된 계절을 로컬에서 변경합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 표시된 계절을 로컬에서 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge.SetSeason는 _world.ChangeSeason((Season)clamp(season,0,4), -1)를 호출합니다. 이것은 디스플레이입니다
    # 클라이언트의 세계이지 서버 시즌 변경 요청이 아닙니다.

    # Bridge.SetSeason는 _world.ChangeSeason((Season)clamp(season,0,4), -1)를 호출합니다. 이것은 클라이언트의 세계를 보여주는 것이지, 서버 시즌을 변경하라는 요청이 아닙니다.
    UO.SetSeason(4)
End Sub
```

**매개변수 및 실행 설명:**

- Bridge.SetSeason는 _world.ChangeSeason((Season)clamp(season,0,4), -1)를 호출합니다. 이것은 클라이언트의 세계를 보여주는 것이지, 서버 시즌을 변경하라는 요청이 아닙니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 표시된 계절을 로컬에서 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 서버 데이터로 인해 나중에 시즌이 다시 변경될 수 있습니다. 이 명령은 지도나 서버 날씨를 변경하지 않습니다.
    # 또는 달력 날짜.

    # 서버 데이터로 인해 나중에 시즌이 다시 변경될 수 있습니다. 이 명령은 지도, 서버 날씨 또는 달력 날짜를 변경하지 않습니다.
    UO.SetSeason(99)
    UO.Print("Season clamped to 4")
End Sub
```

**매개변수 및 실행 설명:**

- 서버 데이터로 인해 나중에 시즌이 다시 변경될 수 있습니다. 이 명령은 지도, 서버 날씨 또는 달력 날짜를 변경하지 않습니다.

---

[ru](API-UO-SetSeason) · [en](API-UO-SetSeason-en) · [uk](API-UO-SetSeason-uk) · [de](API-UO-SetSeason-de) · [fr](API-UO-SetSeason-fr) · [it](API-UO-SetSeason-it) · [es](API-UO-SetSeason-es) · [zh-tw](API-UO-SetSeason-zh-tw) · [ja](API-UO-SetSeason-ja) · [ko](API-UO-SetSeason-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
