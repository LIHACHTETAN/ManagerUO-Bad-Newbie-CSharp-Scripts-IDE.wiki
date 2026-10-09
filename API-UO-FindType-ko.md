# UO.FindType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트가 이미 다운로드한 아이템과 캐릭터를 검색합니다. 종류, 색상, 용기, 거리, 추가 필터로 검색할 수 있습니다. 결과는 선택한 개체의 hex 문자열 serial입니다. 빈 문자열은 일치 항목이 없음을 의미합니다. 팀 자체는 컨테이너를 열지 않고, 아이템을 집지 않으며, 발견된 대상을 공격하지 않습니다.

## 정확한 구문

```text
UO.FindType(type:Any) -> String
UO.FindType(type:Any, color:Any) -> String
UO.FindType(type:Any, color:Any, container:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any, nameMask:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, recursive:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, range:Any) -> String
```

## 매개변수

- `type` — 항목의 graphic 또는 문자의 body: 정수 또는 숫자 문자열. 0x0EED - 금; 0x0190(400) - 인간 남성; 0x0191 (401) - 여성 인간. 하나의 type 0x0190에는 0x0191가 포함되지 않습니다. 두 성별의 문자 목록을 보려면 body="0x0190|0x0191"와 함께 GetMobiles를 사용하세요. 마스크는 이 단일 인수 FindType로 전달되지 않습니다. 음수 값 또는 0xFFFF는 유형 필터를 제거합니다.
- `color` — Hue/색상: 정수 또는 숫자 문자열. -1 또는 0xFFFF는 ​​모든 색상을 의미합니다. 0 - 특히 hue 0입니다. 두 인수 형식의 특징: 두 번째 위치의 "ground", "backpack", "my" 줄은 색상 대신 검색 영역을 선택합니다. "my"는 로드된 하위 컨테이너를 우회할 수 있도록 합니다.
- `container` — 검색 영역: "ground" - 세계, "backpack" - 배낭의 최상위 수준, "my" - 짧은 형식의 하위 컨테이너가 로드된 배낭. 컨테이너의 serial나 저장된 객체 이름을 전달할 수도 있습니다. 컨테이너는 자동으로 열리지 않습니다. 인수의 확장 형식 7–14는 지정된 컨테이너의 내용을 직접 반복하며 recursive 플래그가 없습니다.
- `range` — 4인수 형식의 네 번째 인수: 셀 내 거리. 음수 값은 일반 FindDistance 설정을 사용합니다. 0는 동일한 셀에 일치하는 항목만 남깁니다. 컨테이너에 있는 항목의 경우 세계에서 컨테이너의 위치가 고려됩니다.
- `distance` — 5개 인수 형식의 4 위치에 있는 셀의 거리입니다. -1는 FindDistance를 사용합니다. 0 이상의 숫자는 명시적인 제한을 설정합니다. 이는 경로의 길이가 아닌 검색 반경입니다.
- `recursive` — 5개 인수 형식의 다섯 번째 인수만: 1/TRUE - 로드된 하위 컨테이너에서도 검색하고, 0/FALSE - 최상위 수준만 검색합니다. 이것은 notoriety가 아닙니다. 6개 인수 형식으로 전환하면 5 위치의 의미가 변경됩니다.
- `notoriety` — 인수 형식 6–14에서 5를 배치합니다. 캐릭터 평판: 0 unknown, 1 innocent, 2 ally, 3 attackable, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable. 숫자, 문자열 "3|6" 또는 값 배열을 전달할 수 있습니다. -1, 0xFFFF 또는 "any"는 필터를 비활성화합니다. 필터가 활성화되면 항목이 제외됩니다. 해당 항목에는 notoriety가 없습니다.
- `nearest` — 위치 6: 1/TRUE - 가장 가까운 적합한 문자를 선택하고 확장 형식 7–14 - 허용되는 유형 중 가장 가까운 후보를 선택합니다. 거리가 동일하면 serial가 사용됩니다. 0/FALSE는 검색 순서를 유지합니다. 6인수 형식에서는 항목 찾기를 진행할 때 일반 항목 검색 순서를 사용합니다.
- `maxZ` — 위치 7: 자체 문자가 있는 Z의 최대 절대 높이 차이입니다. 0 - 같은 높이; -1는 FindVertical를 사용합니다. 컨테이너 안에 있는 품목의 경우 컨테이너 높이를 확인합니다. 이것은 층 번호가 아닙니다.
- `mobileOnly` — 위치 8: 1/TRUE - 캐릭터와 몹만 남깁니다. 0/FALSE - 아이템도 허용됩니다. 인수가 없으면 FALSE입니다.
- `itemOnly` — 위치 9: 1/TRUE - 항목만 남겨둡니다. 0/FALSE - 문자도 허용됩니다. 누락된 경우 FALSE. 동시 mobileOnly=TRUE 및 itemOnly=TRUE는 빈 결과를 제공합니다.
- `includeIgnored` — 위치 10: 1/TRUE - IgnoreList의 개체를 허용합니다. 0/FALSE - 제외합니다. 기본 FALSE. IgnoreList 명령 자체는 변경되지 않습니다.
- `includeSelf` — 포지션 11: 1/TRUE - mobile 후보 중에서 자신만의 캐릭터를 허용하세요. 0/FALSE - 삭제합니다. 기본 FALSE. 아이템에는 영향을 주지 않습니다.
- `aliveOnly` — 위치 12: 1/TRUE - 죽은 문자를 제외합니다. 0/FALSE - 두 상태를 모두 허용합니다. 기본 FALSE. 이 필터는 항목 상태를 확인하지 않습니다.
- `visibleOnly` — 위치 13: 1/TRUE - IsVisible에 대한 긍정적인 확인이 필요합니다. 0/FALSE - 사용하지 마세요. 기본 FALSE. 이 명령은 여전히 ​​클라이언트에 알려진 개체에만 작동합니다.
- `nameMask` — 위치 14: 이름의 텍스트 부분이며 대소문자를 구분하지 않습니다. 문자열 "orc|troll"는 두 일치 중 하나를 허용합니다. 구분 기호는 쉼표나 세미콜론일 수도 있습니다. 빈 문자열 "any" 또는 "-1"는 필터를 제거합니다. 이는 정규식이나 *가 포함된 마스크가 아닌 하위 문자열 검색입니다. 인수가 누락되면 필터가 비활성화됩니다.

