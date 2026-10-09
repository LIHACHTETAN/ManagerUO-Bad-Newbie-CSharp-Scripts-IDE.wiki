# UO.GetLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

해당 아이템의 실제 장비 레이어를 읽어 레이어명 Basic로 변환합니다.

## 정확한 구문

```text
UO.GetLayer() -> String
UO.GetLayer(id:Any) -> String
```

## 매개변수

- `id` — 특정 개체의 Serial 또는 "self", "backpack", "lasttarget" 또는 저장된 이름 AddObject와 같은 확인 가능한 별칭입니다. Graphic/type는 여기에서 전송되지 않습니다. 인수 없는 형식은 self를 사용합니다.

## 반환값

String는 "Rhand", "Lhand", "Hat", "Bpack" 또는 "Mount"와 같은 레이어의 이름입니다. 레이어 번호의 첫 번째 표준 이름이 반환되므로 Helmet는 "Hat"로 출력되고 Backpack는 "Bpack"로 출력됩니다. 레이어 0, 알 수 없는 항목 또는 self는 "Invalid"를 제공합니다. 0이 아닌 알 수 없는 숫자는 "0xNN" 형식으로 지정됩니다. 이것은 serial도 아니고, graphic도 아니고, Z 높이도 아닙니다.

## 동작

- 이 명령은 클라이언트의 로컬 데이터를 읽습니다. target를 보내지 않으며 서버의 개체를 변경하지 않습니다.
- 0라는 숫자는 유효한 데이터 값일 수 있습니다. 해당 속성 값뿐만 아니라 Exists(serial)로 개체가 없는지 확인합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetLayer

해당 아이템의 실제 장비 레이어를 읽어 레이어명 Basic로 변환합니다. 이 명령은 클라이언트의 로컬 데이터를 읽습니다. target를 보내지 않으며 서버의 개체를 변경하지 않습니다. 숫자 0는 유효한 데이터 값일 수 있습니다. 속성 값뿐만 아니라 Exists(serial)로 객체가 없는지 확인합니다.

```csharp
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetLayer`.

#### 2. GetLayer

`GetLayer` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetLayer`가 호출됩니다.

```csharp
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetLayer`.

#### 3. GetLayer

`GetLayer` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetLayer`.

외부 명령 요약: String는 "Rhand", "Lhand", "Hat", "Bpack" 또는 "Mount"와 같은 레이어의 이름입니다. 레이어 번호의 첫 번째 표준 이름이 반환되므로 Helmet는 "Hat"로 출력되고 Backpack는 "Bpack"로 출력됩니다. 레이어 0, 알 수 없는 항목 또는 self는 "Invalid"를 제공합니다. 0이 아닌 알 수 없는 숫자는 "0xNN" 형식으로 지정됩니다. 이것은 serial도 아니고, graphic도 아니고, Z 높이도 아닙니다.


## 예제

### 오른손에 있는 물체의 레이어를 결정합니다.

