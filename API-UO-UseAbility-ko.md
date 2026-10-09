# UO.UseAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 무기에 사용할 수 있는 능력을 요청합니다.

## 정확한 구문

```text
UO.UseAbility(abilityId:Integer) -> Integer
UO.UseAbility(abilityName:String) -> Integer
```

## 매개변수

- `abilityName` — 능력 이름은 Integer ID 1..AbilityData.Abilities.Length 중 하나입니다. 이름은 정규화됩니다. 문자/숫자만 대문자로 저장되고 비교됩니다. 숫자 텍스트는 ID를 의미합니다.
- `abilityId` — 능력 이름은 Integer ID 1..AbilityData.Abilities.Length 중 하나입니다. 이름은 정규화됩니다. 문자/숫자만 대문자로 저장되고 비교됩니다. 숫자 텍스트는 ID를 의미합니다.

## 반환값

Integer Boolean: 1 - ID는 현재 Player의 주/보조 능력과 일치하고 해당 GameActions가 소환됩니다. 0 - Player 없음, 알 수 없는 ID/이름 또는 능력이 현재 무기에 속하지 않습니다.

## 동작

- 문자열 형식은 ResolveAbility를 사용합니다. 숫자는 즉시 bridge.UseAbility입니다. Bridge는 현재 두 가지 능력에서 0x80를 마스크하고 ID와 일치시킨 다음 UsePrimaryAbility 또는 UseSecondaryAbility를 소환합니다.
- 이는 적중, mana 지출 또는 서버에 의한 활성화 확인이 아닌 로컬 요청을 수락하는 것입니다. 사용 가능한 ID 읽기 GetWeaponAbilities, 활성 이름은 GetActiveAbility입니다.
- GameActions는 선택 비트 0x80을 토글합니다. 이미 선택한 능력이면 ID 0을 보내고 선택을 해제합니다. 아니면 양쪽 선택 비트를 지운 뒤 선택한 ID를 보내고 로컬에서 선택합니다. 반복 호출은 능력을 끌 수 있습니다. 로컬 변경은 공격 성공이나 서버 확인이 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. UseAbility

현재 무기에 사용할 수 있는 능력을 요청합니다.

문자열 형식은 ResolveAbility를 사용합니다. 숫자는 즉시 bridge.UseAbility입니다. Bridge는 현재 두 가지 능력에서 0x80를 마스크하고 ID와 일치시킨 다음 UsePrimaryAbility 또는 UseSecondaryAbility를 소환합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `UseAbility`.

#### 2. ResolveClassicUOAbilityId

문자열 형식은 ResolveAbility를 사용합니다. 숫자는 즉시 bridge.UseAbility입니다. Bridge는 현재 두 가지 능력에서 0x80를 마스크하고 ID와 일치시킨 다음 UsePrimaryAbility 또는 UseSecondaryAbility를 소환합니다.

이는 적중, mana 지출 또는 서버에 의한 활성화 확인이 아닌 로컬 요청을 수락하는 것입니다. 사용 가능한 ID 읽기 GetWeaponAbilities, 활성 이름은 GetActiveAbility입니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ResolveClassicUOAbilityId`.

#### 3. UseAbility

이는 적중, mana 지출 또는 서버에 의한 활성화 확인이 아닌 로컬 요청을 수락하는 것입니다. 사용 가능한 ID 읽기 GetWeaponAbilities, 활성 이름은 GetActiveAbility입니다.

Integer Boolean: 1 - ID는 현재 Player의 주/보조 능력과 일치하고 해당 GameActions가 소환됩니다. 0 - Player 없음, 알 수 없는 ID/이름 또는 능력이 현재 무기에 속하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UseAbility`.

#### 4. UsePrimaryAbility

GameActions는 선택 비트 0x80을 토글합니다. 이미 선택한 능력이면 ID 0을 보내고 선택을 해제합니다. 아니면 양쪽 선택 비트를 지운 뒤 선택한 ID를 보내고 로컬에서 선택합니다. 반복 호출은 능력을 끌 수 있습니다. 로컬 변경은 공격 성공이나 서버 확인이 아닙니다.

