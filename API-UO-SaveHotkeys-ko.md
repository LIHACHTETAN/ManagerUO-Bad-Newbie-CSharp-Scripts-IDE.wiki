# UO.SaveHotkeys

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

매크로와 단축키를 저장합니다.

## 정확한 구문

```text
UO.SaveHotkeys() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- SaveHotkeys는 Invoke를 통해 _world.Macros.Save를 호출합니다. 현재 프로필의 로컬 매크로 테이블이 저장됩니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

매크로와 단축키를 저장합니다.

SaveHotkeys는 Invoke를 통해 _world.Macros.Save를 호출합니다. 현재 프로필의 로컬 매크로 테이블이 저장됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. SaveHotkeys

SaveHotkeys는 Invoke를 통해 _world.Macros.Save를 호출합니다. 현재 프로필의 로컬 매크로 테이블이 저장됩니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SaveHotkeys`.

지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 매크로와 단축키를 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 매크로와 단축키를 저장합니다.

    # 매크로와 단축키를 저장합니다.
    UO.SaveHotkeys()
End Sub
```

**매개변수 및 실행 설명:**

- 매크로와 단축키를 저장합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 매크로와 단축키를 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # SaveHotkeys는 Invoke를 통해 _world.Macros.Save를 호출합니다. 로컬 매크로 테이블이 저장되었습니다.
    # 현재 프로필.

    # SaveHotkeys는 Invoke를 통해 _world.Macros.Save를 호출합니다. 현재 프로필의 로컬 매크로 테이블이 저장됩니다.
    UO.Print(UO.ProfileName())
    UO.SaveHotkeys()
End Sub
```

**매개변수 및 실행 설명:**

- SaveHotkeys는 Invoke를 통해 _world.Macros.Save를 호출합니다. 현재 프로필의 로컬 매크로 테이블이 저장됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 매크로와 단축키를 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 지정된 로컬 데이터만 수정하거나 표시합니다. 서버 확인은 이쪽으로부터
    # 팀이 없습니다.

    # 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
    UO.SaveHotkeys()
    UO.LoadHotkeys()
End Sub
```

**매개변수 및 실행 설명:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

---

[ru](API-UO-SaveHotkeys) · [en](API-UO-SaveHotkeys-en) · [uk](API-UO-SaveHotkeys-uk) · [de](API-UO-SaveHotkeys-de) · [fr](API-UO-SaveHotkeys-fr) · [it](API-UO-SaveHotkeys-it) · [es](API-UO-SaveHotkeys-es) · [zh-tw](API-UO-SaveHotkeys-zh-tw) · [ja](API-UO-SaveHotkeys-ja) · [ko](API-UO-SaveHotkeys-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