## 반환값

String: 예: "0x40001234". 아무것도 발견되지 않은 경우 - "". 빈 문자열과 비교하여 결과를 확인합니다. 발견된 개체 수 또는 해당 개체에 대한 단계 수와 혼동하지 마십시오.

## 동작

- 1~14 인수를 포함하는 형식이 있지만 이는 매개변수를 임의로 건너뛴 하나의 긴 서명이 아닙니다. 정확한 구문 행을 선택하십시오. 인수는 위치적으로 전달됩니다.
- 양식 1–5는 일반 검색을 사용하고 FindItem/FindCount/결과 목록을 업데이트합니다. 6–14 형식의 경우 반환된 문자열을 직접 사용합니다. 문자 필터링은 별도의 방식으로 수행되며 이러한 공유 값 업데이트를 약속하지 않습니다.
- 짧은 형식의 경우 기본적으로 재귀 없이 전 세계의 모든 색상, 거리 FindDistance에서 검색됩니다. "my" 라인은 하위 컨테이너가 포함된 백팩의 특별한 단축형입니다.
- 6개의 인수 형식은 먼저 일치하는 문자를 찾습니다. notoriety 필터와 적합한 문자가 없으면 개체 검색이 가능합니다. 7–14 양식은 허용된 후보를 결합하고 추가 필터를 적용합니다.
- 인수를 5개에서 6개로 변경한 것이 특히 중요합니다. recursive는 notoriety가 되고 nearest는 여섯 번째 인수가 됩니다. 5 위치의 1 값은 재귀 순회가 아닌 innocent를 의미합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. FindType

