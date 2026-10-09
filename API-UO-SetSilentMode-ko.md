# UO.SetSilentMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 플래그 SilentMode runtime를 변경합니다.

## 정확한 구문

```text
UO.SetSilentMode(Value:Any) -> Unit
```

## 매개변수

- `Value` — 0가 꺼집니다. 0이 아닌 모든 정수가 포함됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- SilentMode를 0/1로 저장합니다. GumpLinesResult가 플래그를 읽어 0이면 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription의 비어 있지 않은 결과를 텍스트 창에도 표시하고 창을 엽니다. 1이면 이 추가 표시를 억제합니다. 반환 배열은 바뀌지 않으며 다른 Print, 소리, 서버 메시지는 영향을 받지 않습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

로컬 플래그 SilentMode runtime를 변경합니다.

SilentMode를 0/1로 저장합니다. GumpLinesResult가 플래그를 읽어 0이면 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription의 비어 있지 않은 결과를 텍스트 창에도 표시하고 창을 엽니다. 1이면 이 추가 표시를 억제합니다. 반환 배열은 바뀌지 않으며 다른 Print, 소리, 서버 메시지는 영향을 받지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

SilentMode를 0/1로 저장합니다. GumpLinesResult가 플래그를 읽어 0이면 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription의 비어 있지 않은 결과를 텍스트 창에도 표시하고 창을 엽니다. 1이면 이 추가 표시를 억제합니다. 반환 배열은 바뀌지 않으며 다른 Print, 소리, 서버 메시지는 영향을 받지 않습니다.

SilentMode를 0/1로 저장합니다. GumpLinesResult가 플래그를 읽어 0이면 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription의 비어 있지 않은 결과를 텍스트 창에도 표시하고 창을 엽니다. 1이면 이 추가 표시를 억제합니다. 반환 배열은 바뀌지 않으며 다른 Print, 소리, 서버 메시지는 영향을 받지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GumpLinesResult`.

SilentMode를 0/1로 저장합니다. GumpLinesResult가 플래그를 읽어 0이면 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription의 비어 있지 않은 결과를 텍스트 창에도 표시하고 창을 엽니다. 1이면 이 추가 표시를 억제합니다. 반환 배열은 바뀌지 않으며 다른 Print, 소리, 서버 메시지는 영향을 받지 않습니다.


## 예제

### 직접 통화

```vb

Sub Main()
    # SilentMode를 0/1로 저장합니다. GumpLinesResult가 플래그를 읽어 0이면
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription의 비어 있지 않은 결과를 텍스트 창에도 표시하고 창을
    # 엽니다. 1이면 이 추가 표시를 억제합니다. 반환 배열은 바뀌지 않으며 다른 Print, 소리, 서버 메시지는 영향을 받지 않습니다.

    UO.SetSilentMode(1)
End Sub
```

**매개변수 및 실행 설명:**

- SilentMode를 0/1로 저장합니다. GumpLinesResult가 플래그를 읽어 0이면 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription의 비어 있지 않은 결과를 텍스트 창에도 표시하고 창을 엽니다. 1이면 이 추가 표시를 억제합니다. 반환 배열은 바뀌지 않으며 다른 Print, 소리, 서버 메시지는 영향을 받지 않습니다.

### 명시적 옵션

```vb

Sub Main()
    # SilentMode를 0/1로 저장합니다. GumpLinesResult가 플래그를 읽어 0이면
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription의 비어 있지 않은 결과를 텍스트 창에도 표시하고 창을
    # 엽니다. 1이면 이 추가 표시를 억제합니다. 반환 배열은 바뀌지 않으며 다른 Print, 소리, 서버 메시지는 영향을 받지 않습니다.

    UO.SetSilentMode(0)
End Sub
```

**매개변수 및 실행 설명:**

- SilentMode를 0/1로 저장합니다. GumpLinesResult가 플래그를 읽어 0이면 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription의 비어 있지 않은 결과를 텍스트 창에도 표시하고 창을 엽니다. 1이면 이 추가 표시를 억제합니다. 반환 배열은 바뀌지 않으며 다른 Print, 소리, 서버 메시지는 영향을 받지 않습니다.

### 완전한 도우미 기능

```vb

Sub Main()
    # SilentMode를 0/1로 저장합니다. GumpLinesResult가 플래그를 읽어 0이면
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription의 비어 있지 않은 결과를 텍스트 창에도 표시하고 창을
    # 엽니다. 1이면 이 추가 표시를 억제합니다. 반환 배열은 바뀌지 않으며 다른 Print, 소리, 서버 메시지는 영향을 받지 않습니다.

    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    UO.SetSilentMode(value)
End Sub
```

**매개변수 및 실행 설명:**

- SilentMode를 0/1로 저장합니다. GumpLinesResult가 플래그를 읽어 0이면 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription의 비어 있지 않은 결과를 텍스트 창에도 표시하고 창을 엽니다. 1이면 이 추가 표시를 억제합니다. 반환 배열은 바뀌지 않으며 다른 Print, 소리, 서버 메시지는 영향을 받지 않습니다.

---

[ru](API-UO-SetSilentMode) · [en](API-UO-SetSilentMode-en) · [uk](API-UO-SetSilentMode-uk) · [de](API-UO-SetSilentMode-de) · [fr](API-UO-SetSilentMode-fr) · [it](API-UO-SetSilentMode-it) · [es](API-UO-SetSilentMode-es) · [zh-tw](API-UO-SetSilentMode-zh-tw) · [ja](API-UO-SetSilentMode-ja) · [ko](API-UO-SetSilentMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
