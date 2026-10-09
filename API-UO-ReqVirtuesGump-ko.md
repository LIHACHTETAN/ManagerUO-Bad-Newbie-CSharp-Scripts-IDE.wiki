# UO.ReqVirtuesGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

캐릭터의 미덕 창을 요청합니다.

## 정확한 구문

```text
UO.ReqVirtuesGump() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Player가 있는 RequestVirtuesGump는 gumpID=0x1CD, button=1 및 serial 캐릭터로 ReplyGump를 소환합니다. Player가 없으면 요청이 없습니다.
- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

캐릭터의 미덕 창을 요청합니다.

Player가 있는 RequestVirtuesGump는 gumpID=0x1CD, button=1 및 serial 캐릭터로 ReplyGump를 소환합니다. Player가 없으면 요청이 없습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. RequestVirtuesGump

Player가 있는 RequestVirtuesGump는 gumpID=0x1CD, button=1 및 serial 캐릭터로 ReplyGump를 소환합니다. Player가 없으면 요청이 없습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RequestVirtuesGump`.

예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 캐릭터의 미덕 창을 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 캐릭터의 미덕 창을 요청합니다.

    # 캐릭터의 미덕 창을 요청합니다.
    UO.ReqVirtuesGump()
End Sub
```

**매개변수 및 실행 설명:**

- 캐릭터의 미덕 창을 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 캐릭터의 미덕 창을 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Player가 있는 RequestVirtuesGump는 gumpID=0x1CD, button=1 및 serial를 사용하여 ReplyGump를 호출합니다.
    # 성격. Player가 없으면 요청이 없습니다.

    # Player가 있는 RequestVirtuesGump는 gumpID=0x1CD, button=1 및 serial 캐릭터로 ReplyGump를 소환합니다. Player가 없으면 요청이 없습니다.
    If UO.Self() <> 0 Then
        UO.ReqVirtuesGump()
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Player가 있는 RequestVirtuesGump는 gumpID=0x1CD, button=1 및 serial 캐릭터로 ReplyGump를 소환합니다. Player가 없으면 요청이 없습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 캐릭터의 미덕 창을 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 요청이 완료되었음을 증명하는 것은 아닙니다.
    # 서버.

    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
    UO.ReqVirtuesGump()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**매개변수 및 실행 설명:**

- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

---

[ru](API-UO-ReqVirtuesGump) · [en](API-UO-ReqVirtuesGump-en) · [uk](API-UO-ReqVirtuesGump-uk) · [de](API-UO-ReqVirtuesGump-de) · [fr](API-UO-ReqVirtuesGump-fr) · [it](API-UO-ReqVirtuesGump-it) · [es](API-UO-ReqVirtuesGump-es) · [zh-tw](API-UO-ReqVirtuesGump-zh-tw) · [ja](API-UO-ReqVirtuesGump-ja) · [ko](API-UO-ReqVirtuesGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
