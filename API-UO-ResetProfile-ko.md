# UO.ResetProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

활성 프로필을 기본값으로 재설정합니다.

## 정확한 구문

```text
UO.ResetProfile() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ResetProfile는 ProfileManager.ResetCurrentProfileToDefault를 호출합니다. 활성 프로필이 없으면 오류가 표시됩니다. 로컬 설정을 변경하므로 저장된 사용자 값이 손실될 수 있습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

활성 프로필을 기본값으로 재설정합니다.

ResetProfile는 ProfileManager.ResetCurrentProfileToDefault를 호출합니다. 활성 프로필이 없으면 오류가 표시됩니다. 로컬 설정을 변경하므로 저장된 사용자 값이 손실될 수 있습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. ResetProfile

ResetProfile는 ProfileManager.ResetCurrentProfileToDefault를 호출합니다. 활성 프로필이 없으면 오류가 표시됩니다. 로컬 설정을 변경하므로 저장된 사용자 값이 손실될 수 있습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ResetProfile`.

지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 활성 프로필을 기본값으로 재설정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 활성 프로필을 기본값으로 재설정합니다.

    # 활성 프로필을 기본값으로 재설정합니다.
    UO.ResetProfile()
End Sub
```

**매개변수 및 실행 설명:**

- 활성 프로필을 기본값으로 재설정합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 활성 프로필을 기본값으로 재설정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ResetProfile는 ProfileManager.ResetCurrentProfileToDefault를 호출합니다. 활성 프로필이 없는 경우
    # 오류가 표시됩니다. 로컬 설정을 변경하여 사용자 값을 저장합니다.
    # 분실될 수 있습니다.

    # ResetProfile는 ProfileManager.ResetCurrentProfileToDefault를 호출합니다. 활성 프로필이 없으면 오류가 표시됩니다. 로컬 설정을 변경하므로 저장된 사용자 값이 손실될 수 있습니다.
    UO.Print(UO.ProfileName())
    UO.ResetProfile()
End Sub
```

**매개변수 및 실행 설명:**

- ResetProfile는 ProfileManager.ResetCurrentProfileToDefault를 호출합니다. 활성 프로필이 없으면 오류가 표시됩니다. 로컬 설정을 변경하므로 저장된 사용자 값이 손실될 수 있습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 활성 프로필을 기본값으로 재설정합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 지정된 로컬 데이터만 수정하거나 표시합니다. 서버 확인은 이쪽으로부터
    # 팀이 없습니다.

    # 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
    UO.ResetProfile()
    UO.SaveConfig()
End Sub
```

**매개변수 및 실행 설명:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

---

[ru](API-UO-ResetProfile) · [en](API-UO-ResetProfile-en) · [uk](API-UO-ResetProfile-uk) · [de](API-UO-ResetProfile-de) · [fr](API-UO-ResetProfile-fr) · [it](API-UO-ResetProfile-it) · [es](API-UO-ResetProfile-es) · [zh-tw](API-UO-ResetProfile-zh-tw) · [ja](API-UO-ResetProfile-ja) · [ko](API-UO-ResetProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
