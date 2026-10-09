# UO.PartySay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

전체 그룹에 메시지를 보냅니다.

## 정확한 구문

```text
UO.PartySay(Msg:Any) -> Unit
```

## 매개변수

- `Msg` — ToString를 통한 문자 메시지; 전송된 상태로 저장됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- GameActions.SayParty(text, 0)를 호출합니다. Zero serial는 그룹 메시지를 의미합니다. 그룹 구성 및 전달은 서버에 의해 결정됩니다.
- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

전체 그룹에 메시지를 보냅니다.

GameActions.SayParty(text, 0)를 호출합니다. Zero serial는 그룹 메시지를 의미합니다. 그룹 구성 및 전달은 서버에 의해 결정됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. PartySay

GameActions.SayParty(text, 0)를 호출합니다. Zero serial는 그룹 메시지를 의미합니다. 그룹 구성 및 전달은 서버에 의해 결정됩니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `PartySay`.

Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 전체 그룹에 메시지를 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 전체 그룹에 메시지를 보냅니다.

    # 전체 그룹에 메시지를 보냅니다.
    UO.PartySay("Ready")
End Sub
```

**매개변수 및 실행 설명:**

- 전체 그룹에 메시지를 보냅니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 전체 그룹에 메시지를 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # GameActions.SayParty(text, 0)를 호출합니다. Zero serial는 그룹 메시지를 의미합니다. 구성
    # 그룹 및 배달은 서버에 의해 결정됩니다.

    # GameActions.SayParty(text, 0)를 호출합니다. Zero serial는 그룹 메시지를 의미합니다. 그룹 구성 및 전달은 서버에 의해 결정됩니다.
    Dim message = "Ready"
    If UO.IsOnline() Then
        UO.PartySay(message)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- GameActions.SayParty(text, 0)를 호출합니다. Zero serial는 그룹 메시지를 의미합니다. 그룹 구성 및 전달은 서버에 의해 결정됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 전체 그룹에 메시지를 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 내장 대기
    # 확인이 없습니다.

    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.
    SendText("Ready")
End Sub

Sub SendText(message)
    # 예제에서는 여기서 API가 아닌 빈 줄을 건너뜁니다.
    If Len(message) > 0 Then
        UO.PartySay(message)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

---

[ru](API-UO-PartySay) · [en](API-UO-PartySay-en) · [uk](API-UO-PartySay-uk) · [de](API-UO-PartySay-de) · [fr](API-UO-PartySay-fr) · [it](API-UO-PartySay-it) · [es](API-UO-PartySay-es) · [zh-tw](API-UO-PartySay-zh-tw) · [ja](API-UO-PartySay-ja) · [ko](API-UO-PartySay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
