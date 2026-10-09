# UO.IsGumpCanBeClosed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

서버 검프의 로컬 마우스 오른쪽 버튼 클릭 닫기가 허용되는지 확인합니다.

## 정확한 구문

```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

## 매개변수

- `GumpIndex` — 필수 Integer는 0에서 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. 이것은 GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 진행하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

## 반환값

Integer — 1, 창이 존재하고 CanCloseWithRightClick가 활성화된 경우; 그렇지 않으면 0. 이는 Cancel 버튼이 닫히거나 존재하기 때문이 아닙니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- NoClose는 CloseSimpleGump를 금지합니다. ButtonID를 서버로 보내는 기능은 별도의 작업입니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

서버 검프의 로컬 마우스 오른쪽 버튼 클릭 닫기가 허용되는지 확인합니다.

등록된 양식:
```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

테스트된 조각 C#:
```csharp
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. IsGumpCanBeClosed

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

NoClose는 CloseSimpleGump를 금지합니다. ButtonID를 서버로 보내는 기능은 별도의 작업입니다.

테스트된 조각 C#:
```csharp
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsGumpCanBeClosed`.

Integer — 1, 창이 존재하고 CanCloseWithRightClick가 활성화된 경우; 그렇지 않으면 0. 이는 Cancel 버튼이 닫히거나 존재하기 때문이 아닙니다.


## 예제

### 조건부 마감

```vb
# 조건부 마감
#
# 서버 검프의 로컬 마우스 오른쪽 버튼 클릭 닫기가 허용되는지 확인합니다.
#
# Integer — 1, 창이 존재하고 CanCloseWithRightClick가 활성화된 경우; 그렇지 않으면 0. 이건 결과가 아니야
# Cancel 버튼이 닫히고 존재하지 않습니다.

SUB Main()
    # 0 — 창 인덱스. 검증과 종결은 서로 다른 과제입니다. 인덱스는 그들 사이에서 변경될 수 있습니다.

    IF UO.IsGumpCanBeClosed(0) THEN
        UO.CloseSimpleGump(0)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0 — 창 인덱스. 검증과 종결은 서로 다른 과제입니다. 인덱스는 그들 사이에서 변경될 수 있습니다.

### 폐쇄 금지 표시

```vb
# 폐쇄 금지 표시
#
# 서버 검프의 로컬 마우스 오른쪽 버튼 클릭 닫기가 허용되는지 확인합니다.
#
# Integer — 1, 창이 존재하고 CanCloseWithRightClick가 활성화된 경우; 그렇지 않으면 0. 이건 결과가 아니야
# Cancel 버튼이 닫히고 존재하지 않습니다.

SUB Main()
    # 기존 창의 경우 closable=0는 창이 없는 것이 아니라 닫는 것이 금지됨을 의미합니다.

    IF UO.GetGumpsCount() > 0 THEN
        VAR closable = UO.IsGumpCanBeClosed(0)
        UO.Print(STR(closable))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 기존 창의 경우 closable=0는 창이 없는 것이 아니라 닫는 것이 금지됨을 의미합니다.

### 잘못된 색인

```vb
# 잘못된 색인
#
# 서버 검프의 로컬 마우스 오른쪽 버튼 클릭 닫기가 허용되는지 확인합니다.
#
# Integer — 1, 창이 존재하고 CanCloseWithRightClick가 활성화된 경우; 그렇지 않으면 0. 이건 결과가 아니야
# Cancel 버튼이 닫히고 존재하지 않습니다.

SUB Main()
    # -1는 이 인덱스 명령에 유효하지 않으며 0를 생성합니다. 이것은 마지막 창 선택이 아닙니다.

    VAR result = UO.IsGumpCanBeClosed(-1)
    UO.Print(STR(result))
END SUB
```

**매개변수 및 실행 설명:**

- -1는 이 인덱스 명령에 유효하지 않으며 0를 생성합니다. 이것은 마지막 창 선택이 아닙니다.

---

[ru](API-UO-IsGumpCanBeClosed) · [en](API-UO-IsGumpCanBeClosed-en) · [uk](API-UO-IsGumpCanBeClosed-uk) · [de](API-UO-IsGumpCanBeClosed-de) · [fr](API-UO-IsGumpCanBeClosed-fr) · [it](API-UO-IsGumpCanBeClosed-it) · [es](API-UO-IsGumpCanBeClosed-es) · [zh-tw](API-UO-IsGumpCanBeClosed-zh-tw) · [ja](API-UO-IsGumpCanBeClosed-ja) · [ko](API-UO-IsGumpCanBeClosed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