클라이언트가 이미 다운로드한 아이템과 캐릭터를 검색합니다. 종류, 색상, 용기, 거리, 추가 필터로 검색할 수 있습니다. 결과는 선택한 개체의 hex 문자열 serial입니다. 빈 문자열은 일치 항목이 없음을 의미합니다. 팀 자체는 컨테이너를 열지 않고, 아이템을 집지 않으며, 발견된 대상을 공격하지 않습니다. 1–14 인수가 포함된 형식이 있지만 이는 무작위로 건너뛴 매개변수가 있는 하나의 긴 서명이 아닙니다. 정확한 구문 행을 선택하십시오. 인수는 위치적으로 전달됩니다. 양식 1–5는 일반 검색을 사용하고 FindItem/FindCount/결과 목록을 업데이트합니다. 6–14 형식의 경우 반환된 문자열을 직접 사용합니다. 문자 필터링은 별도의 방식으로 수행되며 이러한 공유 값 업데이트를 약속하지 않습니다. 짧은 형식의 경우 기본적으로 재귀 없이 전 세계, 모든 색상, 거리 FindDistance에서 검색됩니다. "my" 라인은 하위 컨테이너가 포함된 백팩의 특별한 단축형입니다. 6개의 인수 형식은 먼저 일치하는 문자를 찾습니다. notoriety 필터와 적합한 문자가 없으면 개체 검색이 가능합니다. 양식 7–14는 허용된 후보를 결합하고 추가 필터를 적용합니다. 인수 수가 5개에서 6개로 변경된 것이 특히 중요합니다. recursive가 notoriety로 대체되고 nearest가 여섯 번째 인수가 됩니다. 5 위치의 1 값은 재귀 순회가 아닌 innocent를 의미합니다.

```csharp
public string FindType(InjectionValue type)
            => FindType(ResolveType(type));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindType`.

#### 2. FindType

`FindType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string FindType(int type)
            => FindType(type, -1, -1);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindType`.

#### 3. FindType

`FindType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string FindType(InjectionValue type, InjectionValue color)
        {
            if (color.Kind == InjectionValueKind.String
                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)
                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))
            {
                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindType`.

#### 4. FindType

`FindType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `FindType`가 호출됩니다.

```csharp
return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));
            }

            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }

        private void RegisterCompactSearchApi(Metadata targetMetadata)
        {
            RegisterClassMaskApi(targetMetadata);
            // FindNotoriety(type, notoriety [, distance [, nearest [, maxZ [, color [, container]]]]])
            for (int arity = 2; arity <= 7; arity++)
            {
                int capturedArity = arity;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindType`.

#### 5. FindType

`FindType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);
        }
        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));

        public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindType`.

#### 6. FindType

`FindType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)
            => FindType(type, color, container, new InjectionValue(-1));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindType`.

#### 7. FindType

`FindType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string FindType(int type, int color, int containerId)
            => FindType(type, color, containerId, -1, false);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindType`.

#### 8. FindType

`FindType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)
        {
            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindType`.

#### 9. FindType

`FindType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `FindType`가 호출됩니다.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);
            else
                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindType`.

#### 10. FindType

`FindType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `FindType`가 호출됩니다.

```csharp
return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);
        }

        public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);

        public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindType`.

#### 11. FindType

`FindType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range, InjectionValue recursive)
            => FindType(
                ResolveType(type),
                NumberConversions.ToInt(color),
                ConvertContainer(container),
                NumberConversions.ToInt(range),
                NumberConversions.ToInt(recursive) != 0);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindType`.

#### 12. FindType

