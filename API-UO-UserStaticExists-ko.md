# UO.UserStaticExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

사용자 static 레코드에 ID가 있는지 확인합니다.

## 정확한 구문

```text
UO.UserStaticExists(id:Any) -> Integer
```

## 매개변수

- `id` — Integer ID AddUserStatic; graphic/type도 아니고 serial도 아닙니다.

## 반환값

Integer Boolean: 1 - 키는 state.UserStatics, 0에 있습니다 - 누락되었습니다.

## 동작

- runtime 사전에서는 ContainsKey만 확인됩니다. 지도에서 개체의 가시성, bridge 개체의 성공적인 생성 및 서버 세계는 확인되지 않습니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. UserStaticExists

사용자 static 레코드에 ID가 있는지 확인합니다.

Integer Boolean: 1 - 키는 state.UserStatics, 0에 있습니다 - 누락되었습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `UserStaticExists`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 사용자 static 레코드에 ID가 있는지 확인합니다.
#
# Integer Boolean: 1 - 키는 state.UserStatics, 0에 있습니다 - 누락되었습니다.

Sub Main()
    # 사용자 static 레코드에 ID가 있는지 확인합니다.

    # 사용자 static 레코드에 ID가 있는지 확인합니다.
    UO.Print(UO.UserStaticExists(1))
End Sub
```

**매개변수 및 실행 설명:**

- 사용자 static 레코드에 ID가 있는지 확인합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 사용자 static 레코드에 ID가 있는지 확인합니다.
#
# Integer Boolean: 1 - 키는 state.UserStatics, 0에 있습니다 - 누락되었습니다.

Sub Main()
    # runtime 사전에서는 ContainsKey만 확인됩니다. 지도상의 객체 가시성, 성공
    # bridge 객체 생성 및 서버 월드는 확인되지 않습니다.

    # runtime 사전에서는 ContainsKey만 확인됩니다. 지도에서 개체의 가시성, bridge 개체의 성공적인 생성 및 서버 세계는 확인되지 않습니다.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- runtime 사전에서는 ContainsKey만 확인됩니다. 지도에서 개체의 가시성, bridge 개체의 성공적인 생성 및 서버 세계는 확인되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 사용자 static 레코드에 ID가 있는지 확인합니다.
#
# Integer Boolean: 1 - 키는 state.UserStatics, 0에 있습니다 - 누락되었습니다.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.UserStaticExists(records[0][0]))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-UserStaticExists) · [en](API-UO-UserStaticExists-en) · [uk](API-UO-UserStaticExists-uk) · [de](API-UO-UserStaticExists-de) · [fr](API-UO-UserStaticExists-fr) · [it](API-UO-UserStaticExists-it) · [es](API-UO-UserStaticExists-es) · [zh-tw](API-UO-UserStaticExists-zh-tw) · [ja](API-UO-UserStaticExists-ja) · [ko](API-UO-UserStaticExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
