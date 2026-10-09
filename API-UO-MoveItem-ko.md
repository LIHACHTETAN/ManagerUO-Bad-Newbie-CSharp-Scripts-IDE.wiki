# UO.MoveItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

serial를 따라 하나의 특정 아이템/스택을 전송합니다. 캡처하여 컨테이너나 땅에 떨어뜨립니다.

## 정확한 구문

```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

## 매개변수

- `id` — 특정 항목/문자의 Serial: 숫자, hex/십진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type가 아닙니다. 개체를 로드해야 합니다. 진행하기 전에 Exists를 확인하시기 바랍니다.
- `item` — 특정 항목/문자의 Serial: 숫자, hex/십진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type가 아닙니다. 개체를 로드해야 합니다. 진행하기 전에 Exists를 확인하시기 바랍니다.
- `amount` — 하나의 스택 안에 있는 단위 수입니다. 0 또는 음수 값은 전체 스택을 의미합니다. 긍정적인 것은 사용 가능한 수량에 의해 제한됩니다. MassMove를 제한하는 것은 스택 수가 아닙니다. 기본 0.
- `targetContainer` — Serial 컨테이너 또는 세트 이름 AddObject; backpack/self/my 배낭 receiving/catchbag - SetCatchBag를 선택하고 배낭은 없습니다. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus는 올바른 컨테이너로 확인될 때 유효합니다. ground 또는 0는 토지를 명확하게 선택합니다. -1는 이전 백팩 셀렉터입니다. 알 수 없거나 지정되지 않은 이름으로 인해 항목이 캡처되기 전에 오류가 발생합니다. 목적지 인수가 없으면 배낭이 사용됩니다.
- `container` — Serial 컨테이너 또는 세트 이름 AddObject; backpack/self/my 배낭 receiving/catchbag - SetCatchBag를 선택하고 배낭은 없습니다. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus는 올바른 컨테이너로 확인될 때 유효합니다. ground 또는 0는 토지를 명확하게 선택합니다. -1는 이전 백팩 셀렉터입니다. 알 수 없거나 지정되지 않은 이름으로 인해 항목이 캡처되기 전에 오류가 발생합니다. 목적지 인수가 없으면 배낭이 사용됩니다.
- `x` — 컨테이너 사용 - 검프의 X, 기본적으로 65535(자동). 지상 - 월드 X, 기본 캐릭터 X.
- `y` — 검프 또는 세계 Y의 Y; 컨테이너의 경우 기본 65535, 토지의 경우 Y 문자입니다.
- `z` — 기본적으로 컨테이너의 높이는 0이고 지면에 있는 캐릭터의 Z입니다.
- `timeout` — 일곱 번째 인수: 최대 대기 시간(ms), 기본값 1000; 음수 값은 0와 같습니다. 8번째 waitConfirmation=true에만 사용됩니다.
- `waitConfirmation` — 여덟 번째 인수: true/1에는 세계에서 관찰된 변화에 대한 기대가 포함됩니다. false/0(기본값)는 요청 전송 결과를 반환합니다.

## 반환값

Integer 1 - 클라이언트가 캡처 및 재설정 요청을 수락했습니다. 0 - 요청을 완료할 수 없습니다. waitConfirmation=true인 경우 장치에는 컨테이너/좌표의 관찰 가능한 변경 또는 원래 스택의 감소가 추가로 필요합니다. 이는 새로운 스택의 serial도 아니고 전송된 items의 개수도 아닙니다. 서버 운영을 거부할 수 있습니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 1부터 8까지의 모든 인수 길이가 지원됩니다. x가 지정되면 y/z를 생략할 수 있습니다. 이에 대해서는 설명된 기본값이 적용됩니다.
- 알려진 대상 이름은 캡처 전에 확인됩니다. 토지 사용 ground/0의 경우 명시적으로; 이름에 오타가 있어도 해당 항목을 바닥에 던져서는 안 됩니다.
- 아이템은 상자, 가방 또는 배낭에 있을 수 있습니다. ground는 원래 컨테이너에 관계없이 지상에 목적지를 설정합니다. 첫 번째 인수는 상자나 type가 아닌 항목 자체의 serial를 지정합니다. 팀은 태클 자체를 수행합니다. 먼저 마우스로 항목을 잡을 필요가 없습니다.
- DropCheckCoord가 활성화되면 두 셀을 넘어 지상으로의 투기가 거부됩니다. 서버는 추가로 공간 가용성을 확인합니다. X/Y - 검프 픽셀이 아닌 셀을 매핑합니다. Z — 음수를 포함한 선택한 표면의 높이입니다. 컨테이너의 경우 X/Y는 여전히 검프 내부의 장소를 의미합니다.
- 확인을 기다리는 것은 클라이언트 세계의 상태를 사용합니다. 부분 스택의 경우 수량 감소, 전체의 경우 컨테이너, 지상의 경우 또 다른 X/Y/Z. 컨테이너 내부에서 검프의 정확한 위치는 이러한 예상으로 확인되지 않습니다. 스택이 사라지거나 병합되면 확인이 복잡해질 수 있습니다.
- 이는 transaction ID 개인의 확인이 아닙니다. 항목이 이미 동일한 컨테이너에 있는 경우 컨테이너를 일치한다고 해서 Gump 내에서 새로운 이동이 증명되지는 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. MoveItem

serial를 따라 하나의 특정 아이템/스택을 전송합니다. 캡처하여 컨테이너나 땅에 떨어뜨립니다.

등록된 양식:
```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```

1부터 8까지의 모든 인수 길이가 지원됩니다. x가 지정되면 y/z를 생략할 수 있습니다. 이에 대해서는 설명된 기본값이 적용됩니다.

테스트된 조각 C#:
```csharp
public int MoveItem(InjectionValue id)
            => CompactMoveItem(new[] { id });
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `MoveItem`.

