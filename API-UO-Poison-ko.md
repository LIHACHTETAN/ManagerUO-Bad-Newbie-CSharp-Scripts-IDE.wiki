# UO.Poison

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

필요한 경우 특정 대상에게 스킬 Poisoning를 사용합니다.

## 정확한 구문

```text
UO.Poison() -> Unit
UO.Poison(target:Any) -> Unit
```

## 매개변수

- `target` — 선택적 serial/대상 별칭. 인수 없음 - UseSkill("Poisoning")만 가능합니다. 인수 포함 - UseSkillAtTarget("Poisoning", target).

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 등록된 legacy 명령은 getter 포이즌 저항 또는 포이즌 상태가 아닙니다. 브랜치는 스킬을 호출하고 1/0를 버립니다.
- 목표가 있는 양식에서 UseSkillAtTarget는 긍정적인 serial를 확인하고 기술을 요청하기 전에 목표를 준비합니다. 스킬이 승인되지 않으면 target가 취소됩니다. 서버에 의한 대상 중독은 보장되지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

필요한 경우 특정 대상에게 스킬 Poisoning를 사용합니다.

등록된 legacy 명령은 getter 포이즌 저항 또는 포이즌 상태가 아닙니다. 브랜치는 스킬을 호출하고 1/0를 버립니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. UseSkillAtTarget

등록된 legacy 명령은 getter 포이즌 저항 또는 포이즌 상태가 아닙니다. 브랜치는 스킬을 호출하고 1/0를 버립니다.

목표가 있는 양식에서 UseSkillAtTarget는 긍정적인 serial를 확인하고 기술을 요청하기 전에 목표를 준비합니다. 스킬이 승인되지 않으면 target가 취소됩니다. 서버에 의한 대상 중독은 보장되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `UseSkillAtTarget`.

#### 3. UseSkillCore

목표가 있는 양식에서 UseSkillAtTarget는 긍정적인 serial를 확인하고 기술을 요청하기 전에 목표를 준비합니다. 스킬이 승인되지 않으면 target가 취소됩니다. 서버에 의한 대상 중독은 보장되지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `UseSkillCore`.

목표가 있는 양식에서 UseSkillAtTarget는 긍정적인 serial를 확인하고 기술을 요청하기 전에 목표를 준비합니다. 스킬이 승인되지 않으면 target가 취소됩니다. 서버에 의한 대상 중독은 보장되지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 필요한 경우 특정 대상에게 스킬 Poisoning를 사용합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 필요한 경우 특정 대상에게 스킬 Poisoning를 사용합니다.

    # 필요한 경우 특정 대상에게 스킬 Poisoning를 사용합니다.
    UO.Poison()
End Sub
```

**매개변수 및 실행 설명:**

- 필요한 경우 특정 대상에게 스킬 Poisoning를 사용합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 필요한 경우 특정 대상에게 스킬 Poisoning를 사용합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 등록된 legacy 명령은 getter 포이즌 저항 또는 상태가 아닙니다.
    # Poisoning 브랜치는 스킬을 호출하고 1/0를 버립니다.

    # 등록된 legacy 명령은 getter 포이즌 저항 또는 포이즌 상태가 아닙니다. 브랜치는 스킬을 호출하고 1/0를 버립니다.
    If UO.Exists("lasttarget") Then
        UO.Poison("lasttarget")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 등록된 legacy 명령은 getter 포이즌 저항 또는 포이즌 상태가 아닙니다. 브랜치는 스킬을 호출하고 1/0를 버립니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 필요한 경우 특정 대상에게 스킬 Poisoning를 사용합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 목표 UseSkillAtTarget가 있는 양식에서 긍정적인 serial를 확인하고 요청 전에 목표를 준비합니다.
    # 기술; 스킬이 승인되지 않으면 target가 취소됩니다. 서버에 의한 대상 중독은 보장되지 않습니다.

    # 목표가 있는 양식에서 UseSkillAtTarget는 긍정적인 serial를 확인하고 기술을 요청하기 전에 목표를 준비합니다. 스킬이 승인되지 않으면 target가 취소됩니다. 서버에 의한 대상 중독은 보장되지 않습니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Poison(id)
        UO.Print(UO.Waiting())
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 목표가 있는 양식에서 UseSkillAtTarget는 긍정적인 serial를 확인하고 기술을 요청하기 전에 목표를 준비합니다. 스킬이 승인되지 않으면 target가 취소됩니다. 서버에 의한 대상 중독은 보장되지 않습니다.

---

[ru](API-UO-Poison) · [en](API-UO-Poison-en) · [uk](API-UO-Poison-uk) · [de](API-UO-Poison-de) · [fr](API-UO-Poison-fr) · [it](API-UO-Poison-it) · [es](API-UO-Poison-es) · [zh-tw](API-UO-Poison-zh-tw) · [ja](API-UO-Poison-ja) · [ko](API-UO-Poison-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
