# UO.GumpAutoTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

처음 일치하는 서버 검프의 컨트롤에 값을 한 번 설정합니다. 컨트롤이 없으면 대기 작업을 저장합니다.

## 정확한 구문

```text
UO.GumpAutoTextEntry(TextEntryID:Any, Value:Any) -> Unit
```

## 매개변수

- `TextEntryID` — Integer — 해당 종류 컨트롤의 정확한 ID입니다. 인덱스, GumpID, 창의 serial이 아닙니다. 0은 일반 ID이며 첫 컨트롤을 대신 선택하지 않습니다.
- `Value` — String — 입력란 텍스트입니다. 빈 문자열은 내용을 지웁니다. 입력란 자체의 길이 및 문자 제한은 유지됩니다.

## 반환값

Unit — 반환값이 없습니다. 성공 여부, 새 값, 서버 확인 중 어느 것도 반환하지 않습니다.

## 동작

- 현재 UI 순서로 열린 창을 확인한 다음 수신되거나 다시 구성된 서버 레이아웃을 확인합니다. 종류와 ID가 처음 일치하면 한 번 소모됩니다. 특정 창에는 인덱스를 지정하는 NumGump*를 사용하세요.
- 대기 중인 입력은 자동 버튼 응답보다 먼저 적용됩니다. 같은 스크립트에서 같은 종류와 ID를 다시 지정하면 미실행 값을 교체합니다. 클라이언트의 대기 입력은 최대 1024개이며 초과하면 스크립트 오류입니다.
- 프로시저가 정상 종료되어도 대기 작업은 남습니다. 소유자 취소 또는 이름을 지정한 Terminate는 해당 작업을 지웁니다. TerminateAll은 종료된 프로시저가 남긴 작업도 모두 지웁니다. 월드 변경 시에도 큐를 비웁니다. 프로필에는 저장하지 않습니다.
- 입력란 제한으로 텍스트가 잘리거나 거부되어도 컨트롤을 찾으면 작업은 소모됩니다. 이 명령은 버튼 응답을 보내거나 서버를 기다리지 않습니다. GetGumpInfo/NumGumpTextEntry로 텍스트를 확인하세요.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

첫 번째 적합한 서버 검프에서 요소의 값을 한 번 설정합니다. 요소가 아직 존재하지 않으면 대기 시간을 저장합니다.

등록된 양식:
```text
UO.GumpAutoTextEntry(TextEntryID:Any, Value:Any) -> Unit
```

먼저 현재 인터페이스 순서로 기존 창을 확인한 다음 새롭거나 업데이트된 서버 레이아웃을 확인합니다. 유형과 ID의 첫 번째 일치에서 한 번 실행됩니다. 특정 창의 경우 색인과 함께 NumGump*를 사용하세요.

테스트된 조각 C#:
```csharp
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. QueueGumpControl

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

보류 중인 모든 필드는 자동 버튼 응답 전에 적용됩니다. 하나의 스크립트에서 동일한 유형과 ID의 반복은 아직 실행되지 않은 값을 대체합니다. 제한 - 1024 보류 클라이언트 필드; 초과하면 스크립트 오류가 발생합니다.

테스트된 조각 C#:
```csharp
private void QueueGumpControl(string kind, int id, string value)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpControl(kind, id, value);
            else bridge.SetGumpValue(-1, kind, id, value);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `QueueGumpControl`.

#### 3. SetGumpValue

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

절차가 정상적으로 완료되면 대기 시간이 절약됩니다. 그의 이름으로 소유자 또는 Terminate를 취소하면 그의 기대가 사라집니다. TerminateAll는 절차 완료 후 남은 것을 포함하여 모든 것을 삭제합니다. 세상을 바꾸면 대기열이 지워집니다. 기대치는 프로필에 저장되지 않습니다.