#### 2. MoveItem

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

알려진 대상 이름은 캡처 전에 확인됩니다. 토지 사용 ground/0의 경우 명시적으로; 이름에 오타가 있어도 해당 항목을 바닥에 던져서는 안 됩니다.

테스트된 조각 C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount)
            => CompactMoveItem(new[] { id, amount });
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `MoveItem`.

#### 3. MoveItem

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

아이템은 상자, 가방 또는 배낭에 있을 수 있습니다. ground는 원래 컨테이너에 관계없이 지상에 목적지를 설정합니다. 첫 번째 인수는 상자나 type가 아닌 항목 자체의 serial를 지정합니다. 팀은 태클 자체를 수행합니다. 먼저 마우스로 항목을 잡을 필요가 없습니다.

테스트된 조각 C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)
            => CompactMoveItem(new[] { id, amount, targetContainer });
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `MoveItem`.

#### 4. MoveItem

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

DropCheckCoord가 켜지면 두 셀을 초과하는 땅에 대한 투기가 거부됩니다. 서버는 추가로 공간 가용성을 확인합니다. X/Y - 검프 픽셀이 아닌 셀을 매핑합니다. Z — 음수를 포함한 선택한 표면의 높이입니다. 컨테이너의 경우 X/Y는 여전히 검프 내부의 장소를 의미합니다.

