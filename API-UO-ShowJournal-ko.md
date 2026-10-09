# UO.ShowJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 클라이언트 로그 창을 엽니다.

## 정확한 구문

```text
UO.ShowJournal() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ShowJournal는 GameActions.OpenJournal(_world)를 호출합니다. 기록이 지워지지 않으며 텍스트가 서버로 전송되지 않습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

로컬 클라이언트 로그 창을 엽니다.

ShowJournal는 GameActions.OpenJournal(_world)를 호출합니다. 기록이 지워지지 않으며 텍스트가 서버로 전송되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ShowJournal

ShowJournal는 GameActions.OpenJournal(_world)를 호출합니다. 기록이 지워지지 않으며 텍스트가 서버로 전송되지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ShowJournal`.

지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 로컬 클라이언트 로그 창을 엽니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 로컬 클라이언트 로그 창을 엽니다.

    # 로컬 클라이언트 로그 창을 엽니다.
    UO.ShowJournal()
End Sub
```

**매개변수 및 실행 설명:**

- 로컬 클라이언트 로그 창을 엽니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 로컬 클라이언트 로그 창을 엽니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ShowJournal는 GameActions.OpenJournal(_world)를 호출합니다. 기록이 지워지지 않고 텍스트가 서버로 전송되지 않습니다
    # 전송됩니다.

    # ShowJournal는 GameActions.OpenJournal(_world)를 호출합니다. 기록이 지워지지 않으며 텍스트가 서버로 전송되지 않습니다.
    UO.Print("Journal example")
    UO.ShowJournal()
End Sub
```

**매개변수 및 실행 설명:**

- ShowJournal는 GameActions.OpenJournal(_world)를 호출합니다. 기록이 지워지지 않으며 텍스트가 서버로 전송되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 로컬 클라이언트 로그 창을 엽니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 지정된 로컬 데이터만 수정하거나 표시합니다. 서버 확인은 이쪽으로부터
    # 팀이 없습니다.

    # 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
    UO.ShowJournal()
    UO.Print(UO.LineCount())
End Sub
```

**매개변수 및 실행 설명:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

---

[ru](API-UO-ShowJournal) · [en](API-UO-ShowJournal-en) · [uk](API-UO-ShowJournal-uk) · [de](API-UO-ShowJournal-de) · [fr](API-UO-ShowJournal-fr) · [it](API-UO-ShowJournal-it) · [es](API-UO-ShowJournal-es) · [zh-tw](API-UO-ShowJournal-zh-tw) · [ja](API-UO-ShowJournal-ja) · [ko](API-UO-ShowJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
