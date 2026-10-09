# UO.ClearShopList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

활성 프로필의 자동 구매 및 판매 규칙을 제거합니다.

## 정확한 구문

```text
UO.ClearShopList() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- BackNewbieAutoBuyRules 및 BackNewbieAutoSellRules를 지우고, 일반 AutoBuy/AutoSell를 비활성화하고, OptionsGump를 업데이트하고 프로필을 저장합니다. 전리품 목록은 변경되지 않습니다. 프로필이 없으면 빈 작업이 제공됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

활성 프로필의 자동 구매 및 판매 규칙을 제거합니다. 이 단계에서는 `ClearAutoShopRules`가 호출됩니다. BackNewbieAutoBuyRules 및 BackNewbieAutoSellRules를 지우고 일반 AutoBuy/AutoSell를 비활성화하고 OptionsGump를 업데이트하고 프로필을 저장합니다. 전리품 목록은 변경되지 않습니다. 프로필이 없으면 빈 작업이 제공됩니다.

```csharp
case "clearshoplist":
                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ClearAutoShopRules

`ClearAutoShopRules` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void ClearAutoShopRules() => Invoke(() =>
        {
            Profile profile = ProfileManager.CurrentProfile;
            if (profile == null) return;
            profile.BackNewbieAutoBuyRules.Clear();
            profile.BackNewbieAutoSellRules.Clear();
            profile.BackNewbieAutoBuyEnabled = false;
            profile.BackNewbieAutoSellEnabled = false;
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoBuy, false);
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoSell, false);
            ProfileManager.SaveCurrentProfile();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ClearAutoShopRules`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 상태 지우기

```vb
# 상태 지우기
#
# 활성 프로필의 자동 구매 및 판매 규칙을 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 활성 프로필의 자동 구매 및 판매 규칙을 제거합니다.

    # 활성 프로필의 자동 구매 및 판매 규칙을 제거합니다.
    UO.ClearShopList()
END SUB
```

**매개변수 및 실행 설명:**

- 활성 프로필의 자동 구매 및 판매 규칙을 제거합니다.

### 설정 후 지우기

```vb
# 설정 후 지우기
#
# 활성 프로필의 자동 구매 및 판매 규칙을 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 나머지 거래 규칙과 함께 붕대 구매 규칙을 제거합니다.

    # 나머지 거래 규칙과 함께 붕대 구매 규칙을 제거합니다.
    UO.AutoBuy(0x0E21,-1,10)
    UO.ClearShopList()
END SUB
```

**매개변수 및 실행 설명:**

- 나머지 거래 규칙과 함께 붕대 구매 규칙을 제거합니다.

### 재청소

```vb
# 재청소
#
# 활성 프로필의 자동 구매 및 판매 규칙을 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.
    UO.ClearShopList()
    UO.ClearShopList()
END SUB
```

**매개변수 및 실행 설명:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-ClearShopList) · [en](API-UO-ClearShopList-en) · [uk](API-UO-ClearShopList-uk) · [de](API-UO-ClearShopList-de) · [fr](API-UO-ClearShopList-fr) · [it](API-UO-ClearShopList-it) · [es](API-UO-ClearShopList-es) · [zh-tw](API-UO-ClearShopList-zh-tw) · [ja](API-UO-ClearShopList-ja) · [ko](API-UO-ClearShopList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
