# UO.GetTooltip

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

OPL에서 완성된 개체 속성 텍스트를 읽습니다. GetTooltip 및 GetCliloc는 동의어입니다.

## 정확한 구문

```text
UO.GetTooltip(ObjID:Any) -> Any
```

## 매개변수

- `ObjID` — type나 cliloc가 아닌 필수 serial/ID 개체입니다. Integer, 10진수/hex-문자열, self, backpack, lasttarget, finditem 또는 이름 AddObject가 허용됩니다. 0는 물체가 없음을 의미합니다.

## 반환값

String — 개행으로 구분된 속성의 이름과 텍스트 또는 비어 있지 않은 부분만. ObjID=0이거나 속성이 수신되지 않은 경우 빈 문자열입니다. 이것은 이미 만들어진 텍스트입니다. 숫자 ID cliloc 및 매개변수는 GetTooltipRec에 의해 반환됩니다.

## 동작

- 항목이 OPL에 이미 존재하는 경우 해당 텍스트가 즉시 반환됩니다. 항목이 없으면 속성 요청이 전송되고 10 ms마다 확인하여 최대 200 ms까지 응답이 예상됩니다. 일시 중지가 응답을 보장하지는 않습니다.
- 접근 가능한 객체와 서버의 속성 지원이 필요합니다. 빈 결과는 객체가 없다는 증거가 아닙니다. Exists만 사용하세요.
- 텍스트에는 서버 마크업이 포함될 수 있습니다. 숫자 속성을 줄 위치로 구문 분석하지 마세요. 이를 위해 GetTooltipRec를 사용합니다.
- 기본 디렉터리: 

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

OPL에서 완성된 개체 속성 텍스트를 읽습니다. GetTooltip 및 GetCliloc는 동의어입니다.

등록된 양식:
```text
UO.GetTooltip(ObjID:Any) -> Any
```

항목이 OPL에 이미 존재하는 경우 해당 텍스트가 즉시 반환됩니다. 항목이 없으면 속성 요청이 전송되고 10 ms마다 확인하여 최대 200 ms까지 응답이 예상됩니다. 일시 중지가 응답을 보장하지는 않습니다.

테스트된 조각 C#:
```csharp
case "gettooltip":
                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetTooltip

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

접근 가능한 객체와 서버의 속성 지원이 필요합니다. 빈 결과는 객체가 없다는 증거가 아닙니다. Exists만 사용하세요.

테스트된 조각 C#:
```csharp
public string GetTooltip(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return string.Empty;

            string ReadTooltip() => Invoke(() =>
            {
                if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data))
                    return null;
                if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty;
                if (string.IsNullOrWhiteSpace(data)) return name;
                return name + Environment.NewLine + data;
            });

            string tooltip = ReadTooltip();
            if (tooltip != null)
                return tooltip;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 200;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                tooltip = ReadTooltip();
                if (tooltip != null)
                    return tooltip;
            }

            return string.Empty;
        }
        public int[] GetTooltipClilocs(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<int>();

            int[] ReadClilocs() => Invoke(() => _world.OPL.GetClilocs(serial));
            int[] clilocs = ReadClilocs();
            if (clilocs.Length != 0)
                return clilocs;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 120;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                clilocs = ReadClilocs();
                if (clilocs.Length != 0)
                    return clilocs;
            }

            return Array.Empty<int>();
        }
        public (int ClilocID, string[] Parameters)[] GetTooltipRecords(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<(int, string[])>();

            (int ClilocID, string[] Parameters)[] ReadRecords() => Invoke(() => _world.OPL.GetRecords(serial));
            var records = ReadRecords();
            if (records.Length != 0)
                return records;

            if (Invoke(() => _world.OPL.Contains(serial)))
                return records;
            for (int waited = 0; waited < 120; waited += 10)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                _cancellationToken.WaitHandle.WaitOne(10);
                records = ReadRecords();
                if (records.Length != 0)
                    return records;
            }

            _cancellationToken.ThrowIfCancellationRequested();
            return Array.Empty<(int, string[])>();
        }

        public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetTooltip`.

String — 개행으로 구분된 속성의 이름과 텍스트 또는 비어 있지 않은 부분만. ObjID=0이거나 속성이 수신되지 않은 경우 빈 문자열입니다. 이것은 이미 만들어진 텍스트입니다. 숫자 ID cliloc 및 매개변수는 GetTooltipRec에 의해 반환됩니다.


## 예제

### 배낭에 있는 아이템의 속성

```vb
# 배낭에 있는 아이템의 속성
#
# OPL에서 완성된 개체 속성 텍스트를 읽습니다. GetTooltip 및 GetCliloc는 동의어입니다.
#
# String — 개행으로 구분된 속성의 이름과 텍스트 또는 비어 있지 않은 부분만. 비어 있음
# ObjID=0이거나 속성이 수신되지 않은 경우 문자열입니다. 이것은 이미 만들어진 텍스트입니다. 숫자 ID cliloc 및
# 매개변수는 GetTooltipRec에 의해 반환됩니다.

