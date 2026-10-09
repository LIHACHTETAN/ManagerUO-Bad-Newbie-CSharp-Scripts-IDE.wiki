# UO.SetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

기존 서버 gump의 필드를 변경합니다.

## 정확한 구문

```text
UO.SetGump(gumpId:Any, identifier:Any, key:Any, stateValue:Any) -> Unit
UO.SetGump(identifier:Any, key:Any, stateValue:Any) -> Unit
```

## 매개변수

- `gumpId` — 4개의 인수 형식만 해당: serial/id 또는 0 인덱스 gump. 세 가지 용도로 사용되는 양식 -1 - 선택됨/마지막 gump.
- `identifier` — 문자열 "checkbox", "radio" 또는 "textentry", 대소문자는 중요하지 않습니다. 지원되지 않는 이름은 필드를 변경하지 않습니다.
- `key` — Integer: 첫 번째 LocalSerial/ID 요소, 그 다음 지정된 유형의 요소 중 인덱스가 0입니다. 요소 없음 - 오류 메시지입니다.
- `stateValue` — checkbox/radio의 경우: "checked", "true" 대소문자를 구분하지 않거나 0이 아닌 것으로 인식되는 Integer에는 다음이 포함됩니다. 다른 하나는 꺼집니다. textentry의 경우 - ToString를 통한 모든 텍스트.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- SetGumpValue는 TrySetGumpValue를 호출합니다. 0가 메시지를 표시할 때. 이미 존재하는 gump의 로컬 필드를 변경하고 새 창을 기다리는 hook를 등록하지 않습니다.
- checkbox/textentry를 변경해도 서버 자체에 응답이 전송되지 않습니다. 응답하려면 SendGumpSelect/WaitGump를 통해 버튼을 선택하세요. 라디오 버튼은 별도의 보기에서 처리됩니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. SetGump

기존 서버 gump의 필드를 변경합니다.

SetGumpValue는 TrySetGumpValue를 호출합니다. 0가 메시지를 표시할 때. 이미 존재하는 gump의 로컬 필드를 변경하고 새 창을 기다리는 hook를 등록하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SetGump`.

#### 2. SetGumpValue

SetGumpValue는 TrySetGumpValue를 호출합니다. 0가 메시지를 표시할 때. 이미 존재하는 gump의 로컬 필드를 변경하고 새 창을 기다리는 hook를 등록하지 않습니다.

checkbox/textentry를 변경해도 서버 자체에 응답이 전송되지 않습니다. 응답하려면 SendGumpSelect/WaitGump를 통해 버튼을 선택하세요. 라디오 버튼은 별도의 보기에서 처리됩니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

checkbox/textentry를 변경해도 서버 자체에 응답이 전송되지 않습니다. 응답하려면 SendGumpSelect/WaitGump를 통해 버튼을 선택하세요. 라디오 버튼은 별도의 보기에서 처리됩니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `TrySetGumpValueUnsafe`.

checkbox/textentry를 변경해도 서버 자체에 응답이 전송되지 않습니다. 응답하려면 SendGumpSelect/WaitGump를 통해 버튼을 선택하세요. 라디오 버튼은 별도의 보기에서 처리됩니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 기존 서버 gump의 필드를 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 기존 서버 gump의 필드를 변경합니다.

    # 기존 서버 gump의 필드를 변경합니다.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("checkbox", 0, 1)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 기존 서버 gump의 필드를 변경합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 기존 서버 gump의 필드를 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # SetGumpValue는 TrySetGumpValue를 호출합니다. 0가 메시지를 표시할 때. 이미 로컬 필드를 변경합니다.
    # 기존 gump이며 새 창을 기다리는 hook를 등록하지 않습니다.

    # SetGumpValue는 TrySetGumpValue를 호출합니다. 0가 메시지를 표시할 때. 이미 존재하는 gump의 로컬 필드를 변경하고 새 창을 기다리는 hook를 등록하지 않습니다.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump(0, "textentry", 0, "Example")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- SetGumpValue는 TrySetGumpValue를 호출합니다. 0가 메시지를 표시할 때. 이미 존재하는 gump의 로컬 필드를 변경하고 새 창을 기다리는 hook를 등록하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 기존 서버 gump의 필드를 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # checkbox/textentry를 변경해도 서버 자체에 응답이 전송되지 않습니다. 답변하려면 다음을 선택하세요.
    # SendGumpSelect/WaitGump를 통한 버튼; 라디오 버튼은 별도의 보기에서 처리됩니다.

    # checkbox/textentry를 변경해도 서버 자체에 응답이 전송되지 않습니다. 응답하려면 SendGumpSelect/WaitGump를 통해 버튼을 선택하세요. 라디오 버튼은 별도의 보기에서 처리됩니다.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("radio", 0, "true")
        UO.SetGump("checkbox", 0, 0)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- checkbox/textentry를 변경해도 서버 자체에 응답이 전송되지 않습니다. 응답하려면 SendGumpSelect/WaitGump를 통해 버튼을 선택하세요. 라디오 버튼은 별도의 보기에서 처리됩니다.

---

[ru](API-UO-SetGump) · [en](API-UO-SetGump-en) · [uk](API-UO-SetGump-uk) · [de](API-UO-SetGump-de) · [fr](API-UO-SetGump-fr) · [it](API-UO-SetGump-it) · [es](API-UO-SetGump-es) · [zh-tw](API-UO-SetGump-zh-tw) · [ja](API-UO-SetGump-ja) · [ko](API-UO-SetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
