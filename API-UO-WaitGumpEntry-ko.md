# UO.WaitGumpEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 gump의 textentry 필드를 최대 3개까지 변경합니다.

## 정확한 구문

```text
UO.WaitGumpEntry(index:Any, text:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any, index3:Any, text3:Any) -> Unit
```

## 매개변수

- `index` — Integer ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 selector, value 쌍으로 제공됩니다.
- `index2` — Integer ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 selector, value 쌍으로 제공됩니다.
- `index3` — Integer ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 selector, value 쌍으로 제공됩니다.
- `state` — ToString를 통한 필드 값. Checkbox에는 "checked"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 수락합니다.
- `text` — ToString를 통한 필드 값. Checkbox에는 "checked"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 수락합니다.
- `state2` — ToString를 통한 필드 값. Checkbox에는 "checked"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 수락합니다.
- `text2` — ToString를 통한 필드 값. Checkbox에는 "checked"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 수락합니다.
- `state3` — ToString를 통한 필드 값. Checkbox에는 "checked"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 수락합니다.
- `text3` — ToString를 통한 필드 값. Checkbox에는 "checked"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 수락합니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각각에 대해 SetGumpValue(-1, "textentry", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.
- Wait라는 이름은 대기를 의미하지 않습니다. 향후 gump에 대한 차단 및 대기열이 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

현재 gump의 textentry 필드를 최대 3개까지 변경합니다.

ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각각에 대해 SetGumpValue(-1, "textentry", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. SetGumpValue

ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각각에 대해 SetGumpValue(-1, "textentry", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.

Wait라는 이름은 대기를 의미하지 않습니다. 향후 gump에 대한 차단 및 대기열이 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Wait라는 이름은 대기를 의미하지 않습니다. 향후 gump에 대한 차단 및 대기열이 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `TrySetGumpValueUnsafe`.

Wait라는 이름은 대기를 의미하지 않습니다. 향후 gump에 대한 차단 및 대기열이 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 현재 gump의 textentry 필드를 최대 3개까지 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 현재 gump의 textentry 필드를 최대 3개까지 변경합니다.

    # 현재 gump의 textentry 필드를 최대 3개까지 변경합니다.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "Example")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 현재 gump의 textentry 필드를 최대 3개까지 변경합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 현재 gump의 textentry 필드를 최대 3개까지 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 SetGumpValue(-1,
    # "textentry", selector, value). 등록된 모든 양식은 2, 4 또는 6 인수입니다.

    # ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각각에 대해 SetGumpValue(-1, "textentry", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각각에 대해 SetGumpValue(-1, "textentry", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 현재 gump의 textentry 필드를 최대 3개까지 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Wait라는 이름은 대기를 의미하지 않습니다. 향후 gump에 대한 차단 및 대기열이 없습니다. 언제
    # 필드가 없으면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

    # Wait라는 이름은 대기를 의미하지 않습니다. 향후 gump에 대한 차단 및 대기열이 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Wait라는 이름은 대기를 의미하지 않습니다. 향후 gump에 대한 차단 및 대기열이 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

---

[ru](API-UO-WaitGumpEntry) · [en](API-UO-WaitGumpEntry-en) · [uk](API-UO-WaitGumpEntry-uk) · [de](API-UO-WaitGumpEntry-de) · [fr](API-UO-WaitGumpEntry-fr) · [it](API-UO-WaitGumpEntry-it) · [es](API-UO-WaitGumpEntry-es) · [zh-tw](API-UO-WaitGumpEntry-zh-tw) · [ja](API-UO-WaitGumpEntry-ja) · [ko](API-UO-WaitGumpEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
