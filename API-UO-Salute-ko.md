# UO.Salute

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

인사말 애니메이션을 요청합니다.

## 정확한 구문

```text
UO.Salute() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Salute는 Invoke를 통해 GameActions.EmoteAction("salute")를 호출합니다. 이것은 UO.Say의 텍스트가 아닌 캐릭터의 행동입니다.
- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

인사말 애니메이션을 요청합니다.

Salute는 Invoke를 통해 GameActions.EmoteAction("salute")를 호출합니다. 이것은 UO.Say의 텍스트가 아닌 캐릭터의 행동입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. Salute

Salute는 Invoke를 통해 GameActions.EmoteAction("salute")를 호출합니다. 이것은 UO.Say의 텍스트가 아닌 캐릭터의 행동입니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Salute`.

예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 인사말 애니메이션을 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 인사말 애니메이션을 요청합니다.

    # 인사말 애니메이션을 요청합니다.
    UO.Salute()
End Sub
```

**매개변수 및 실행 설명:**

- 인사말 애니메이션을 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 인사말 애니메이션을 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Salute는 Invoke를 통해 GameActions.EmoteAction("salute")를 호출합니다. 이건 캐릭터 액션이 아니라
    # 문자 UO.Say.

    # Salute는 Invoke를 통해 GameActions.EmoteAction("salute")를 호출합니다. 이것은 UO.Say의 텍스트가 아닌 캐릭터의 행동입니다.
    If UO.IsOnline() Then
        UO.Salute()
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Salute는 Invoke를 통해 GameActions.EmoteAction("salute")를 호출합니다. 이것은 UO.Say의 텍스트가 아닌 캐릭터의 행동입니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 인사말 애니메이션을 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 요청이 완료되었음을 증명하는 것은 아닙니다.
    # 서버.

    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
    UO.Salute()
    UO.Wait(1000)
    UO.Print("Salute requested")
End Sub
```

**매개변수 및 실행 설명:**

- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

---

[ru](API-UO-Salute) · [en](API-UO-Salute-en) · [uk](API-UO-Salute-uk) · [de](API-UO-Salute-de) · [fr](API-UO-Salute-fr) · [it](API-UO-Salute-it) · [es](API-UO-Salute-es) · [zh-tw](API-UO-Salute-zh-tw) · [ja](API-UO-Salute-ja) · [ko](API-UO-Salute-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