GameActions는 선택 비트 0x80을 토글합니다. 이미 선택한 능력이면 ID 0을 보내고 선택을 해제합니다. 아니면 양쪽 선택 비트를 지운 뒤 선택한 ID를 보내고 로컬에서 선택합니다. 반복 호출은 능력을 끌 수 있습니다. 로컬 변경은 공격 성공이나 서버 확인이 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/GameActions.cs`; 기능 `UsePrimaryAbility`.

#### 5. UseSecondaryAbility

GameActions는 선택 비트 0x80을 토글합니다. 이미 선택한 능력이면 ID 0을 보내고 선택을 해제합니다. 아니면 양쪽 선택 비트를 지운 뒤 선택한 ID를 보내고 로컬에서 선택합니다. 반복 호출은 능력을 끌 수 있습니다. 로컬 변경은 공격 성공이나 서버 확인이 아닙니다.

GameActions는 선택 비트 0x80을 토글합니다. 이미 선택한 능력이면 ID 0을 보내고 선택을 해제합니다. 아니면 양쪽 선택 비트를 지운 뒤 선택한 ID를 보내고 로컬에서 선택합니다. 반복 호출은 능력을 끌 수 있습니다. 로컬 변경은 공격 성공이나 서버 확인이 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/GameActions.cs`; 기능 `UseSecondaryAbility`.

이는 적중, mana 지출 또는 서버에 의한 활성화 확인이 아닌 로컬 요청을 수락하는 것입니다. 사용 가능한 ID 읽기 GetWeaponAbilities, 활성 이름은 GetActiveAbility입니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 현재 무기에 사용할 수 있는 능력을 요청합니다.
#
# Integer Boolean: 1 - ID는 현재 Player의 주/보조 능력과 일치하며
# 해당 GameActions가 호출됩니다. 0 - Player 없음, 알 수 없음 ID/이름 또는 능력 없음
# 현재 무기에 속합니다.

Sub Main()
    # 현재 무기에 사용할 수 있는 능력을 요청합니다.

    # 현재 무기에 사용할 수 있는 능력을 요청합니다.
    UO.Print(UO.UseAbility("Armor Ignore"))
End Sub
```

**매개변수 및 실행 설명:**

- 현재 무기에 사용할 수 있는 능력을 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 현재 무기에 사용할 수 있는 능력을 요청합니다.
#
# Integer Boolean: 1 - ID는 현재 Player의 주/보조 능력과 일치하며
# 해당 GameActions가 호출됩니다. 0 - Player 없음, 알 수 없음 ID/이름 또는 능력 없음
# 현재 무기에 속합니다.

Sub Main()
    # 문자열 형식은 ResolveAbility를 사용합니다. 숫자는 즉시 bridge.UseAbility입니다. Bridge 마스크
    # 현재 두 가지 능력에 대해 0x80를 사용하고 ID와 일치한 다음 UsePrimaryAbility를 호출하거나
    # UseSecondaryAbility.

    # 문자열 형식은 ResolveAbility를 사용합니다. 숫자는 즉시 bridge.UseAbility입니다. Bridge는 현재 두 가지 능력에서 0x80를 마스크하고 ID와 일치시킨 다음 UsePrimaryAbility 또는 UseSecondaryAbility를 소환합니다.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.UseAbility(abilities[0]))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 문자열 형식은 ResolveAbility를 사용합니다. 숫자는 즉시 bridge.UseAbility입니다. Bridge는 현재 두 가지 능력에서 0x80를 마스크하고 ID와 일치시킨 다음 UsePrimaryAbility 또는 UseSecondaryAbility를 소환합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 현재 무기에 사용할 수 있는 능력을 요청합니다.
#
# Integer Boolean: 1 - ID는 현재 Player의 주/보조 능력과 일치하며
# 해당 GameActions가 호출됩니다. 0 - Player 없음, 알 수 없음 ID/이름 또는 능력 없음
# 현재 무기에 속합니다.

Sub Main()
    # 이는 적중, mana 지출 또는 활성화 확인이 아닌 로컬 요청을 수락하는 것입니다.
    # 서버. 사용 가능한 ID 읽기 GetWeaponAbilities, 활성 이름은 GetActiveAbility입니다.

    # 이는 적중, mana 지출 또는 서버에 의한 활성화 확인이 아닌 로컬 요청을 수락하는 것입니다. 사용 가능한 ID 읽기 GetWeaponAbilities, 활성 이름은 GetActiveAbility입니다.
    Dim id = UO.GetAbilityID("Armor Ignore")
    If id > 0 Then
        Dim accepted = UO.UseAbility(id)
        UO.Print(accepted)
        UO.Print(UO.GetActiveAbility())
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 이는 적중, mana 지출 또는 서버에 의한 활성화 확인이 아닌 로컬 요청을 수락하는 것입니다. 사용 가능한 ID 읽기 GetWeaponAbilities, 활성 이름은 GetActiveAbility입니다.

---

[ru](API-UO-UseAbility) · [en](API-UO-UseAbility-en) · [uk](API-UO-UseAbility-uk) · [de](API-UO-UseAbility-de) · [fr](API-UO-UseAbility-fr) · [it](API-UO-UseAbility-it) · [es](API-UO-UseAbility-es) · [zh-tw](API-UO-UseAbility-zh-tw) · [ja](API-UO-UseAbility-ja) · [ko](API-UO-UseAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
