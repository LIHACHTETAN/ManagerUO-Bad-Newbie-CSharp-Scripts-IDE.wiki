# UO.ReadStaticsXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

셀에 있는 현재 카드의 플랫 static 레코드를 읽습니다.

## 정확한 구문

```text
UO.ReadStaticsXY(X:Any, Y:Any, WorldNum:Any) -> Any
```

## 매개변수

- `X` — Integer 셀의 세계 좌표입니다.
- `Y` — Integer 셀의 세계 좌표입니다.
- `WorldNum` — Integer 현재 카드 번호입니다. 다른 맵은 로드되지 않고 빈 배열을 제공합니다.

## 반환값

Array Integer, 삼중항 [graphic, Z, hue, graphic, Z, hue, ...]. 카드 없음/불일치 WorldNum는 빈 배열입니다.

## 동작

- Bridge.GetStaticTiles에는 셀의 TNext 체인의 Static, Multi 및 Item가 포함됩니다. Land는 제외됩니다. 이는 Pascal 레코드나 중첩된 3개 요소 레코드의 배열이 아닙니다.
- 레코드 수 = GetArrayLength(result)/3. 다운로드한 데이터만 읽습니다. 서버에 알 수 없는 형상에 대한 요청이 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

셀에 있는 현재 카드의 플랫 static 레코드를 읽습니다.

Bridge.GetStaticTiles에는 셀의 TNext 체인의 Static, Multi 및 Item가 포함됩니다. Land는 제외됩니다. 이는 Pascal 레코드나 중첩된 3개 요소 레코드의 배열이 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Bridge.GetStaticTiles에는 셀의 TNext 체인의 Static, Multi 및 Item가 포함됩니다. Land는 제외됩니다. 이는 Pascal 레코드나 중첩된 3개 요소 레코드의 배열이 아닙니다.

Array Integer, 삼중항 [graphic, Z, hue, graphic, Z, hue, ...]. 카드 없음/불일치 WorldNum는 빈 배열입니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetStaticTiles`.

레코드 수 = GetArrayLength(result)/3. 다운로드한 데이터만 읽습니다. 서버에 알 수 없는 형상에 대한 요청이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 셀에 있는 현재 카드의 플랫 static 레코드를 읽습니다.
#
# Array Integer, 삼중항 [graphic, Z, hue, graphic, Z, hue, ...]. 카드 누락/불일치
# WorldNum는 빈 배열입니다.

Sub Main()
    # 셀에 있는 현재 카드의 플랫 static 레코드를 읽습니다.

    # 셀에 있는 현재 카드의 플랫 static 레코드를 읽습니다.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print(UO.GetArrayLength(records) / 3)
End Sub
```

**매개변수 및 실행 설명:**

- 셀에 있는 현재 카드의 플랫 static 레코드를 읽습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 셀에 있는 현재 카드의 플랫 static 레코드를 읽습니다.
#
# Array Integer, 삼중항 [graphic, Z, hue, graphic, Z, hue, ...]. 카드 누락/불일치
# WorldNum는 빈 배열입니다.

Sub Main()
    # Bridge.GetStaticTiles에는 셀의 TNext 체인의 Static, Multi 및 Item가 포함됩니다. Land는 제외됩니다.
    # 이는 Pascal 레코드나 중첩된 3개 요소 레코드의 배열이 아닙니다.

    # Bridge.GetStaticTiles에는 셀의 TNext 체인의 Static, Multi 및 Item가 포함됩니다. Land는 제외됩니다. 이는 Pascal 레코드나 중첩된 3개 요소 레코드의 배열이 아닙니다.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    If UO.GetArrayLength(records) >= 3 Then
        UO.Print(records[0])
        UO.Print(records[1])
        UO.Print(records[2])
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge.GetStaticTiles에는 셀의 TNext 체인의 Static, Multi 및 Item가 포함됩니다. Land는 제외됩니다. 이는 Pascal 레코드나 중첩된 3개 요소 레코드의 배열이 아닙니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 셀에 있는 현재 카드의 플랫 static 레코드를 읽습니다.
#
# Array Integer, 삼중항 [graphic, Z, hue, graphic, Z, hue, ...]. 카드 누락/불일치
# WorldNum는 빈 배열입니다.

Sub Main()
    # 레코드 수 = GetArrayLength(result)/3. 다운로드한 데이터만 읽습니다. 아니
    # 알 수 없는 기하학을 서버에 요청합니다.

    # 레코드 수 = GetArrayLength(result)/3. 다운로드한 데이터만 읽습니다. 서버에 알 수 없는 형상에 대한 요청이 없습니다.
    Dim map = UO.WorldNum()
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map)
    Dim i = 0
    While i + 2 < UO.GetArrayLength(records)
        UO.Print(STR(records[i]) & " " & STR(records[i + 1]) & " " & STR(records[i + 2]))
        i = i + 3
    Wend
End Sub
```

**매개변수 및 실행 설명:**

- 레코드 수 = GetArrayLength(result)/3. 다운로드한 데이터만 읽습니다. 서버에 알 수 없는 형상에 대한 요청이 없습니다.

---

[ru](API-UO-ReadStaticsXY) · [en](API-UO-ReadStaticsXY-en) · [uk](API-UO-ReadStaticsXY-uk) · [de](API-UO-ReadStaticsXY-de) · [fr](API-UO-ReadStaticsXY-fr) · [it](API-UO-ReadStaticsXY-it) · [es](API-UO-ReadStaticsXY-es) · [zh-tw](API-UO-ReadStaticsXY-zh-tw) · [ja](API-UO-ReadStaticsXY-ja) · [ko](API-UO-ReadStaticsXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
