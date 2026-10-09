# UO.LastContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

마지막 컨테이너의 serial를 읽습니다.

## 정확한 구문

```text
UO.LastContainer() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer — serial를 저장했습니다. 0는 ​​serial가 설치되지 않았음을 의미합니다. 이것은 Boolean도 아니고 graphic/type도 아닙니다. 0이 아닌 ID는 더 이상 세상에 존재하지 않을 수 있습니다.

## 동작

- 필드 소스: _world.LastContainer. 이 명령은 개체를 선택하거나 사용하거나 공격하지 않습니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

마지막 컨테이너의 serial를 읽습니다.

필드 소스: _world.LastContainer. 이 명령은 개체를 선택하거나 사용하거나 공격하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetLastContainer

필드 소스: _world.LastContainer. 이 명령은 개체를 선택하거나 사용하거나 공격하지 않습니다.

Integer — serial를 저장했습니다. 0는 ​​serial가 설치되지 않았음을 의미합니다. 이것은 Boolean도 아니고 graphic/type도 아닙니다. 0이 아닌 ID는 더 이상 세상에 존재하지 않을 수 있습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetLastContainer`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 마지막 컨테이너의 serial를 읽습니다.
#
# Integer — serial를 저장했습니다. 0는 serial가 설치되지 않았음을 의미합니다. 이것은 Boolean도 아니고
# graphic/type; 0이 아닌 ID는 더 이상 세상에 존재하지 않을 수 있습니다.

Sub Main()
    # 마지막 컨테이너의 serial를 읽습니다.

    # 마지막 컨테이너의 serial를 읽습니다.
    Dim id = UO.LastContainer()
    UO.Print(Hex(id))
End Sub
```

**매개변수 및 실행 설명:**

- 마지막 컨테이너의 serial를 읽습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 마지막 컨테이너의 serial를 읽습니다.
#
# Integer — serial를 저장했습니다. 0는 serial가 설치되지 않았음을 의미합니다. 이것은 Boolean도 아니고
# graphic/type; 0이 아닌 ID는 더 이상 세상에 존재하지 않을 수 있습니다.

Sub Main()
    # 필드 소스: _world.LastContainer. 이 명령은 개체를 선택하거나 사용하거나 공격하지 않습니다.

    # 필드 소스: _world.LastContainer. 이 명령은 개체를 선택하거나 사용하거나 공격하지 않습니다.
    Dim id = UO.LastContainer()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 필드 소스: _world.LastContainer. 이 명령은 개체를 선택하거나 사용하거나 공격하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 마지막 컨테이너의 serial를 읽습니다.
#
# Integer — serial를 저장했습니다. 0는 serial가 설치되지 않았음을 의미합니다. 이것은 Boolean도 아니고
# graphic/type; 0이 아닌 ID는 더 이상 세상에 존재하지 않을 수 있습니다.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim before = UO.LastContainer()
    UO.Wait(500)
    Dim after = UO.LastContainer()
    UO.Print(before = after)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-LastContainer) · [en](API-UO-LastContainer-en) · [uk](API-UO-LastContainer-uk) · [de](API-UO-LastContainer-de) · [fr](API-UO-LastContainer-fr) · [it](API-UO-LastContainer-it) · [es](API-UO-LastContainer-es) · [zh-tw](API-UO-LastContainer-zh-tw) · [ja](API-UO-LastContainer-ja) · [ko](API-UO-LastContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