SUB Main()
    # FindType: 금 0x0EED, 모든 hue=-1, backpack의 직접 콘텐츠. ObjID=item - 발견됨
    # serial.
    # getter의 결과는 금의 양이 아니라 텍스트입니다. 수량은 FindCount(item)를 사용하세요.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        UO.Print(UO.GetTooltip(item))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- FindType: 금 0x0EED, 모든 hue=-1, backpack의 직접 콘텐츠. ObjID=item - serial를 찾았습니다.
- getter의 결과는 금의 양이 아니라 텍스트입니다. 수량은 FindCount(item)를 사용하세요.

### 응답 없음 처리

```vb
# 응답 없음 처리
#
# OPL에서 완성된 개체 속성 텍스트를 읽습니다. GetTooltip 및 GetCliloc는 동의어입니다.
#
# String — 개행으로 구분된 속성의 이름과 텍스트 또는 비어 있지 않은 부분만. 비어 있음
# ObjID=0이거나 속성이 수신되지 않은 경우 문자열입니다. 이것은 이미 만들어진 텍스트입니다. 숫자 ID cliloc 및
# 매개변수는 GetTooltipRec에 의해 반환됩니다.

SUB Main()
    # ObjID=lasttarget는 원하는 객체를 가리켜야 합니다.
    # 빈 문자열은 별도로 처리됩니다. 무한 루프에서 요청을 자동으로 반복하지 않음
    # 필요합니다.

    VAR text = UO.GetTooltip('lasttarget')
    IF text = '' THEN
        UO.Print('No properties received')
    ELSE
        UO.Print(text)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- ObjID=lasttarget는 원하는 객체를 가리켜야 합니다.
- 빈 문자열은 별도로 처리됩니다. 무한 루프에서 요청을 자동으로 반복할 필요가 없습니다.

### 다음 작업까지 텍스트 저장

```vb
# 다음 작업까지 텍스트 저장
#
# OPL에서 완성된 개체 속성 텍스트를 읽습니다. GetTooltip 및 GetCliloc는 동의어입니다.
#
# String — 개행으로 구분된 속성의 이름과 텍스트 또는 비어 있지 않은 부분만. 비어 있음
# ObjID=0이거나 속성이 수신되지 않은 경우 문자열입니다. 이것은 이미 만들어진 텍스트입니다. 숫자 ID cliloc 및
# 매개변수는 GetTooltipRec에 의해 반환됩니다.

SUB Main()
    # id 및 saved는 별도의 변수입니다. 개체의 고유한 ID와 해당 텍스트의 스냅샷입니다.
    # 나중에 서버의 속성이 변경되더라도 saved는 자동으로 변경되지 않습니다.

    VAR id = UO.GetSerial('lasttarget')
    VAR saved = UO.GetTooltip(id)
    UO.Print('Object: 0x' + Hex(id))
    UO.Print(saved)
END SUB
```

**매개변수 및 실행 설명:**

- id 및 saved는 별도의 변수입니다. 개체의 고유한 ID와 해당 텍스트의 스냅샷입니다.
- 나중에 서버의 속성이 변경되더라도 saved는 자동으로 변경되지 않습니다.

---

[ru](API-UO-GetTooltip) · [en](API-UO-GetTooltip-en) · [uk](API-UO-GetTooltip-uk) · [de](API-UO-GetTooltip-de) · [fr](API-UO-GetTooltip-fr) · [it](API-UO-GetTooltip-it) · [es](API-UO-GetTooltip-es) · [zh-tw](API-UO-GetTooltip-zh-tw) · [ja](API-UO-GetTooltip-ja) · [ko](API-UO-GetTooltip-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
