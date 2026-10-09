# UO.Dump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트에 알려진 개체의 진단 스냅샷을 인쇄합니다.

## 정확한 구문

```text
UO.Dump() -> Unit
UO.Dump(object:Any) -> Unit
```

## 매개변수

- `object` — 선택적 serial/링크. 인수가 없으면 bridge.LastTarget가 사용됩니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 메시지에는 serial가 0xXXXXXXXX, 이름, graphic/type, hue 및 X/Y/Z로 포함되어 있습니다. 필드는 로컬 모델에서 읽혀집니다. 누락된 객체는 빈 이름과 null 필드를 제공합니다. 이 명령은 새로운 server properties를 요청하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

클라이언트에 알려진 개체의 진단 스냅샷을 인쇄합니다. 이 단계에서는 `GetName`, `GetGraphics`, `GetColor`, `GetX`, `GetY`, `GetZ`가 호출됩니다. 메시지에는 serial가 0xXXXXXXXX, 이름, graphic/type, hue 및 X/Y/Z로 포함되어 있습니다. 필드는 로컬 모델에서 읽혀집니다. 누락된 객체는 빈 이름과 null 필드를 제공합니다. 이 명령은 새로운 server properties를 요청하지 않습니다.

```csharp
case "dump":
                {
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");
                    break;
                }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. GetName

`GetName` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetName`.

#### 3. GetGraphics

`GetGraphics` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGraphics`.

#### 4. GetColor

`GetColor` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetColor`.

#### 5. GetX

`GetX` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetX`.

#### 6. GetY

`GetY` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetY`.

#### 7. GetZ

`GetZ` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetZ`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 마지막 대상의 스냅샷

```vb
# 마지막 대상의 스냅샷
#
# 클라이언트에 알려진 개체의 진단 스냅샷을 인쇄합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 누락된 인수는 LastTarget를 의미합니다.

    # 누락된 인수는 LastTarget를 의미합니다.
    UO.Dump()
END SUB
```

**매개변수 및 실행 설명:**

- 누락된 인수는 LastTarget를 의미합니다.

### 셀프샷

```vb
# 셀프샷
#
# 클라이언트에 알려진 개체의 진단 스냅샷을 인쇄합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 모든 필드는 자신의 캐릭터에 따라 다릅니다.

    # 모든 필드는 자신의 캐릭터에 따라 다릅니다.
    UO.Dump('self')
END SUB
```

**매개변수 및 실행 설명:**

- 모든 필드는 자신의 캐릭터에 따라 다릅니다.

### 검증된 객체의 스냅샷

```vb
# 검증된 객체의 스냅샷
#
# 클라이언트에 알려진 개체의 진단 스냅샷을 인쇄합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # Exists 검사는 필드가 0인 객체에서 누락된 모델을 분리합니다.

    # Exists 검사는 필드가 0인 객체에서 누락된 모델을 분리합니다.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        UO.Dump(id)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Exists 검사는 필드가 0인 객체에서 누락된 모델을 분리합니다.

---

[ru](API-UO-Dump) · [en](API-UO-Dump-en) · [uk](API-UO-Dump-uk) · [de](API-UO-Dump-de) · [fr](API-UO-Dump-fr) · [it](API-UO-Dump-it) · [es](API-UO-Dump-es) · [zh-tw](API-UO-Dump-zh-tw) · [ja](API-UO-Dump-ja) · [ko](API-UO-Dump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