`FindType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `FindType`가 호출됩니다.

```csharp
public string FindType(int type, int color, int containerId, int range, bool recursive)
        {
            var result = bridge.FindType(type, color, containerId, range, recursive);
            if (result == 0)
                return string.Empty;

            return NumberConversions.ToHex(result);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `FindType`.

#### 13. Register

`Register` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 14. Register

`Register` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 15. Register

`Register` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 16. Register

`Register` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, string>)FindType));
            // Public Basic contract: argument 5 is notoriety and argument 6 is nearest.
            // Legacy recursive semantics stay available internally through IApiBridge.FindType
            // for Stealth compatibility calls (FindTypeEx/CountEx/etc.).
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 17. Register

`Register` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
            // notoriety/nearest search remains available in the six-argument overload.
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 5, values =>
                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4])),
                new[] { "type", "color", "container", "distance", "recursive" },
                CompactRoute("FindType", new[] { "type", "color", "container", "distance", "recursive" }, 5,
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 18. Register

`Register` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
                InjectionValueKind.String));
            metadata.Add(new NativeSubrutineDefinition("UO.FindType", 6, values =>
                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5]),
                new[] { "type", "color", "container", "distance", "notoriety", "nearest" },
                CompactRoute("CompactFindType", new[] { "type", "color", "container", "distance", "notoriety", "nearest" }, 6,
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 19. Register

`Register` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
                string[] names = { "type", "color", "container", "distance", "notoriety", "nearest", "maxZ", "mobileOnly", "itemOnly", "includeIgnored", "includeSelf", "aliveOnly", "visibleOnly", "nameMask" };
                metadata.Add(new NativeSubrutineDefinition("UO.FindType", capturedArity,
                    values => CompactFindTypeExtended(values), names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactFindTypeExtended", names, capturedArity,
                        "BRIDGE CONTRACT -> IApiBridge.GetMobiles",
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 20. FindType

`FindType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. `IgnoreTypeLists`, `SelectedIgnoreList`의 상태를 읽거나 변경합니다.

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `FindType`.

외부 명령의 결과: String: 예: "0x40001234". 아무것도 발견되지 않은 경우 - "". 빈 문자열과 비교하여 결과를 확인합니다. 발견된 개체 수 또는 해당 개체에 대한 단계 수와 혼동하지 마십시오.


## 예제

### 배낭 최상층에서 골드를 찾아 부족한 결과를 처리

```vb
# 배낭 최상층에서 골드를 찾아 부족한 결과를 처리
#
# 클라이언트가 이미 다운로드한 아이템과 캐릭터를 검색합니다. 종류, 색상, 용기, 거리, 추가 필터로 검색할 수 있습니다. 결과는 선택한 개체의 hex 문자열
# serial입니다. 빈 문자열은 일치 항목이 없음을 의미합니다. 팀 자체는 컨테이너를 열지 않고, 아이템을 집지 않으며, 발견된 대상을 공격하지 않습니다.
#
# String: 예: "0x40001234". 아무것도 발견되지 않은 경우 - "". 빈 문자열과 비교하여 결과를 확인합니다. 발견된 개체 수 또는 해당 개체에 대한 단계
# 수와 혼동하지 마십시오.

SUB Main()
    # 1: type=0x0EED - 금을 찾고 있습니다.
    # 2: color=-1 - 모든 hue.
    # 3: container="backpack" - 배낭의 직접적인 내용물만.
    # gold는 serial 문자열을 받습니다. gold="" 검사는 발견된 객체와 객체의 부재를 구분합니다. Info(gold)는 정보를 표시합니다. 금은 움직이지
    # 않습니다.

    # 1: type=0x0EED - 금을 찾고 있습니다.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold = '' THEN
        UO.Print('Gold was not found in the loaded backpack')
    ELSE
        UO.Print('Gold serial: ' + gold)
        UO.Info(gold)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 1: type=0x0EED - 금을 찾고 있습니다.
- 2: color=-1 - 모든 hue.
- 3: container="backpack" - 배낭의 직접적인 내용물만.
- gold는 serial 문자열을 받습니다. gold="" 검사는 발견된 객체와 객체의 부재를 구분합니다. Info(gold)는 정보를 표시합니다. 금은 움직이지 않습니다.

### 배낭에 가방을 싣고 항목을 재귀적으로 검색합니다.

```vb
# 배낭에 가방을 싣고 항목을 재귀적으로 검색합니다.
#
# 클라이언트가 이미 다운로드한 아이템과 캐릭터를 검색합니다. 종류, 색상, 용기, 거리, 추가 필터로 검색할 수 있습니다. 결과는 선택한 개체의 hex 문자열
# serial입니다. 빈 문자열은 일치 항목이 없음을 의미합니다. 팀 자체는 컨테이너를 열지 않고, 아이템을 집지 않으며, 발견된 대상을 공격하지 않습니다.
#
# String: 예: "0x40001234". 아무것도 발견되지 않은 경우 - "". 빈 문자열과 비교하여 결과를 확인합니다. 발견된 개체 수 또는 해당 개체에 대한 단계
# 수와 혼동하지 마십시오.

SUB Main()
    # 1: wantedType에는 graphic 0x0EED가 포함됩니다.
    # 2: -1는 컬러 필터를 제거합니다.
    # 3: "backpack"는 루트 컨테이너를 선택합니다.
    # 4: -1는 현재 FindDistance를 사용합니다.
    # 5: recursive=1는 하위 컨테이너 순회를 활성화합니다. 이것은 5개의 인수 형식입니다. 서버가 아직 보내지 않은 닫힌 가방의 내용물은 이 방식으로 로드되지
    # 않습니다.
    # AddObject는 결과를 확인한 후에만 발견된 serial를 found_gold라는 이름으로 저장합니다.

    # 1: wantedType에는 graphic 0x0EED가 포함됩니다.
    VAR wantedType = 0x0EED
    VAR recursive = 1
    VAR found = UO.FindType(wantedType, -1, 'backpack', -1, recursive)
    IF found <> '' THEN
        UO.AddObject('found_gold', found)
        UO.Print('Saved object: ' + found)
    ELSE
        UO.Print('No matching item in loaded containers')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 1: wantedType에는 graphic 0x0EED가 포함됩니다.
- 2: -1는 컬러 필터를 제거합니다.
- 3: "backpack"는 루트 컨테이너를 선택합니다.
- 4: -1는 현재 FindDistance를 사용합니다.
- 5: recursive=1는 하위 컨테이너 순회를 활성화합니다. 이것은 5개의 인수 형식입니다. 서버가 아직 보내지 않은 닫힌 가방의 내용물은 이 방식으로 로드되지 않습니다.
- AddObject는 결과를 확인한 후에만 발견된 serial를 found_gold라는 이름으로 저장합니다.

### 두 가지 평판 중 하나를 가진 가장 가까운 캐릭터 찾기

```vb
# 두 가지 평판 중 하나를 가진 가장 가까운 캐릭터 찾기
#
# 클라이언트가 이미 다운로드한 아이템과 캐릭터를 검색합니다. 종류, 색상, 용기, 거리, 추가 필터로 검색할 수 있습니다. 결과는 선택한 개체의 hex 문자열
# serial입니다. 빈 문자열은 일치 항목이 없음을 의미합니다. 팀 자체는 컨테이너를 열지 않고, 아이템을 집지 않으며, 발견된 대상을 공격하지 않습니다.
#
# String: 예: "0x40001234". 아무것도 발견되지 않은 경우 - "". 빈 문자열과 비교하여 결과를 확인합니다. 발견된 개체 수 또는 해당 개체에 대한 단계
# 수와 혼동하지 마십시오.

SUB Main()
    # 1: body=-1는 모든 body를 허용합니다.
    # 2: color=-1는 모든 색상을 허용합니다.
    # 3: "ground"는 로드된 월드 객체를 의미합니다.
    # 4: radius=10는 거리를 10개 셀로 제한합니다.
    # 5: reputation="3|6" - attackable 또는 murderer. recursive가 아닌 notoriety입니다.
    # 6: nearest=1는 가장 가까운 것을 선택하라고 요청합니다. 평판 필터는 항목을 제외합니다. 예시에서는 정보만 표시할 뿐 대상을 공격하지는 않습니다.

    # 1: body=-1는 모든 body를 허용합니다.
    VAR body = -1
    VAR radius = 10
    VAR reputation = '3|6'
    VAR nearest = 1
    VAR found = UO.FindType(body, -1, 'ground', radius, reputation, nearest)
    IF found <> '' THEN
        UO.Print('Matching mobile: ' + found)
        UO.Info(found)
    ELSE
        UO.Print('No matching mobile within the radius')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 1: body=-1는 모든 body를 허용합니다.
- 2: color=-1는 모든 색상을 허용합니다.
- 3: "ground"는 로드된 월드 객체를 의미합니다.
- 4: radius=10는 거리를 10개 셀로 제한합니다.
- 5: reputation="3|6" - attackable 또는 murderer. recursive가 아닌 notoriety입니다.
- 6: nearest=1는 가장 가까운 것을 선택하라고 요청합니다. 평판 필터는 항목을 제외합니다. 예시에서는 정보만 표시할 뿐 대상을 공격하지는 않습니다.

### 14개 매개변수 모두: 적절한 이름을 가진 살아있는 눈에 보이는 몹

```vb
# 14개 매개변수 모두: 적절한 이름을 가진 살아있는 눈에 보이는 몹
#
# 클라이언트가 이미 다운로드한 아이템과 캐릭터를 검색합니다. 종류, 색상, 용기, 거리, 추가 필터로 검색할 수 있습니다. 결과는 선택한 개체의 hex 문자열
# serial입니다. 빈 문자열은 일치 항목이 없음을 의미합니다. 팀 자체는 컨테이너를 열지 않고, 아이템을 집지 않으며, 발견된 대상을 공격하지 않습니다.
#
# String: 예: "0x40001234". 아무것도 발견되지 않은 경우 - "". 빈 문자열과 비교하여 결과를 확인합니다. 발견된 개체 수 또는 해당 개체에 대한 단계
# 수와 혼동하지 마십시오.

SUB Main()
    # 1 body=-1 및 2 hue=-1 는 유형 및 색상을 제한하지 않습니다.
    # 3 scope="ground" - 세계에서 검색합니다. 4 radius=5 - 5개 이하의 셀.
    # 5 reputation=-1는 모든 notoriety를 허용합니다. 6 nearest=1는 가장 가까운 것을 선택합니다.
    # 7 maxZ=16는 최대 16 단위의 절대 높이 차이를 허용합니다.
    # 8 mobileOnly=1는 항목을 제외합니다. 9 itemOnly=0는 몹을 금지하지 않습니다.
    # 10 includeIgnored=0는 IgnoreList의 효과를 유지합니다.
    # 11 includeSelf=0는 자신의 캐릭터를 제외합니다.
    # 12 aliveOnly=1 및 13 visibleOnly=1 눈에 보이는 후보자를 살려 둡니다.
    # 14 names="orc|troll"에는 클라이언트에 이미 알려진 이름의 하위 문자열 orc 또는 troll가 필요합니다. 모든 필터는 동시에 실행되어야 합니다.

    # 1 body=-1 및 2 hue=-1 는 유형 및 색상을 제한하지 않습니다.
    VAR body = -1
    VAR hue = -1
    VAR scope = 'ground'
    VAR radius = 5
    VAR reputation = -1
    VAR nearest = 1
    VAR maxZ = 16
    VAR mobileOnly = 1
    VAR itemOnly = 0
    VAR includeIgnored = 0
    VAR includeSelf = 0
    VAR aliveOnly = 1
    VAR visibleOnly = 1
    VAR names = 'orc|troll'
    VAR found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names)
    IF found = '' THEN
        UO.Print('No loaded mobile satisfies every filter')
    ELSE
        UO.Print('Selected serial: ' + found)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 1 body=-1 및 2 hue=-1 는 유형 및 색상을 제한하지 않습니다.
- 3 scope="ground" - 세계에서 검색합니다. 4 radius=5 - 5개 이하의 셀.
- 5 reputation=-1는 모든 notoriety를 허용합니다. 6 nearest=1는 가장 가까운 것을 선택합니다.
- 7 maxZ=16는 최대 16 단위의 절대 높이 차이를 허용합니다.
- 8 mobileOnly=1는 항목을 제외합니다. 9 itemOnly=0는 몹을 금지하지 않습니다.
- 10 includeIgnored=0는 IgnoreList의 효과를 유지합니다.
- 11 includeSelf=0는 자신의 캐릭터를 제외합니다.
- 12 aliveOnly=1 및 13 visibleOnly=1 눈에 보이는 후보자를 살려 둡니다.
- 14 names="orc|troll"에는 클라이언트에 이미 알려진 이름의 하위 문자열 orc 또는 troll가 필요합니다. 모든 필터는 동시에 실행되어야 합니다.

### 배낭 검색의 약식

```vb
# 배낭 검색의 약식
#
# 클라이언트가 이미 다운로드한 아이템과 캐릭터를 검색합니다. 종류, 색상, 용기, 거리, 추가 필터로 검색할 수 있습니다. 결과는 선택한 개체의 hex 문자열
# serial입니다. 빈 문자열은 일치 항목이 없음을 의미합니다. 팀 자체는 컨테이너를 열지 않고, 아이템을 집지 않으며, 발견된 대상을 공격하지 않습니다.
#
# String: 예: "0x40001234". 아무것도 발견되지 않은 경우 - "". 빈 문자열과 비교하여 결과를 확인합니다. 발견된 개체 수 또는 해당 개체에 대한 단계
# 수와 혼동하지 마십시오.

SUB Main()
    # 1 wantedType=0x0EED - 금.
    # 2 "my"는 2인수 형식의 특수 문자열입니다. 배낭을 선택하고 재귀 및 모든 색상을 활성화합니다. 여기서 두 번째 인수는 hue가 아닙니다.
    # 최상위 수준의 경우 "my" 대신 "backpack"를 전달합니다. 세계를 위해 - "ground". 반대로 두 번째 위치의 숫자는 컬러 필터가 됩니다.

    # 1 wantedType=0x0EED - 금.
    VAR wantedType = 0x0EED
    VAR found = UO.FindType(wantedType, 'my')
    IF found <> '' THEN
        UO.Print('Found in backpack or a loaded subcontainer: ' + found)
    ELSE
        UO.Print('Nothing found')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 1 wantedType=0x0EED - 금.
- 2 "my"는 2인수 형식의 특수 문자열입니다. 배낭을 선택하고 재귀 및 모든 색상을 활성화합니다. 여기서 두 번째 인수는 hue가 아닙니다.
- 최상위 수준의 경우 "my" 대신 "backpack"를 전달합니다. 세계를 위해 - "ground". 반대로 두 번째 위치의 숫자는 컬러 필터가 됩니다.

---

[ru](API-UO-FindType) · [en](API-UO-FindType-en) · [uk](API-UO-FindType-uk) · [de](API-UO-FindType-de) · [fr](API-UO-FindType-fr) · [it](API-UO-FindType-it) · [es](API-UO-FindType-es) · [zh-tw](API-UO-FindType-zh-tw) · [ja](API-UO-FindType-ja) · [ko](API-UO-FindType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
