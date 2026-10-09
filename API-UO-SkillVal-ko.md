# UO.SkillVal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

legacy 스킬 수치 또는 모드/증가량을 읽어옵니다.

## 정확한 구문

```text
UO.SkillVal(skill:Any, variant:Any) -> Integer
UO.SkillVal(skillName:String) -> Integer
```

## 매개변수

- `variant` — 옵션 Integer: 0 - 유효 값(기본값), 1 - 기본 값, 2 - runtime, 3 - 차단 모드에서 이 스킬을 처음 읽을 때 기본 값이 증가합니다.
- `skillName` — runtime의 skillNameToSkillId 사전에 있는 이름입니다. 예: "Mining". 대소문자는 무시하지만 공백을 잘라내거나 _를 바꾸지는 않습니다. 이 legacy 함수에서 숫자 텍스트는 인덱스가 아닙니다. 알 수 없는 이름은 메시지를 표시하고 0을 반환합니다.
- `skill` — runtime의 skillNameToSkillId 사전에 있는 이름입니다. 예: "Mining". 대소문자는 무시하지만 공백을 잘라내거나 _를 바꾸지는 않습니다. 이 legacy 함수에서 숫자 텍스트는 인덱스가 아닙니다. 알 수 없는 이름은 메시지를 표시하고 0을 반환합니다.

## 반환값

Integer: 형식 0/1/2는 기술 점수의 10분의 1입니다(951 = 95.1). 형식 3은 잠금 모드 0/1/2이며 플레이어나 기술이 없으면 -1입니다. 알 수 없는 이름이나 형식은 0입니다. base가 runtime의 저장된 baseline보다 작으면 형식 2는 음수가 될 수 있으며 플레이어가 없어 base=0인 경우도 포함합니다. Boolean이 아닙니다.

## 동작

- variant를 선택하기 전에는 SkillBaseVal를 취하고, 스킬을 처음 읽는 경우에는 baseline가 저장됩니다. 따라서 variant=0/1/3만 읽어도 미래 성장 variant=2의 출발점이 됩니다.
- 잘못된 variant는 메시지를 표시하고 0를 제공하지만 baseline가 이미 생성되었을 수 있습니다. GetSkillValue/GetSkillCurrentValue 값은 Decimal 안경으로 측정되었으며 척도가 다릅니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. SkillVal

legacy 스킬 수치 또는 모드/증가량을 읽어옵니다.

variant를 선택하기 전에는 SkillBaseVal를 취하고, 스킬을 처음 읽는 경우에는 baseline가 저장됩니다. 따라서 variant=0/1/3만 읽어도 미래 성장 variant=2의 출발점이 됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SkillVal`.

#### 2. ConvertSkillName

variant를 선택하기 전에는 SkillBaseVal를 취하고, 스킬을 처음 읽는 경우에는 baseline가 저장됩니다. 따라서 variant=0/1/3만 읽어도 미래 성장 variant=2의 출발점이 됩니다.

잘못된 variant는 메시지를 표시하고 0를 제공하지만 baseline가 이미 생성되었을 수 있습니다. GetSkillValue/GetSkillCurrentValue 값은 Decimal 안경으로 측정되었으며 척도가 다릅니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ConvertSkillName`.

#### 3. SkillVal

잘못된 variant는 메시지를 표시하고 0를 제공하지만 baseline가 이미 생성되었을 수 있습니다. GetSkillValue/GetSkillCurrentValue 값은 Decimal 안경으로 측정되었으며 척도가 다릅니다.

Integer: 형식 0/1/2는 기술 점수의 10분의 1입니다(951 = 95.1). 형식 3은 잠금 모드 0/1/2이며 플레이어나 기술이 없으면 -1입니다. 알 수 없는 이름이나 형식은 0입니다. base가 runtime의 저장된 baseline보다 작으면 형식 2는 음수가 될 수 있으며 플레이어가 없어 base=0인 경우도 포함합니다. Boolean이 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SkillVal`.

#### 4. SkillBaseVal

잘못된 variant는 메시지를 표시하고 0를 제공하지만 baseline가 이미 생성되었을 수 있습니다. GetSkillValue/GetSkillCurrentValue 값은 Decimal 안경으로 측정되었으며 척도가 다릅니다.

Integer: 형식 0/1/2는 기술 점수의 10분의 1입니다(951 = 95.1). 형식 3은 잠금 모드 0/1/2이며 플레이어나 기술이 없으면 -1입니다. 알 수 없는 이름이나 형식은 0입니다. base가 runtime의 저장된 baseline보다 작으면 형식 2는 음수가 될 수 있으며 플레이어가 없어 base=0인 경우도 포함합니다. Boolean이 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SkillBaseVal`.

#### 5. SkillLockVal

runtime의 skillNameToSkillId 사전에 있는 이름입니다. 예: "Mining". 대소문자는 무시하지만 공백을 잘라내거나 _를 바꾸지는 않습니다. 이 legacy 함수에서 숫자 텍스트는 인덱스가 아닙니다. 알 수 없는 이름은 메시지를 표시하고 0을 반환합니다.

