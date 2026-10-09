# UO.GetNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트 모델에서 캐릭터의 평판을 읽습니다.

## 정확한 구문

```text
UO.GetNotoriety() -> Integer
UO.GetNotoriety(ObjID:Any) -> Any
UO.GetNotoriety(id:Integer) -> Integer
UO.GetNotoriety(id:String) -> Integer
```

## 매개변수

- `id` — 지정된 단일 매개변수 형식(serial 숫자/hex 문자열, "self", "lasttarget" 또는 이름 AddObject)에서만 사용되는 선택적 개체입니다. 이것은 graphic/type가 아닙니다. 논쟁이 없으면 자신의 성격이 읽혀집니다. 다른 객체를 읽기 전에 UO.Exists를 확인하세요. 알 수 없는 이름은 범위를 열지 않습니다.
- `ObjID` — 지정된 단일 매개변수 형식(serial 숫자/hex 문자열, "self", "lasttarget" 또는 이름 AddObject)에서만 사용되는 선택적 개체입니다. 이것은 graphic/type가 아닙니다. 논쟁이 없으면 자신의 성격이 읽혀집니다. 다른 객체를 읽기 전에 UO.Exists를 확인하세요. 알 수 없는 이름은 범위를 열지 않습니다.

## 반환값

Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. 이는 hue, karma 또는 fame가 아닌 상태 코드입니다. 알 수 없는 mobile는 0를 제공합니다.

## 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 status를 열지 않으며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- 이는 읽기 기능입니다. 결과를 변수에 할당하면 스냅샷이 저장됩니다. 캐릭터의 특성은 바뀌지 않습니다. 이름은 대소문자를 구분하지 않습니다. 필요한 수의 인수와 함께 표시된 형식을 정확하게 사용하십시오.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. RegisterCharacterGetterAliases

클라이언트 모델에서 캐릭터의 평판을 읽습니다. 이미 수신된 로컬 데이터를 읽습니다. 요청은 status를 열지 않으며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다. 이는 읽기 기능입니다. 결과를 변수에 할당하면 스냅샷이 저장됩니다. 캐릭터의 특성은 바뀌지 않습니다. 이름은 대소문자를 구분하지 않습니다. 필요한 수의 인수와 함께 표시된 형식을 정확하게 사용하십시오.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddInteger(() => bridge.GetNotoriety(bridge.Self), "Notoriety", "GetNotoriety");
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `RegisterCharacterGetterAliases`.

#### 2. GetNotoriety

`GetNotoriety` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetNotoriety`.

#### 3. GetNotoriety

`GetNotoriety` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetNotoriety`가 호출됩니다.

```csharp
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetNotoriety`.

#### 4. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetNotoriety`가 호출됩니다.

```csharp
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 5. GetNotoriety

`GetNotoriety` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetNotoriety`.

외부 명령의 결과: Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. 이는 hue, karma 또는 fame가 아닌 상태 코드입니다. 알 수 없는 mobile는 0를 제공합니다.


## 예제

### 캐릭터의 현재 값을 표시합니다.

```vb
# 캐릭터의 현재 값을 표시합니다.
#
# 클라이언트 모델에서 캐릭터의 평판을 읽습니다.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. 이는 hue, karma 또는 fame가 아닌 상태 코드입니다. 알 수 없는 mobile는 0를 제공합니다.

SUB Main()
    # 인수가 없는 호출은 self를 참조합니다. 캐릭터의 평판은 value에 저장됩니다.
    # STR는 출력할 숫자를 변환하고 결과의 의미를 변경하지 않습니다.

    # 인수가 없는 호출은 self를 참조합니다. 캐릭터의 평판은 value에 저장됩니다.
    VAR value = UO.GetNotoriety()
    UO.Print('GetNotoriety: ' + STR(value))
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없는 호출은 self를 참조합니다. 캐릭터의 평판은 value에 저장됩니다.
- STR는 출력할 숫자를 변환하고 결과의 의미를 변경하지 않습니다.

### 애플리케이션 검증에 가치 사용

```vb
# 애플리케이션 검증에 가치 사용
#
# 클라이언트 모델에서 캐릭터의 평판을 읽습니다.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. 이는 hue, karma 또는 fame가 아닌 상태 코드입니다. 알 수 없는 mobile는 0를 제공합니다.

SUB Main()
    # 인수 없이 값을 한 번 읽습니다. 캐릭터의 평판은 표시된 계산이나 조건에 사용됩니다.
    # 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

    # 인수 없이 값을 한 번 읽습니다. 캐릭터의 평판은 표시된 계산이나 조건에 사용됩니다.
    VAR value = UO.GetNotoriety()
    IF value = 3 OR value = 4 THEN
        UO.Print('Gray or criminal notoriety')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 인수 없이 값을 한 번 읽습니다. 캐릭터의 평판은 표시된 계산이나 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

### 선택한 객체의 속성 읽기

```vb
# 선택한 객체의 속성 읽기
#
# 클라이언트 모델에서 캐릭터의 평판을 읽습니다.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. 이는 hue, karma 또는 fame가 아닌 상태 코드입니다. 알 수 없는 mobile는 0를 제공합니다.

SUB Main()
    # 단일 인수는 lasttarget 개체를 선택합니다. 해당 serial는 클라이언트에 알려져야 합니다. Graphic/type는 여기에서 전송되지 않습니다.
    # Exists가 양수인 경우에도 다른 개체의 데이터를 알 수 없습니다. 가방 속 아이템의 좌표는 월드 포인트가 아닌 컨테이너의 위치를 ​​구합니다.

    # 단일 인수는 lasttarget 개체를 선택합니다. 해당 serial는 클라이언트에 알려져야 합니다. Graphic/type는 여기에서 전송되지 않습니다.
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetNotoriety('lasttarget')
        UO.Print('Selected value: ' + STR(targetValue))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 단일 인수는 lasttarget 개체를 선택합니다. 해당 serial는 클라이언트에 알려져야 합니다. Graphic/type는 여기에서 전송되지 않습니다.
- Exists가 양수인 경우에도 다른 개체의 데이터를 알 수 없습니다. 가방 속 아이템의 좌표는 월드 포인트가 아닌 컨테이너의 위치를 ​​구합니다.

---

[ru](API-UO-GetNotoriety) · [en](API-UO-GetNotoriety-en) · [uk](API-UO-GetNotoriety-uk) · [de](API-UO-GetNotoriety-de) · [fr](API-UO-GetNotoriety-fr) · [it](API-UO-GetNotoriety-it) · [es](API-UO-GetNotoriety-es) · [zh-tw](API-UO-GetNotoriety-zh-tw) · [ja](API-UO-GetNotoriety-ja) · [ko](API-UO-GetNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
