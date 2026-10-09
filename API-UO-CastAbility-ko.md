# UO.CastAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

UseAbility를 통해 현재 무기의 선택된 능력을 전환합니다. 이미 선택된 능력을 다시 호출하면 선택이 제거됩니다.

## 정확한 구문

```text
UO.CastAbility(abilityId:Integer) -> Integer
UO.CastAbility(abilityName:String) -> Integer
```

## 매개변수

- `abilityName` — ResolveClassicUOAbilityId에 의해 해결되는 능력 이름 또는 번호 문자열; 알 수 없는 값은 0를 제공합니다.
- `abilityId` — Integer부터 1까지 카탈로그 길이 AbilityData.Abilities; 능력은 현재 캐릭터의 primary 또는 secondary와 일치해야 합니다.

## 반환값

Integer 1 - 클라이언트는 현재 primary/secondary 능력을 호출했습니다. 0 - 캐릭터가 없거나 알 수 없는 ID 또는 능력이 현재 무기와 일치하지 않습니다.

## 동작

- 1는 서버의 성공적인 적중이나 리소스 소모가 아닌 클라이언트 요청의 수락을 설명합니다. 현재 primary/secondary 능력이 아닌 ID는 카탈로그에 있어도 0를 반환합니다.
- GameActions.UsePrimaryAbility/UseSecondaryAbility는 0x80 비트를 확인합니다. 비트가 꺼지면 다른 옵션을 선택 취소하고 선택한 능력을 보냅니다. 이미 켜져 있으면 ID 0를 보내 꺼주세요. 그런 다음 비트가 전환됩니다. 1를 반환하면 종료를 포함하여 이 클라이언트 분기에 대한 호출이 확인됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. UseAbility

현재 무기의 선택된 능력을 활성화합니다. 두 형식 모두 UO.UseAbility와 동일한 UseAbility를 사용합니다. 이 단계에서는 `ResolveAbility`, `UseAbility`가 호출됩니다. 1는 ​​서버의 성공적인 적중이나 리소스 소모가 아닌 클라이언트 요청의 수락을 설명합니다. 현재 primary/secondary 능력이 아닌 ID는 카탈로그에 있어도 0를 반환합니다.

```csharp
public int UseAbility(string abilityName)
        {
            int abilityId = bridge.ResolveAbility(abilityName);
            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `UseAbility`.

#### 2. UseAbility

`UseAbility` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `UseAbility`가 호출됩니다.

```csharp
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `UseAbility`.

#### 3. ResolveAbility

`ResolveAbility` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ResolveAbility`.

#### 4. UseAbility

`UseAbility` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int UseAbility(int abilityId) => Invoke(() =>
        {
            if (_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length)
                return 0;

            int primary = (byte)_world.Player.Abilities[0] & 0x7F;
            int secondary = (byte)_world.Player.Abilities[1] & 0x7F;
            if (abilityId == primary)
            {
                GameActions.UsePrimaryAbility(_world);
                return 1;
            }
            if (abilityId == secondary)
            {
                GameActions.UseSecondaryAbility(_world);
                return 1;
            }
            return 0;
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UseAbility`.

#### 5. ResolveClassicUOAbilityId