```vb
# 오른손에 있는 물체의 레이어를 결정합니다.
#
# 해당 아이템의 실제 장비 레이어를 읽어 레이어명 Basic로 변환합니다.
#
# String는 "Rhand", "Lhand", "Hat", "Bpack" 또는 "Mount"와 같은 레이어의 이름입니다. 레이어 번호의 첫 번째 표준 이름이 반환되므로
# Helmet는 "Hat"로 출력되고 Backpack는 "Bpack"로 출력됩니다. 레이어 0, 알 수 없는 항목 또는 self는 "Invalid"를 제공합니다. 0이
# 아닌 알 수 없는 숫자는 "0xNN" 형식으로 지정됩니다. 이것은 serial도 아니고, graphic도 아니고, Z 높이도 아닙니다.

SUB Main()
    # ObjAtLayer("Rhand")는 오른쪽에 있는 항목을 선택합니다. 0는 빈 슬롯을 의미합니다.
    # GetLayer는 발견된 항목의 serial를 수신하고 "Rhand" 문자열을 반환합니다.

    # ObjAtLayer("Rhand")는 오른쪽에 있는 항목을 선택합니다. 0는 빈 슬롯을 의미합니다.
    VAR item = UO.ObjAtLayer('Rhand')
    IF item <> 0 THEN
        VAR layer = UO.GetLayer(item)
        UO.Print(layer)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- ObjAtLayer("Rhand")는 오른쪽에 있는 항목을 선택합니다. 0는 빈 슬롯을 의미합니다.
- GetLayer는 발견된 항목의 serial를 수신하고 "Rhand" 문자열을 반환합니다.

### 배낭 레이어 이름 확인

```vb
# 배낭 레이어 이름 확인
#
# 해당 아이템의 실제 장비 레이어를 읽어 레이어명 Basic로 변환합니다.
#
# String는 "Rhand", "Lhand", "Hat", "Bpack" 또는 "Mount"와 같은 레이어의 이름입니다. 레이어 번호의 첫 번째 표준 이름이 반환되므로
# Helmet는 "Hat"로 출력되고 Backpack는 "Bpack"로 출력됩니다. 레이어 0, 알 수 없는 항목 또는 self는 "Invalid"를 제공합니다. 0이
# 아닌 알 수 없는 숫자는 "0xNN" 형식으로 지정됩니다. 이것은 serial도 아니고, graphic도 아니고, Z 높이도 아닙니다.

SUB Main()
    # id="backpack" — 현재 캐릭터 배낭의 serial입니다.
    # 별칭 Backpack가 아닌 정식 이름 Bpack가 확인됩니다.

    # id="backpack" — 현재 캐릭터 배낭의 serial입니다.
    VAR layer = UO.GetLayer('backpack')
    IF layer = 'Bpack' THEN
        UO.Print('Player backpack layer')
    ELSE
        UO.Print('Layer: ' + layer)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- id="backpack" — 현재 캐릭터 배낭의 serial입니다.
- 별칭 Backpack가 아닌 정식 이름 Bpack가 확인됩니다.

### 장비 부족 처리

```vb
# 장비 부족 처리
#
# 해당 아이템의 실제 장비 레이어를 읽어 레이어명 Basic로 변환합니다.
#
# String는 "Rhand", "Lhand", "Hat", "Bpack" 또는 "Mount"와 같은 레이어의 이름입니다. 레이어 번호의 첫 번째 표준 이름이 반환되므로
# Helmet는 "Hat"로 출력되고 Backpack는 "Bpack"로 출력됩니다. 레이어 0, 알 수 없는 항목 또는 self는 "Invalid"를 제공합니다. 0이
# 아닌 알 수 없는 숫자는 "0xNN" 형식으로 지정됩니다. 이것은 serial도 아니고, graphic도 아니고, Z 높이도 아닙니다.

SUB Main()
    # lastobject는 유효한 항목 별칭이어야 합니다.
    # Invalid는 제로 레이어를 의미합니다. 이것 자체만으로는 아이템이 분실되었음을 증명할 수 없습니다. 가방에 있는 아이템도 장착되어 있지 않습니다.

    # lastobject는 유효한 항목 별칭이어야 합니다.
    VAR layer = UO.GetLayer('lastobject')
    IF layer = 'Invalid' THEN
        UO.Print('No equipment layer')
    ELSE
        UO.Print('Equipment layer: ' + layer)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- lastobject는 유효한 항목 별칭이어야 합니다.
- Invalid는 제로 레이어를 의미합니다. 이것 자체만으로는 아이템이 분실되었음을 증명할 수 없습니다. 가방에 있는 아이템도 장착되어 있지 않습니다.

---

[ru](API-UO-GetLayer) · [en](API-UO-GetLayer-en) · [uk](API-UO-GetLayer-uk) · [de](API-UO-GetLayer-de) · [fr](API-UO-GetLayer-fr) · [it](API-UO-GetLayer-it) · [es](API-UO-GetLayer-es) · [zh-tw](API-UO-GetLayer-zh-tw) · [ja](API-UO-GetLayer-ja) · [ko](API-UO-GetLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
