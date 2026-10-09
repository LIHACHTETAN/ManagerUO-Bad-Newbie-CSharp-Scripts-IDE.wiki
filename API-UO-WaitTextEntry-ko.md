# UO.WaitTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 gump의 textentry에 텍스트를 쓰려고 합니다.

## 정확한 구문

```text
UO.WaitTextEntry(Value:Any) -> Unit
```

## 매개변수

- `Value` — ToString를 통한 문자 메시지; 전송된 상태로 저장됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteClientApiCompatibility는 SetGumpValue(-1, "textentry", -1, Text(0))를 호출합니다. key=-1는 일반적인 null 인덱스가 아닙니다. 쓰기는 기존 필드가 gump 구현에서 이러한 ID에 매핑되는 경우에만 가능합니다.
- 미래의 gump는 기다리지 않고 prompt를 열지 않으며 hook를 등록하지 않습니다. 일치하는 필드가 없으면 SetGumpValue는 메시지를 표시합니다. 알려진 필드의 경우 명시적인 ID/index와 함께 SetGump를 사용하세요.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

현재 gump의 textentry에 텍스트를 쓰려고 합니다.

ExecuteClientApiCompatibility는 SetGumpValue(-1, "textentry", -1, Text(0))를 호출합니다. key=-1는 일반적인 null 인덱스가 아닙니다. 쓰기는 기존 필드가 gump 구현에서 이러한 ID에 매핑되는 경우에만 가능합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. SetGumpValue

ExecuteClientApiCompatibility는 SetGumpValue(-1, "textentry", -1, Text(0))를 호출합니다. key=-1는 일반적인 null 인덱스가 아닙니다. 쓰기는 기존 필드가 gump 구현에서 이러한 ID에 매핑되는 경우에만 가능합니다.

미래의 gump는 기다리지 않고 prompt를 열지 않으며 hook를 등록하지 않습니다. 일치하는 필드가 없으면 SetGumpValue는 메시지를 표시합니다. 알려진 필드의 경우 명시적인 ID/index와 함께 SetGump를 사용하세요.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

미래의 gump는 기다리지 않고 prompt를 열지 않으며 hook를 등록하지 않습니다. 일치하는 필드가 없으면 SetGumpValue는 메시지를 표시합니다. 알려진 필드의 경우 명시적인 ID/index와 함께 SetGump를 사용하세요.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `TrySetGumpValueUnsafe`.

미래의 gump는 기다리지 않고 prompt를 열지 않으며 hook를 등록하지 않습니다. 일치하는 필드가 없으면 SetGumpValue는 메시지를 표시합니다. 알려진 필드의 경우 명시적인 ID/index와 함께 SetGump를 사용하세요.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 현재 gump의 textentry에 텍스트를 쓰려고 합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 현재 gump의 textentry에 텍스트를 쓰려고 합니다.

    # 현재 gump의 textentry에 텍스트를 쓰려고 합니다.
    UO.WaitTextEntry("Example")
End Sub
```

**매개변수 및 실행 설명:**

- 현재 gump의 textentry에 텍스트를 쓰려고 합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 현재 gump의 textentry에 텍스트를 쓰려고 합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteClientApiCompatibility는 SetGumpValue(-1, "textentry", -1, Text(0))를 호출합니다. key=-1 아님
    # 일반적인 0 인덱스입니다. 기존 필드가 있는 경우에만 쓰기가 가능합니다.
    # gump 구현에서 이러한 ID에 매핑됩니다.

    # ExecuteClientApiCompatibility는 SetGumpValue(-1, "textentry", -1, Text(0))를 호출합니다. key=-1는 일반적인 null 인덱스가 아닙니다. 쓰기는 기존 필드가 gump 구현에서 이러한 ID에 매핑되는 경우에만 가능합니다.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitTextEntry("Example")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteClientApiCompatibility는 SetGumpValue(-1, "textentry", -1, Text(0))를 호출합니다. key=-1는 일반적인 null 인덱스가 아닙니다. 쓰기는 기존 필드가 gump 구현에서 이러한 ID에 매핑되는 경우에만 가능합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 현재 gump의 textentry에 텍스트를 쓰려고 합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 미래의 gump는 기다리지 않고 prompt를 열지 않으며 hook를 등록하지 않습니다. 적합한 분야가 없을 경우,
    # SetGumpValue에 메시지가 표시됩니다. 알려진 필드의 경우 명시적인 ID/index와 함께 SetGump를 사용하세요.

    # 미래의 gump는 기다리지 않고 prompt를 열지 않으며 hook를 등록하지 않습니다. 일치하는 필드가 없으면 SetGumpValue는 메시지를 표시합니다. 알려진 필드의 경우 명시적인 ID/index와 함께 SetGump를 사용하세요.
    UO.WaitTextEntry("Example")
    UO.Print("Check the target field in the current gump")
End Sub
```

**매개변수 및 실행 설명:**

- 미래의 gump는 기다리지 않고 prompt를 열지 않으며 hook를 등록하지 않습니다. 일치하는 필드가 없으면 SetGumpValue는 메시지를 표시합니다. 알려진 필드의 경우 명시적인 ID/index와 함께 SetGump를 사용하세요.

---

[ru](API-UO-WaitTextEntry) · [en](API-UO-WaitTextEntry-en) · [uk](API-UO-WaitTextEntry-uk) · [de](API-UO-WaitTextEntry-de) · [fr](API-UO-WaitTextEntry-fr) · [it](API-UO-WaitTextEntry-it) · [es](API-UO-WaitTextEntry-es) · [zh-tw](API-UO-WaitTextEntry-zh-tw) · [ja](API-UO-WaitTextEntry-ja) · [ko](API-UO-WaitTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