`ResolveClassicUOAbilityId` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal static int ResolveClassicUOAbilityId(string abilityNameOrId)
        {
            string requested = (abilityNameOrId ?? string.Empty).Trim();
            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))
                return numericId >= 1 && numericId <= AbilityData.Abilities.Length ? numericId : 0;

            string normalized = NormalizeAbilityName(requested);
            if (normalized.Length == 0)
                return 0;

            for (int index = 0; index < AbilityData.Abilities.Length; index++)
            {
                if (NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized
                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized)
                    return index + 1;
            }

            return 0;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ResolveClassicUOAbilityId`.

#### 6. UsePrimaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility는 0x80 비트를 확인합니다. 비트가 꺼지면 다른 옵션을 선택 취소하고 선택한 능력을 보냅니다. 이미 켜져 있으면 ID 0를 보내 꺼주세요. 그런 다음 비트가 전환됩니다. 1를 반환하면 종료를 포함하여 이 클라이언트 분기에 대한 호출이 확인됩니다.

```csharp
public static void UsePrimaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref var ability = ref world.Player.Abilities[0];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, true);
            }
            else
            {
                SendAbility(world, 0, true);
            }

            ability ^= (Ability) 0x80;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/GameActions.cs`; 기능 `UsePrimaryAbility`.

#### 7. UseSecondaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility는 0x80 비트를 확인합니다. 비트가 꺼지면 다른 옵션을 선택 취소하고 선택한 능력을 보냅니다. 이미 켜져 있으면 ID 0를 보내 꺼주세요. 그런 다음 비트가 전환됩니다. 1를 반환하면 종료를 포함하여 이 클라이언트 분기에 대한 호출이 확인됩니다.

```csharp
public static void UseSecondaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref Ability ability = ref world.Player.Abilities[1];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, false);
            }
            else
            {
                SendAbility(world, 0, false);
            }

            ability ^= (Ability) 0x80;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/GameActions.cs`; 기능 `UseSecondaryAbility`.

외부 명령의 결과: Integer 1 - 클라이언트가 현재 primary/secondary 능력을 호출했습니다. 0 - 캐릭터가 없거나 알 수 없는 ID 또는 능력이 현재 무기와 일치하지 않습니다.


## 예제

### 능력 이름 해결

```vb
# 능력 이름 해결
#
# UseAbility를 통해 현재 무기의 선택된 능력을 전환합니다. 이미 선택된 능력을 다시 호출하면 선택이 제거됩니다.
#
# Integer 1 - 클라이언트는 현재 primary/secondary 능력을 호출했습니다. 0 - 캐릭터가 없거나 알 수 없는 ID 또는 능력이 현재 무기와 일치하지
# 않습니다.

SUB Main()
    # 카탈로그의 가용성은 무기 매칭과 별개입니다.

    # 카탈로그의 가용성은 무기 매칭과 별개입니다.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        VAR accepted = UO.CastAbility(id)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 카탈로그의 가용성은 무기 매칭과 별개입니다.

### 이름으로 전화

```vb
# 이름으로 전화
#
# UseAbility를 통해 현재 무기의 선택된 능력을 전환합니다. 이미 선택된 능력을 다시 호출하면 선택이 제거됩니다.
#
# Integer 1 - 클라이언트는 현재 primary/secondary 능력을 호출했습니다. 0 - 캐릭터가 없거나 알 수 없는 ID 또는 능력이 현재 무기와 일치하지
# 않습니다.

SUB Main()
    # 이름은 ID로 확인되고 현재 무기와 비교하여 확인됩니다.

    # 이름은 ID로 확인되고 현재 무기와 비교하여 확인됩니다.
    VAR accepted = UO.CastAbility('Armor Ignore')
    UO.Print(STR(accepted))
END SUB
```

**매개변수 및 실행 설명:**

- 이름은 ID로 확인되고 현재 무기와 비교하여 확인됩니다.

### 잘못된 ID

```vb
# 잘못된 ID
#
# UseAbility를 통해 현재 무기의 선택된 능력을 전환합니다. 이미 선택된 능력을 다시 호출하면 선택이 제거됩니다.
#
# Integer 1 - 클라이언트는 현재 primary/secondary 능력을 호출했습니다. 0 - 캐릭터가 없거나 알 수 없는 ID 또는 능력이 현재 무기와 일치하지
# 않습니다.

SUB Main()
    # 0은 디렉터리 외부에 있으며 활성화하지 않고 0를 반환합니다.

    # 0은 디렉터리 외부에 있으며 활성화하지 않고 0를 반환합니다.
    VAR accepted = UO.CastAbility(0)
    UO.Print(STR(accepted))
END SUB
```

**매개변수 및 실행 설명:**

- 0은 디렉터리 외부에 있으며 활성화하지 않고 0를 반환합니다.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastAbility) · [en](API-UO-CastAbility-en) · [uk](API-UO-CastAbility-uk) · [de](API-UO-CastAbility-de) · [fr](API-UO-CastAbility-fr) · [it](API-UO-CastAbility-it) · [es](API-UO-CastAbility-es) · [zh-tw](API-UO-CastAbility-zh-tw) · [ja](API-UO-CastAbility-ja) · [ko](API-UO-CastAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
