# UO.QuestRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

서버작업 메뉴를 요청합니다.

## 정확한 구문

```text
UO.QuestRequest() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- QuestRequest는 GameActions.RequestQuestMenu(_world)를 게임 스트림으로 전송합니다. 팀은 작업을 읽거나 생성하지 않습니다.
- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

서버작업 메뉴를 요청합니다.

QuestRequest는 GameActions.RequestQuestMenu(_world)를 게임 스트림으로 전송합니다. 팀은 작업을 읽거나 생성하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. QuestRequest

QuestRequest는 GameActions.RequestQuestMenu(_world)를 게임 스트림으로 전송합니다. 팀은 작업을 읽거나 생성하지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `QuestRequest`.

예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 서버작업 메뉴를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 서버작업 메뉴를 요청합니다.

    # 서버작업 메뉴를 요청합니다.
    UO.QuestRequest()
End Sub
```

**매개변수 및 실행 설명:**

- 서버작업 메뉴를 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 서버작업 메뉴를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # QuestRequest는 GameActions.RequestQuestMenu(_world)를 게임 스트림으로 전송합니다. 팀은 읽지 않습니다
    # 작업을 생성하지 않습니다.

    # QuestRequest는 GameActions.RequestQuestMenu(_world)를 게임 스트림으로 전송합니다. 팀은 작업을 읽거나 생성하지 않습니다.
    If UO.IsOnline() Then
        UO.QuestRequest()
    End If
End Sub
```

**매개변수 및 실행 설명:**

- QuestRequest는 GameActions.RequestQuestMenu(_world)를 게임 스트림으로 전송합니다. 팀은 작업을 읽거나 생성하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 서버작업 메뉴를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 요청이 완료되었음을 증명하는 것은 아닙니다.
    # 서버.

    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
    UO.QuestRequest()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**매개변수 및 실행 설명:**

- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

---

[ru](API-UO-QuestRequest) · [en](API-UO-QuestRequest-en) · [uk](API-UO-QuestRequest-uk) · [de](API-UO-QuestRequest-de) · [fr](API-UO-QuestRequest-fr) · [it](API-UO-QuestRequest-it) · [es](API-UO-QuestRequest-es) · [zh-tw](API-UO-QuestRequest-zh-tw) · [ja](API-UO-QuestRequest-ja) · [ko](API-UO-QuestRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
