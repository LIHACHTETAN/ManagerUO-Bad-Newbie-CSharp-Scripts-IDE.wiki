# UO.SaveConfig

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 프로필 ClassicUO를 저장합니다.

## 정확한 구문

```text
UO.SaveConfig() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- SaveConfig는 Invoke를 통해 ProfileManager.SaveCurrentProfile를 호출합니다. 이 명령은 로컬 프로필 설정을 기록합니다. 경로는 ProfileManager에서 가져옵니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. SaveConfig

현재 프로필 ClassicUO를 저장합니다.

SaveConfig는 Invoke를 통해 ProfileManager.SaveCurrentProfile를 호출합니다. 이 명령은 로컬 프로필 설정을 기록합니다. 경로는 ProfileManager에서 가져옵니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SaveConfig`.

#### 2. SaveConfig

SaveConfig는 Invoke를 통해 ProfileManager.SaveCurrentProfile를 호출합니다. 이 명령은 로컬 프로필 설정을 기록합니다. 경로는 ProfileManager에서 가져옵니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SaveConfig`.

지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 현재 프로필 ClassicUO를 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 현재 프로필 ClassicUO를 저장합니다.

    # 현재 프로필 ClassicUO를 저장합니다.
    UO.SaveConfig()
End Sub
```

**매개변수 및 실행 설명:**

- 현재 프로필 ClassicUO를 저장합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 현재 프로필 ClassicUO를 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # SaveConfig는 Invoke를 통해 ProfileManager.SaveCurrentProfile를 호출합니다. 명령은 다음과 같습니다
    # 로컬 프로필 설정; 경로는 ProfileManager에서 가져옵니다.

    # SaveConfig는 Invoke를 통해 ProfileManager.SaveCurrentProfile를 호출합니다. 이 명령은 로컬 프로필 설정을 기록합니다. 경로는 ProfileManager에서 가져옵니다.
    UO.Print(UO.ProfileName())
    UO.SaveConfig()
End Sub
```

**매개변수 및 실행 설명:**

- SaveConfig는 Invoke를 통해 ProfileManager.SaveCurrentProfile를 호출합니다. 이 명령은 로컬 프로필 설정을 기록합니다. 경로는 ProfileManager에서 가져옵니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 현재 프로필 ClassicUO를 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 지정된 로컬 데이터만 수정하거나 표시합니다. 서버 확인은 이쪽으로부터
    # 팀이 없습니다.

    # 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
    UO.SaveConfig()
    UO.Print(UO.ShardPath())
End Sub
```

**매개변수 및 실행 설명:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

---

[ru](API-UO-SaveConfig) · [en](API-UO-SaveConfig-en) · [uk](API-UO-SaveConfig-uk) · [de](API-UO-SaveConfig-de) · [fr](API-UO-SaveConfig-fr) · [it](API-UO-SaveConfig-it) · [es](API-UO-SaveConfig-es) · [zh-tw](API-UO-SaveConfig-zh-tw) · [ja](API-UO-SaveConfig-ja) · [ko](API-UO-SaveConfig-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
