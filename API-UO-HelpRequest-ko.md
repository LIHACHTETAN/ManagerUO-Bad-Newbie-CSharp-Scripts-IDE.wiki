# UO.HelpRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

서버 도움말 메뉴를 요청합니다.

## 정확한 구문

```text
UO.HelpRequest() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteClientApiCompatibility는 HelpRequest를 호출하고 Invoke를 통해 GameActions.RequestHelp를 전송합니다. 메뉴의 내용은 서버에 의해 결정됩니다.
- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

서버 도움말 메뉴를 요청합니다.

ExecuteClientApiCompatibility는 HelpRequest를 호출하고 Invoke를 통해 GameActions.RequestHelp를 전송합니다. 메뉴의 내용은 서버에 의해 결정됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. HelpRequest

ExecuteClientApiCompatibility는 HelpRequest를 호출하고 Invoke를 통해 GameActions.RequestHelp를 전송합니다. 메뉴의 내용은 서버에 의해 결정됩니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `HelpRequest`.

예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 서버 도움말 메뉴를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 서버 도움말 메뉴를 요청합니다.

    # 서버 도움말 메뉴를 요청합니다.
    UO.HelpRequest()
End Sub
```

**매개변수 및 실행 설명:**

- 서버 도움말 메뉴를 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 서버 도움말 메뉴를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteClientApiCompatibility는 Invoke를 통해 전송되는 HelpRequest를 호출합니다.
    # GameActions.RequestHelp. 메뉴의 내용은 서버에 의해 결정됩니다.

    # ExecuteClientApiCompatibility는 HelpRequest를 호출하고 Invoke를 통해 GameActions.RequestHelp를 전송합니다. 메뉴의 내용은 서버에 의해 결정됩니다.
    If UO.IsOnline() Then
        UO.HelpRequest()
    End If
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteClientApiCompatibility는 HelpRequest를 호출하고 Invoke를 통해 GameActions.RequestHelp를 전송합니다. 메뉴의 내용은 서버에 의해 결정됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 서버 도움말 메뉴를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 요청이 완료되었음을 증명하는 것은 아닙니다.
    # 서버.

    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
    If UO.IsOnline() Then
        UO.HelpRequest()
        UO.Print("Help requested")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

---

[ru](API-UO-HelpRequest) · [en](API-UO-HelpRequest-en) · [uk](API-UO-HelpRequest-uk) · [de](API-UO-HelpRequest-de) · [fr](API-UO-HelpRequest-fr) · [it](API-UO-HelpRequest-it) · [es](API-UO-HelpRequest-es) · [zh-tw](API-UO-HelpRequest-zh-tw) · [ja](API-UO-HelpRequest-ja) · [ko](API-UO-HelpRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
