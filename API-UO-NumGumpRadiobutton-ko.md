# UO.NumGumpRadiobutton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

인덱스별로 서버 검프의 라디오 버튼 상태를 설정합니다.

## 정확한 구문

```text
UO.NumGumpRadiobutton(GumpIndex:Any, RadiobuttonID:Any, Value:Any) -> Integer
```

## 매개변수

- `GumpIndex` — 필수 Integer는 0에서 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. 이것은 GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 진행하기 전에 GetGumpID/GetGumpSerial를 확인하세요.
- `RadiobuttonID` — Integer는 검프 설명에 있는 요소의 정확한 ID입니다. 이는 요소의 일련번호가 아닙니다. 누락된 ID는 인덱스로 대체되지 않습니다.
- `Value` — Integer - 1 활성화/선택, 0 비활성화. 0이 아닌 숫자 값인 true 및 checked도 인식됩니다. 0 및 1를 권장합니다.

## 반환값

Integer (Boolean) — 1, 필요한 요소가 발견되고 최종 값이 지정된 요소와 일치하는 경우; 0 인덱스가 유효하지 않은 경우, ID/요소 유형이 없거나 필드가 정확한 값을 허용하지 않은 경우입니다. 이미 설정된 값을 재설정해도 성공합니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 로컬 상태를 변경합니다. 필드와 선택된 라디오 버튼이 전송되고 버튼 응답이 이어집니다.
- 라디오 버튼을 선택하면 동일한 그룹의 인접한 라디오 버튼이 선택 취소됩니다. 일반 확인란은 독립적입니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

인덱스별로 서버 검프의 라디오 버튼 상태를 설정합니다.

등록된 양식:
```text
UO.NumGumpRadiobutton(GumpIndex:Any, RadiobuttonID:Any, Value:Any) -> Integer
```

활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

테스트된 조각 C#:
```csharp
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. SetIndexedGumpValue

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

로컬 상태를 변경합니다. 필드와 선택된 라디오 버튼이 전송되고 버튼 응답이 이어집니다.

테스트된 조각 C#:
```csharp
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)
            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)
                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SetIndexedGumpValue`.

#### 3. TrySetGumpValue

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

라디오 버튼을 선택하면 동일한 그룹의 인접한 라디오 버튼이 선택 취소됩니다. 일반 확인란은 독립적입니다.

테스트된 조각 C#:
```csharp
public int TrySetGumpValue(int gumpId, string identifier, int key, string state)
            => Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `TrySetGumpValue`.

Integer (Boolean) — 1, 필요한 요소가 발견되고 최종 값이 지정된 요소와 일치하는 경우; 0 인덱스가 유효하지 않은 경우, ID/요소 유형이 없거나 필드가 정확한 값을 허용하지 않은 경우입니다. 이미 설정된 값을 재설정해도 성공합니다.


## 예제

### 값을 설정하고 결과를 확인하세요.

```vb
# 값을 설정하고 결과를 확인하세요.
#
# 인덱스별로 서버 검프의 라디오 버튼 상태를 설정합니다.
#
# Integer (Boolean) — 1, 필수 요소가 발견되고 최종 값이 일치하는 경우
# 주어진; 0 인덱스가 유효하지 않은 경우, ID/요소 유형이 없거나 필드가 그렇지 않은 경우
# 정확한 값을 취했습니다. 이미 설정된 값을 재설정해도 성공합니다.

SUB Main()
    # 0 — 창 인덱스; 33 - 정확한 RadiobuttonID; 1 - 새로운 가치. 33 ID를 교체하세요.
    # 감파.

    VAR ok = UO.NumGumpRadiobutton(0, 33, 1)
    IF ok = 0 THEN
        UO.Print('Control missing or value rejected')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0 — 창 인덱스; 33 - 정확한 RadiobuttonID; 1 - 새로운 가치. 검프에서 33를 ID로 교체하세요.

### 명확한 가치

```vb
# 명확한 가치
#
# 인덱스별로 서버 검프의 라디오 버튼 상태를 설정합니다.
#
# Integer (Boolean) — 1, 필수 요소가 발견되고 최종 값이 일치하는 경우
# 주어진; 0 인덱스가 유효하지 않은 경우, ID/요소 유형이 없거나 필드가 그렇지 않은 경우
# 정확한 값을 취했습니다. 이미 설정된 값을 재설정해도 성공합니다.

SUB Main()
    # 0는 필드를 지우거나 선택을 취소합니다. 필드의 새 값이 아닌 변경 성공이 반환됩니다.

    VAR ok = UO.NumGumpRadiobutton(0, 33, 0)
    UO.Print(STR(ok))
END SUB
```

**매개변수 및 실행 설명:**

- 0는 필드를 지우거나 선택을 취소합니다. 필드의 새 값이 아닌 변경 성공이 반환됩니다.

### 답변하기 전에 작성하세요

```vb
# 답변하기 전에 작성하세요
#
# 인덱스별로 서버 검프의 라디오 버튼 상태를 설정합니다.
#
# Integer (Boolean) — 1, 필수 요소가 발견되고 최종 값이 일치하는 경우
# 주어진; 0 인덱스가 유효하지 않은 경우, ID/요소 유형이 없거나 필드가 그렇지 않은 경우
# 정확한 값을 취했습니다. 이미 설정된 값을 재설정해도 성공합니다.

SUB Main()
    # 100 - 서버 확인 ButtonID의 예; 창문의 ID를 교체해야 합니다. 0 인
    # SendGumpSelect(0,100) — 창 인덱스.
    # 대답은 검프를 닫고 인덱스를 변경할 수 있습니다. sent는 로컬 전송을 의미합니다.
    # 서버에서 확인한 작업 결과입니다.

    IF UO.NumGumpRadiobutton(0, 33, 1) THEN
        VAR sent = UO.SendGumpSelect(0, 100)
        UO.Print(STR(sent))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 100 - 서버 확인 ButtonID의 예; 창문의 ID를 교체해야 합니다. 0 ~ SendGumpSelect(0,100) - 창 인덱스.
- 대답은 검프를 닫고 인덱스를 변경할 수 있습니다. sent는 로컬 전송을 의미하며, 작업 결과는 서버에서 확인되지 않습니다.

---

[ru](API-UO-NumGumpRadiobutton) · [en](API-UO-NumGumpRadiobutton-en) · [uk](API-UO-NumGumpRadiobutton-uk) · [de](API-UO-NumGumpRadiobutton-de) · [fr](API-UO-NumGumpRadiobutton-fr) · [it](API-UO-NumGumpRadiobutton-it) · [es](API-UO-NumGumpRadiobutton-es) · [zh-tw](API-UO-NumGumpRadiobutton-zh-tw) · [ja](API-UO-NumGumpRadiobutton-ja) · [ko](API-UO-NumGumpRadiobutton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
