# UO.Set

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

세 가지 legacy 설정 중 하나를 변경합니다.

## 정확한 구문

```text
UO.Set(name:String, value:Integer) -> Unit
UO.Set(name:String, valueStr:String) -> Unit
```

## 매개변수

- `name` — 대소문자를 구분하지 않는 문자열: "finddistance", "grabdelay" 또는 "equipfordress". 알 수 없는 이름은 자동으로 무시됩니다.
- `value` — Integer 또는 decimal/0x-텍스트. 문자열 형식 TryStr2Int의 경우; 잘못된 텍스트는 오류가 아닌 0가 됩니다.
- `valueStr` — Integer 또는 decimal/0x-텍스트. 문자열 형식 TryStr2Int의 경우; 잘못된 텍스트는 오류가 아닌 0가 됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- finddistance는 bridge.SetFindDistance를 호출하고, grabdelay는 bridge.SetGrabDelay를 호출하고, equipfordress는 state.UseEquipForDress를 할당합니다. 이는 세 가지 개별 설정입니다. 보편적인 setter 임의 속성은 없습니다.
- 문자열 값은 먼저 TryStr2Int에서 fallback=0로 변환됩니다. 따라서 오타로 인해 인식된 설정에 0가 기록될 수 있습니다. Set 자신은 물건을 찾지 않으며 옷을 갈아입지도 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. Set

세 가지 legacy 설정 중 하나를 변경합니다.

finddistance는 bridge.SetFindDistance를 호출하고, grabdelay는 bridge.SetGrabDelay를 호출하고, equipfordress는 state.UseEquipForDress를 할당합니다. 이는 세 가지 개별 설정입니다. 보편적인 setter 임의 속성은 없습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Set`.

#### 2. SetFindDistance

finddistance는 bridge.SetFindDistance를 호출하고, grabdelay는 bridge.SetGrabDelay를 호출하고, equipfordress는 state.UseEquipForDress를 할당합니다. 이는 세 가지 개별 설정입니다. 보편적인 setter 임의 속성은 없습니다.

문자열 값은 먼저 TryStr2Int에서 fallback=0로 변환됩니다. 따라서 오타로 인해 인식된 설정에 0가 기록될 수 있습니다. Set 자신은 물건을 찾지 않으며 옷을 갈아입지도 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetFindDistance`.

#### 3. SetGrabDelay

문자열 값은 먼저 TryStr2Int에서 fallback=0로 변환됩니다. 따라서 오타로 인해 인식된 설정에 0가 기록될 수 있습니다. Set 자신은 물건을 찾지 않으며 옷을 갈아입지도 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetGrabDelay`.

문자열 값은 먼저 TryStr2Int에서 fallback=0로 변환됩니다. 따라서 오타로 인해 인식된 설정에 0가 기록될 수 있습니다. Set 자신은 물건을 찾지 않으며 옷을 갈아입지도 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 세 가지 legacy 설정 중 하나를 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 세 가지 legacy 설정 중 하나를 변경합니다.

    # 세 가지 legacy 설정 중 하나를 변경합니다.
    UO.Set("finddistance", 10)
End Sub
```

**매개변수 및 실행 설명:**

- 세 가지 legacy 설정 중 하나를 변경합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 세 가지 legacy 설정 중 하나를 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # finddistance는 bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress를 호출합니다.
    # state.UseEquipForDress를 할당합니다. 이는 세 가지 개별 설정입니다. 범용 setter
    # 임의의 속성이 없습니다.

    # finddistance는 bridge.SetFindDistance를 호출하고, grabdelay는 bridge.SetGrabDelay를 호출하고, equipfordress는 state.UseEquipForDress를 할당합니다. 이는 세 가지 개별 설정입니다. 보편적인 setter 임의 속성은 없습니다.
    UO.Set("grabdelay", "250")
End Sub
```

**매개변수 및 실행 설명:**

- finddistance는 bridge.SetFindDistance를 호출하고, grabdelay는 bridge.SetGrabDelay를 호출하고, equipfordress는 state.UseEquipForDress를 할당합니다. 이는 세 가지 개별 설정입니다. 보편적인 setter 임의 속성은 없습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 세 가지 legacy 설정 중 하나를 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 문자열 값은 먼저 TryStr2Int에서 fallback=0로 변환됩니다. 따라서 오타가 발생할 수 있습니다.
    # 인식된 설정에 0를 씁니다. Set 자신은 물건을 찾지 않으며 옷을 갈아입지도 않습니다.

    # 문자열 값은 먼저 TryStr2Int에서 fallback=0로 변환됩니다. 따라서 오타로 인해 인식된 설정에 0가 기록될 수 있습니다. Set 자신은 물건을 찾지 않으며 옷을 갈아입지도 않습니다.
    UO.Set("equipfordress", 1)
    UO.Print(UO.FindDistance())
End Sub
```

**매개변수 및 실행 설명:**

- 문자열 값은 먼저 TryStr2Int에서 fallback=0로 변환됩니다. 따라서 오타로 인해 인식된 설정에 0가 기록될 수 있습니다. Set 자신은 물건을 찾지 않으며 옷을 갈아입지도 않습니다.

---

[ru](API-UO-Set) · [en](API-UO-Set-en) · [uk](API-UO-Set-uk) · [de](API-UO-Set-de) · [fr](API-UO-Set-fr) · [it](API-UO-Set-it) · [es](API-UO-Set-es) · [zh-tw](API-UO-Set-zh-tw) · [ja](API-UO-Set-ja) · [ko](API-UO-Set-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
