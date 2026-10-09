# UO.GetUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

저장된 사용자 static 레코드를 읽습니다.

## 정확한 구문

```text
UO.GetUserStatic(id:Any) -> String
```

## 매개변수

- `id` — Integer ID, AddUserStatic 수신; graphic/type도 아니고 세상의 serial도 아닙니다.

## 반환값

String - 직렬화된 레코드를 저장했습니다. 알 수 없는 ID는 빈 문자열을 제공합니다.

## 동작

- state.UserStatics.TryGetValue는 문자열을 구문 분석하지 않고 반환합니다. 기하학적 표기법 - "graphic|x|y|z|hue|map"; 이전 텍스트 항목은 다른 텍스트일 수 있습니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. GetUserStatic

저장된 사용자 static 레코드를 읽습니다.

String - 직렬화된 레코드를 저장했습니다. 알 수 없는 ID는 빈 문자열을 제공합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetUserStatic`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 저장된 사용자 static 레코드를 읽습니다.
#
# String - 직렬화된 레코드를 저장했습니다. 알 수 없는 ID는 빈 문자열을 제공합니다.

Sub Main()
    # 저장된 사용자 static 레코드를 읽습니다.

    # 저장된 사용자 static 레코드를 읽습니다.
    UO.Print(UO.GetUserStatic(1))
End Sub
```

**매개변수 및 실행 설명:**

- 저장된 사용자 static 레코드를 읽습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 저장된 사용자 static 레코드를 읽습니다.
#
# String - 직렬화된 레코드를 저장했습니다. 알 수 없는 ID는 빈 문자열을 제공합니다.

Sub Main()
    # state.UserStatics.TryGetValue는 문자열을 구문 분석하지 않고 반환합니다. 기하학적 표기법 -
    # "graphic|x|y|z|hue|map"; 이전 텍스트 항목은 다른 텍스트일 수 있습니다.

    # state.UserStatics.TryGetValue는 문자열을 구문 분석하지 않고 반환합니다. 기하학적 표기법 - "graphic|x|y|z|hue|map"; 이전 텍스트 항목은 다른 텍스트일 수 있습니다.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- state.UserStatics.TryGetValue는 문자열을 구문 분석하지 않고 반환합니다. 기하학적 표기법 - "graphic|x|y|z|hue|map"; 이전 텍스트 항목은 다른 텍스트일 수 있습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 저장된 사용자 static 레코드를 읽습니다.
#
# String - 직렬화된 레코드를 저장했습니다. 알 수 없는 ID는 빈 문자열을 제공합니다.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.GetUserStatic(records[0][0]))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-GetUserStatic) · [en](API-UO-GetUserStatic-en) · [uk](API-UO-GetUserStatic-uk) · [de](API-UO-GetUserStatic-de) · [fr](API-UO-GetUserStatic-fr) · [it](API-UO-GetUserStatic-it) · [es](API-UO-GetUserStatic-es) · [zh-tw](API-UO-GetUserStatic-zh-tw) · [ja](API-UO-GetUserStatic-ja) · [ko](API-UO-GetUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
