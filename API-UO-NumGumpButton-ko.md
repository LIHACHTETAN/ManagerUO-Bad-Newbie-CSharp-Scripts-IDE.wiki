# UO.NumGumpButton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

엄격한 창 인덱스와 정확한 ButtonID로 기존 서버 검프 버튼을 활성화합니다.

## 정확한 구문

```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

## 매개변수

- `GumpIndex` — 필수 Integer는 0에서 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. 이것은 GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 진행하기 전에 GetGumpID/GetGumpSerial를 확인하세요.
- `Value` — 일반 버튼 설명에서 Integer - ButtonID. 줄 번호도 아니고 graphic 버튼도 아니고 GumpID도 아닙니다.

## 반환값

Integer (Boolean) - 1, 창과 버튼이 발견되고 로컬 작업이 수행되는 경우; 창/버튼이 없는 경우 0. 페이지를 변경하면 1도 반환됩니다. 이는 서버 처리에 대한 확인이 아닙니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 버튼 SwitchPage는 페이지를 로컬로 전환합니다. Activate 버튼은 검프 반응을 일으킵니다. 창문은 보통 닫힙니다. SendGumpSelect와 달리 이 명령에는 제어 트리에 기존 ButtonID가 필요합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

엄격한 창 인덱스와 정확한 ButtonID를 통해 기존 서버 검프 버튼을 활성화합니다.

등록된 양식:
```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

테스트된 조각 C#:
```csharp
case "numgumpbutton": return (bridge is IApiGumpAccess buttons
                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ActivateGumpButton

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

버튼 SwitchPage는 페이지를 로컬로 전환합니다. Activate 버튼은 검프 반응을 일으킵니다. 창문은 보통 닫힙니다. SendGumpSelect와 달리 이 명령에는 제어 트리에 기존 ButtonID가 필요합니다.

테스트된 조각 C#:
```csharp
public int ActivateGumpButton(int gumpId, int buttonId)
            => Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ActivateGumpButton`.

Integer (Boolean) - 1, 창과 버튼이 발견되고 로컬 작업이 수행되는 경우; 창/버튼이 없는 경우 0. 페이지를 변경하면 1도 반환됩니다. 이는 서버 처리에 대한 확인이 아닙니다.


## 예제

### 잘 알려진 버튼을 누르세요

```vb
# 잘 알려진 버튼을 누르세요
#
# 엄격한 창 인덱스와 정확한 ButtonID로 기존 서버 검프 버튼을 활성화합니다.
#
# Integer (Boolean) - 1, 창과 버튼이 발견되고 로컬 작업이 수행되는 경우; 그렇지 않은 경우 0
# 창/버튼. 페이지를 변경하면 1도 반환됩니다. 이는 서버 처리에 대한 확인이 아닙니다.

SUB Main()
    # 0는 윈도우 인덱스이고, 77는 인스펙터에서 나온 ButtonID의 예입니다. 양식에는 실제 ID가 필요합니다.

    VAR ok = UO.NumGumpButton(0, 77)
    IF ok = 0 THEN
        UO.Print('Button not found')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0는 윈도우 인덱스이고, 77는 인스펙터에서 나온 ButtonID의 예입니다. 양식에는 실제 ID가 필요합니다.

### 창 유형을 먼저 확인하세요.

```vb
# 창 유형을 먼저 확인하세요.
#
# 엄격한 창 인덱스와 정확한 ButtonID로 기존 서버 검프 버튼을 활성화합니다.
#
# Integer (Boolean) - 1, 창과 버튼이 발견되고 로컬 작업이 수행되는 경우; 그렇지 않은 경우 0
# 창/버튼. 페이지를 변경하면 1도 반환됩니다. 이는 서버 처리에 대한 확인이 아닙니다.

SUB Main()
    # 0x12345678 - GumpID, 100 - ButtonID로 예상됩니다. 이 두 숫자는 서로 다른 공간에 속합니다.
    # ID.

    IF UO.GetGumpID(0) = 0x12345678 THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0x12345678 - GumpID, 100 - ButtonID로 예상됩니다. 이 두 숫자는 서로 다른 공간 ID에 속합니다.

### 버튼 앞의 체크박스 변경

```vb
# 버튼 앞의 체크박스 변경
#
# 엄격한 창 인덱스와 정확한 ButtonID로 기존 서버 검프 버튼을 활성화합니다.
#
# Integer (Boolean) - 1, 창과 버튼이 발견되고 로컬 작업이 수행되는 경우; 그렇지 않은 경우 0
# 창/버튼. 페이지를 변경하면 1도 반환됩니다. 이는 서버 처리에 대한 확인이 아닙니다.

SUB Main()
    # 33 - ID 확인란, 1 - 활성화, 100 - ID 버튼. 플래그 상태는 다음 경우에만 응답에 포함됩니다.
    # 버튼 Activate.

    IF UO.NumGumpCheckBox(0, 33, 1) THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 33 - ID 확인란, 1 - 활성화, 100 - ID 버튼. 체크박스 상태는 Activate 버튼에 대한 응답에만 포함됩니다.

---

[ru](API-UO-NumGumpButton) · [en](API-UO-NumGumpButton-en) · [uk](API-UO-NumGumpButton-uk) · [de](API-UO-NumGumpButton-de) · [fr](API-UO-NumGumpButton-fr) · [it](API-UO-NumGumpButton-it) · [es](API-UO-NumGumpButton-es) · [zh-tw](API-UO-NumGumpButton-zh-tw) · [ja](API-UO-NumGumpButton-ja) · [ko](API-UO-NumGumpButton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