테스트된 조각 C#:
```csharp
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)
            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `MoveItem`.

#### 5. Register

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

확인을 기다리는 것은 클라이언트 세계의 상태를 사용합니다. 부분 스택의 경우 수량 감소, 전체의 경우 컨테이너, 지상의 경우 또 다른 X/Y/Z. 컨테이너 내부에서 검프의 정확한 위치는 이러한 예상으로 확인되지 않습니다. 스택이 사라지거나 병합되면 확인이 복잡해질 수 있습니다.

테스트된 조각 C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 6. Register

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이는 transaction ID 개인의 확인이 아닙니다. 항목이 이미 동일한 컨테이너에 있는 경우 컨테이너를 일치한다고 해서 Gump 내에서 새로운 이동이 증명되지는 않습니다.

테스트된 조각 C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 7. Register

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이는 transaction ID 개인의 확인이 아닙니다. 항목이 이미 동일한 컨테이너에 있는 경우 컨테이너를 일치한다고 해서 Gump 내에서 새로운 이동이 증명되지는 않습니다.

테스트된 조각 C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 8. Register

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이는 transaction ID 개인의 확인이 아닙니다. 항목이 이미 동일한 컨테이너에 있는 경우 컨테이너를 일치한다고 해서 Gump 내에서 새로운 이동이 증명되지는 않습니다.

테스트된 조각 C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", (Func<InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, InjectionValue, int>)MoveItem));
            // Fill the optional coordinate chain and provide an observable acknowledgement mode:
            // MoveItem(item,amount,container,x[,y[,z[,timeout[,waitConfirmation]]]])
            foreach (int arity in new[] { 4, 5, 7, 8 })
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 9. Register

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이는 transaction ID 개인의 확인이 아닙니다. 항목이 이미 동일한 컨테이너에 있는 경우 컨테이너를 일치한다고 해서 Gump 내에서 새로운 이동이 증명되지는 않습니다.

테스트된 조각 C#:
```csharp
                string[] names = { "item", "amount", "container", "x", "y", "z", "timeout", "waitConfirmation" };
                metadata.Add(new NativeSubrutineDefinition("UO.MoveItem", capturedArity,
                    values => new InjectionValue(CompactMoveItem(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactMoveItem", names, capturedArity,
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

Integer 1 - 클라이언트가 캡처 및 재설정 요청을 수락했습니다. 0 - 요청을 완료할 수 없습니다. waitConfirmation=true인 경우 장치에는 컨테이너/좌표의 관찰 가능한 변경 또는 원래 스택의 감소가 추가로 필요합니다. 이는 새로운 스택의 serial도 아니고 전송된 items의 개수도 아닙니다. 서버 운영을 거부할 수 있습니다.


## 예제

### 배낭의 전체 항목

```vb
# 배낭의 전체 항목
#
# serial를 따라 하나의 특정 아이템/스택을 전송합니다. 캡처하여 컨테이너나 땅에 떨어뜨립니다.
#
# Integer 1 - 클라이언트가 캡처 및 재설정 요청을 수락했습니다. 0 - 요청을 완료할 수 없습니다. 언제
# waitConfirmation=true 장치에는 추가로 관찰 가능한 변경이 필요합니다.
# 컨테이너/좌표 또는 원본 스택을 줄입니다. 이것은 새로운 스택의 serial도 아니고 숫자도 아닙니다.
# items를 전송했습니다. 서버 운영을 거부할 수 있습니다.

SUB Main()
    # loot - 이름 AddObject; amount는 없으며 0와 동일합니다. 목적은 배낭입니다.
    # 특정 유형의 모든 항목이 아닌 하나의 항목/스택이 전송됩니다.

    VAR ok = UO.MoveItem('loot')
    UO.Print('Move request: ' + STR(ok))
END SUB
```

**매개변수 및 실행 설명:**

- loot - 이름 AddObject; amount는 없으며 0와 동일합니다. 목적은 배낭입니다.
- 특정 유형의 모든 항목이 아닌 하나의 항목/스택이 전송됩니다.

### 특정 가슴 위치에 대한 스택의 일부

```vb
# 특정 가슴 위치에 대한 스택의 일부
#
# serial를 따라 하나의 특정 아이템/스택을 전송합니다. 캡처하여 컨테이너나 땅에 떨어뜨립니다.
#
# Integer 1 - 클라이언트가 캡처 및 재설정 요청을 수락했습니다. 0 - 요청을 완료할 수 없습니다. 언제
# waitConfirmation=true 장치에는 추가로 관찰 가능한 변경이 필요합니다.
# 컨테이너/좌표 또는 원본 스택을 줄입니다. 이것은 새로운 스택의 serial도 아니고 숫자도 아닙니다.
# items를 전송했습니다. 서버 운영을 거부할 수 있습니다.

SUB Main()
    # amount=10 한 스택의 단위, chest - 컨테이너 이름, x/y=60/70 검프 내부, z=0.
    # 수량에는 MassMove에서 채택한 "10개 스택" 값이 없습니다.

    VAR ok = UO.MoveItem('loot', 10, 'chest', 60, 70, 0)
END SUB
```

**매개변수 및 실행 설명:**

- amount=10 한 스택의 단위, chest - 컨테이너 이름, x/y=60/70 검프 내부, z=0.
- 수량에는 MassMove에서 채택한 "10개 스택" 값이 없습니다.

### 캐릭터 아래의 땅

```vb
# 캐릭터 아래의 땅
#
# serial를 따라 하나의 특정 아이템/스택을 전송합니다. 캡처하여 컨테이너나 땅에 떨어뜨립니다.
#
# Integer 1 - 클라이언트가 캡처 및 재설정 요청을 수락했습니다. 0 - 요청을 완료할 수 없습니다. 언제
# waitConfirmation=true 장치에는 추가로 관찰 가능한 변경이 필요합니다.
# 컨테이너/좌표 또는 원본 스택을 줄입니다. 이것은 새로운 스택의 serial도 아니고 숫자도 아닙니다.
# items를 전송했습니다. 서버 운영을 거부할 수 있습니다.

SUB Main()
    # ground는 분명히 토지를 선택합니다. 누락된 X/Y/Z는 캐릭터에서 가져옵니다.
    # 다른 지점의 경우 범위와 DropCheckCoord를 고려하여 세계 좌표를 전달합니다.

    VAR ok = UO.MoveItem('loot', 0, 'ground')
END SUB
```

**매개변수 및 실행 설명:**

- ground는 분명히 토지를 선택합니다. 누락된 X/Y/Z는 캐릭터에서 가져옵니다.
- 다른 지점의 경우 범위와 DropCheckCoord를 고려하여 세계 좌표를 전달합니다.

### 가슴부터 캐릭터 옆 땅바닥까지

```vb
# 가슴부터 캐릭터 옆 땅바닥까지
#
# serial를 따라 하나의 특정 아이템/스택을 전송합니다. 캡처하여 컨테이너나 땅에 떨어뜨립니다.
#
# Integer 1 - 클라이언트가 캡처 및 재설정 요청을 수락했습니다. 0 - 요청을 완료할 수 없습니다. 언제
# waitConfirmation=true 장치에는 추가로 관찰 가능한 변경이 필요합니다.
# 컨테이너/좌표 또는 원본 스택을 줄입니다. 이것은 새로운 스택의 serial도 아니고 숫자도 아닙니다.
# items를 전송했습니다. 서버 운영을 거부할 수 있습니다.

SUB Main()
    # ground_item - 선택한 아이템의 serial를 열린 상자에 저장했습니다. 원래 가슴
    # 별도의 매개변수로 전달되지 않습니다. amount=0는 전체 스택을 차지합니다. 예를 들어, 10는 최대 10개까지 소요됩니다.
    # 이 스택의 단위입니다.
    # ground는 분명히 토지를 선택합니다. x/y - X를 따라 셀당 절대 셀 좌표
    # 성격; z는 문자에서 따온 것으로 인접한 표면의 높이가 같은 경우에 적합합니다. 켜짐
    # 계단, 테이블 또는 기타 바닥에서 원하는 표면의 실제 Z를 설정합니다.
    # sent=1는 클라이언트가 요청을 보내는 것을 의미합니다. 8번째 매개변수가 없으면 서버 확인이 불가능합니다.
    # 예상됨. 0 값은 요청이 실패했음을 의미합니다. 이것은 1/0의 검사이므로
    # 유효한 sent = TRUE 및 sent = FALSE.
    # 발 바로 아래에서 재설정하려면 UO.MoveItem('ground_item', 0, 'ground')이면 충분합니다.
    # 캐릭터에서 세 개의 좌표를 가져옵니다. 상자 안에 배치하려면 ground 대신 다음을 지정하십시오.
    # serial/가슴 이름 및 검프 좌표입니다.

    ' Select the item inside the open chest, not the chest itself.
    UO.AddObject('ground_item')
    ' World tile coordinates; use the actual height of the destination surface.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    ' amount=0 moves the complete stack. No preceding Drag is needed.
    VAR sent = UO.MoveItem('ground_item', 0, 'ground', x, y, z)
    IF sent = 1 THEN
        UO.Print('Ground move request sent')
    ELSE
        UO.Print('Ground move request was not sent')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- ground_item - 선택한 아이템의 serial를 열린 상자에 저장했습니다. 원래 상자는 별도의 매개변수로 전달되지 않습니다. amount=0는 전체 스택을 차지합니다. 예를 들어, 10는 이 스택의 최대 10개 단위를 차지합니다.
- ground는 분명히 토지를 선택합니다. x/y - 절대 셀은 문자에서 X를 따라 하나의 셀을 좌표화합니다. z는 캐릭터에서 따온 것으로 인접한 표면의 높이가 같은 경우에 적합합니다. 계단, 테이블 또는 기타 바닥에 원하는 표면의 실제 Z를 설정합니다.
- sent=1는 클라이언트가 요청을 보내는 것을 의미합니다. 여덟 번째 매개변수가 없으면 서버 확인이 예상되지 않습니다. 0 값은 요청이 실패했음을 의미합니다. 이는 1/0 검사이므로 sent = TRUE 및 sent = FALSE가 유효합니다.
- 발에 직접 떨어지려면 UO.MoveItem('ground_item', 0, 'ground')이면 충분합니다. 세 좌표는 모두 캐릭터에서 가져옵니다. 상자 안에 배치하려면 ground 대신 serial/상자 이름과 검프 좌표를 지정하세요.

### 관찰 가능한 확인 요청

```vb
# 관찰 가능한 확인 요청
#
# serial를 따라 하나의 특정 아이템/스택을 전송합니다. 캡처하여 컨테이너나 땅에 떨어뜨립니다.
#
# Integer 1 - 클라이언트가 캡처 및 재설정 요청을 수락했습니다. 0 - 요청을 완료할 수 없습니다. 언제
# waitConfirmation=true 장치에는 추가로 관찰 가능한 변경이 필요합니다.
# 컨테이너/좌표 또는 원본 스택을 줄입니다. 이것은 새로운 스택의 serial도 아니고 숫자도 아닙니다.
# items를 전송했습니다. 서버 운영을 거부할 수 있습니다.

SUB Main()
    # timeout=1500 ms는 waitConfirmation=TRUE이므로 사용됩니다. x/y=-1 - 자동 배치.
    # 0는 이미 전송된 요청이 시간 초과되었음을 의미할 수 있습니다. 맹목적으로 전송을 반복하지 마십시오. 먼저
    # 현재 물건의 상태를 확인하세요.

    VAR ok = UO.MoveItem('loot', 0, 'backpack', -1, -1, 0, 1500, TRUE)
    IF ok = 0 THEN
        UO.Print('Move was rejected or not confirmed')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- timeout=1500 ms는 waitConfirmation=TRUE이므로 사용됩니다. x/y=-1 - 자동 배치.
- 0는 이미 전송된 요청이 시간 초과되었음을 의미할 수 있습니다. 맹목적으로 전송을 반복하지 마십시오. 먼저 상품의 현재 상태를 확인해주세요.

---

[ru](API-UO-MoveItem) · [en](API-UO-MoveItem-en) · [uk](API-UO-MoveItem-uk) · [de](API-UO-MoveItem-de) · [fr](API-UO-MoveItem-fr) · [it](API-UO-MoveItem-it) · [es](API-UO-MoveItem-es) · [zh-tw](API-UO-MoveItem-zh-tw) · [ja](API-UO-MoveItem-ja) · [ko](API-UO-MoveItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