Integer: 형식 0/1/2는 기술 점수의 10분의 1입니다(951 = 95.1). 형식 3은 잠금 모드 0/1/2이며 플레이어나 기술이 없으면 -1입니다. 알 수 없는 이름이나 형식은 0입니다. base가 runtime의 저장된 baseline보다 작으면 형식 2는 음수가 될 수 있으며 플레이어가 없어 base=0인 경우도 포함합니다. Boolean이 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SkillLockVal`.

Integer: 형식 0/1/2는 기술 점수의 10분의 1입니다(951 = 95.1). 형식 3은 잠금 모드 0/1/2이며 플레이어나 기술이 없으면 -1입니다. 알 수 없는 이름이나 형식은 0입니다. base가 runtime의 저장된 baseline보다 작으면 형식 2는 음수가 될 수 있으며 플레이어가 없어 base=0인 경우도 포함합니다. Boolean이 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# legacy 스킬 수치 또는 모드/증가량을 읽어옵니다.
#
# Integer: 옵션 0/1/2 - 스킬 포인트의 전체 10분의 1입니다(951는 95.1를 의미합니다). 옵션 3 - 0/1/2
# (성장/감소/차단). 알 수 없는 스킬/옵션은 0를 주므로 Boolean가 아닙니다.

Sub Main()
    # legacy 스킬 수치 또는 모드/증가량을 읽어옵니다.

    # legacy 스킬 수치 또는 모드/증가량을 읽어옵니다.
    UO.Print(UO.SkillVal("Mining"))
    UO.Print(UO.SkillVal("Mining", 1))
End Sub
```

**매개변수 및 실행 설명:**

- legacy 스킬 수치 또는 모드/증가량을 읽어옵니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# legacy 스킬 수치 또는 모드/증가량을 읽어옵니다.
#
# Integer: 옵션 0/1/2 - 스킬 포인트의 전체 10분의 1입니다(951는 95.1를 의미합니다). 옵션 3 - 0/1/2
# (성장/감소/차단). 알 수 없는 스킬/옵션은 0를 주므로 Boolean가 아닙니다.

Sub Main()
    # variant를 선택하기 전에 SkillBaseVal를 선택하고 스킬을 처음 읽는 경우 저장
    # baseline. 따라서 variant=0/1/3를 읽는 것만으로도 미래 성장의 출발점이 됩니다.
    # variant=2.

    # variant를 선택하기 전에는 SkillBaseVal를 취하고, 스킬을 처음 읽는 경우에는 baseline가 저장됩니다. 따라서 variant=0/1/3만 읽어도 미래 성장 variant=2의 출발점이 됩니다.
    Dim baseline = UO.SkillVal("Mining", 2)
    UO.Wait(1000)
    UO.Print(UO.SkillVal("Mining", 2) - baseline)
End Sub
```

**매개변수 및 실행 설명:**

- variant를 선택하기 전에는 SkillBaseVal를 취하고, 스킬을 처음 읽는 경우에는 baseline가 저장됩니다. 따라서 variant=0/1/3만 읽어도 미래 성장 variant=2의 출발점이 됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# legacy 스킬 수치 또는 모드/증가량을 읽어옵니다.
#
# Integer: 옵션 0/1/2 - 스킬 포인트의 전체 10분의 1입니다(951는 95.1를 의미합니다). 옵션 3 - 0/1/2
# (성장/감소/차단). 알 수 없는 스킬/옵션은 0를 주므로 Boolean가 아닙니다.

Sub Main()
    # 잘못된 variant는 메시지를 표시하고 0를 제공하지만 baseline가 이미 생성되었을 수 있습니다. 가치
    # GetSkillValue/GetSkillCurrentValue는 Decimal 안경으로 측정되며 크기가 다릅니다.

    # 잘못된 variant는 메시지를 표시하고 0를 제공하지만 baseline가 이미 생성되었을 수 있습니다. GetSkillValue/GetSkillCurrentValue 값은 Decimal 안경으로 측정되었으며 척도가 다릅니다.
    Dim lockMode = UO.SkillVal("Mining", 3)
    If lockMode = 2 Then
        UO.Print("Skill locked")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 잘못된 variant는 메시지를 표시하고 0를 제공하지만 baseline가 이미 생성되었을 수 있습니다. GetSkillValue/GetSkillCurrentValue 값은 Decimal 안경으로 측정되었으며 척도가 다릅니다.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-SkillVal) · [en](API-UO-SkillVal-en) · [uk](API-UO-SkillVal-uk) · [de](API-UO-SkillVal-de) · [fr](API-UO-SkillVal-fr) · [it](API-UO-SkillVal-it) · [es](API-UO-SkillVal-es) · [zh-tw](API-UO-SkillVal-zh-tw) · [ja](API-UO-SkillVal-ja) · [ko](API-UO-SkillVal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