테스트된 조각 C#:
```csharp
public void SetGumpValue(int gumpId, string identifier, int key, string state)
        {
            if (TrySetGumpValue(gumpId, identifier, key, state) == 0)
                Error($"UO.SetGump: no matching {identifier} control in gump {gumpId}");
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetGumpValue`.

Unit - 아무것도 반환하지 않습니다. 성공, 새 값, 서버 확인도 반환되지 않습니다.


## 예제

### 열린 컨트롤 채우기

```vb
# 열린 컨트롤 채우기
#
# 처음 일치하는 서버 검프의 컨트롤에 값을 한 번 설정합니다. 컨트롤이 없으면 대기 작업을 저장합니다.
#
# Unit — 반환값이 없습니다. 성공 여부, 새 값, 서버 확인 중 어느 것도 반환하지 않습니다.

SUB Main()
    # 33은 예시 컨트롤 ID입니다. InfoGump에서 확인한 실제 ID로 바꾸세요. 두 번째 인수는 설정값입니다. 컨트롤이 없으면 작업이 대기합니다.

    UO.GumpAutoTextEntry(33, '500')
END SUB
```

**매개변수 및 실행 설명:**

- 33은 예시 컨트롤 ID입니다. InfoGump에서 확인한 실제 ID로 바꾸세요. 두 번째 인수는 설정값입니다. 컨트롤이 없으면 작업이 대기합니다.

### 열기 전에 입력 준비

```vb
# 열기 전에 입력 준비
#
# 처음 일치하는 서버 검프의 컨트롤에 값을 한 번 설정합니다. 컨트롤이 없으면 대기 작업을 저장합니다.
#
# Unit — 반환값이 없습니다. 성공 여부, 새 값, 서버 확인 중 어느 것도 반환하지 않습니다.

SUB Main()
    # 33은 컨트롤 ID, 100은 예시 확인 ButtonID, 0x40001234는 양식을 여는 오브젝트의 serial입니다. 모두 실제 값으로 바꾸세요. 창이 나중에
    # 도착해도 응답 전에 입력합니다.

    UO.GumpAutoTextEntry(33, '500')
    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**매개변수 및 실행 설명:**

- 33은 컨트롤 ID, 100은 예시 확인 ButtonID, 0x40001234는 양식을 여는 오브젝트의 serial입니다. 모두 실제 값으로 바꾸세요. 창이 나중에 도착해도 응답 전에 입력합니다.

### 대기 값 교체

```vb
# 대기 값 교체
#
# 처음 일치하는 서버 검프의 컨트롤에 값을 한 번 설정합니다. 컨트롤이 없으면 대기 작업을 저장합니다.
#
# Unit — 반환값이 없습니다. 성공 여부, 새 값, 서버 확인 중 어느 것도 반환하지 않습니다.

SUB Main()
    # 두 호출 모두 ID 33을 사용합니다. 컨트롤이 아직 없으면 마지막 값이 남습니다. 이미 열려 있으면 호출 순서대로 두 변경을 즉시 적용합니다.

    UO.GumpAutoTextEntry(33, '500')
    UO.GumpAutoTextEntry(33, '')
END SUB
```

**매개변수 및 실행 설명:**

- 두 호출 모두 ID 33을 사용합니다. 컨트롤이 아직 없으면 마지막 값이 남습니다. 이미 열려 있으면 호출 순서대로 두 변경을 즉시 적용합니다.

---

[ru](API-UO-GumpAutoTextEntry) · [en](API-UO-GumpAutoTextEntry-en) · [uk](API-UO-GumpAutoTextEntry-uk) · [de](API-UO-GumpAutoTextEntry-de) · [fr](API-UO-GumpAutoTextEntry-fr) · [it](API-UO-GumpAutoTextEntry-it) · [es](API-UO-GumpAutoTextEntry-es) · [zh-tw](API-UO-GumpAutoTextEntry-zh-tw) · [ja](API-UO-GumpAutoTextEntry-ja) · [ko](API-UO-GumpAutoTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
