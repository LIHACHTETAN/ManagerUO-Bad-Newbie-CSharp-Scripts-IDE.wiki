# UO.GetCharsListForShard

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트가 알고 있는 현재 shard의 캐릭터 이름을 반환합니다.

## 정확한 구문

```text
UO.GetCharsListForShard() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Array 라인. 알려진 이름이 없으며 현재 문자는 빈 배열입니다.

## 동작

- 관리자 세션은 SessionControl.Characters를 읽습니다. standalone는 account/server에 대해 먼저 LastCharacterManager를 사용합니다. 목록이 비어 있으면 빈 이름 없이 LoginScene.Characters를 읽습니다. 그러면 현재 Player.Name가 유일한 요소로 사용됩니다.
- 이는 지역적으로 유명한 이름입니다. 이 명령은 서버에서 전체 목록을 요청하지 않으며 캐시의 최신성을 보장하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

클라이언트가 알고 있는 현재 shard의 캐릭터 이름을 반환합니다. 이 단계에서는 `GetCharactersForCurrentShard`가 호출됩니다. 관리자 세션은 SessionControl.Characters를 읽습니다. standalone는 먼저 account/server에 대해 LastCharacterManager를 사용합니다. 목록이 비어 있으면 빈 이름 없이 LoginScene.Characters를 읽습니다. 그러면 현재 Player.Name가 유일한 요소로 사용됩니다. 이는 지역적으로 유명한 이름입니다. 이 명령은 서버에서 전체 목록을 요청하지 않으며 캐시의 최신성을 보장하지 않습니다.

```csharp
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. StringArray

`StringArray` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `StringArray`.

#### 3. StringArray

`StringArray` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `StringArray`.

#### 4. GetCharactersForCurrentShard

`GetCharactersForCurrentShard` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `ResolveProfileServerName`가 호출됩니다.

```csharp
public string[] GetCharactersForCurrentShard() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
                return session.Characters;
            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string server = _world.ResolveProfileServerName();
            string[] known = LastCharacterManager.GetKnownCharacters(account, server);
            if (known.Length != 0)
                return known;

            LoginScene loginScene = Client.Game?.GetScene<LoginScene>();
            if (loginScene?.Characters != null)
            {
                string[] current = loginScene.Characters
                    .Where(name => !string.IsNullOrWhiteSpace(name))
                    .ToArray();
                if (current.Length != 0)
                    return current;
            }

            string currentName = _world.Player?.Name ?? string.Empty;
            return string.IsNullOrWhiteSpace(currentName)
                ? Array.Empty<string>()
                : new[] { currentName };
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetCharactersForCurrentShard`.

외부 명령의 결과: Array 라인. 알려진 이름이 없으며 현재 문자는 빈 배열입니다.


## 예제

### 정자체 이름

```vb
# 정자체 이름
#
# 클라이언트가 알고 있는 현재 shard의 캐릭터 이름을 반환합니다.
#
# Array 라인. 알려진 이름이 없으며 현재 문자는 빈 배열입니다.

SUB Main()
    # 루프는 알려진 이름의 실제 배열에서 작동합니다.

    # 루프는 알려진 이름의 실제 배열에서 작동합니다.
    VAR names = UO.GetCharsListForShard()
    FOR i = 0 TO GetArrayLength(names)-1
        UO.Print(names[i])
    NEXT
END SUB
```

**매개변수 및 실행 설명:**

- 루프는 알려진 이름의 실제 배열에서 작동합니다.

### 처음 알려진 이름

```vb
# 처음 알려진 이름
#
# 클라이언트가 알고 있는 현재 shard의 캐릭터 이름을 반환합니다.
#
# Array 라인. 알려진 이름이 없으며 현재 문자는 빈 배열입니다.

SUB Main()
    # 0 인덱스는 비어 있지 않은 배열에만 사용됩니다.

    # 0 인덱스는 비어 있지 않은 배열에만 사용됩니다.
    VAR names = UO.GetCharsListForShard()
    IF GetArrayLength(names) > 0 THEN
        UO.Print(names[0])
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0 인덱스는 비어 있지 않은 배열에만 사용됩니다.

### 이름의 수

```vb
# 이름의 수
#
# 클라이언트가 알고 있는 현재 shard의 캐릭터 이름을 반환합니다.
#
# Array 라인. 알려진 이름이 없으며 현재 문자는 빈 배열입니다.

SUB Main()
    # 목록 크기는 서버의 계정 슬롯 수를 나타내지 않습니다.

    # 목록 크기는 서버의 계정 슬롯 수를 나타내지 않습니다.
    VAR names = UO.GetCharsListForShard()
    UO.Print(STR(GetArrayLength(names)))
END SUB
```

**매개변수 및 실행 설명:**

- 목록 크기는 서버의 계정 슬롯 수를 나타내지 않습니다.

---

[ru](API-UO-GetCharsListForShard) · [en](API-UO-GetCharsListForShard-en) · [uk](API-UO-GetCharsListForShard-uk) · [de](API-UO-GetCharsListForShard-de) · [fr](API-UO-GetCharsListForShard-fr) · [it](API-UO-GetCharsListForShard-it) · [es](API-UO-GetCharsListForShard-es) · [zh-tw](API-UO-GetCharsListForShard-zh-tw) · [ja](API-UO-GetCharsListForShard-ja) · [ko](API-UO-GetCharsListForShard-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
