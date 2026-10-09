# UO.GetStaticArt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

설치된 그래픽 파일 Ultima Online에서 하나의 Graphic 이미지를 가져와 BMP 형식으로 메모리에 반환합니다. 게임 리소스, 아이콘 크기를 확인하고, 픽셀 색상을 읽고, 항목의 색상 버전을 비교하는 데 유용합니다. 명령어 자체로는 창을 열거나, 파일을 저장하거나, 월드에 있는 아이템을 검색하는 기능은 없습니다.

## 정확한 구문

```text
UO.GetStaticArt(ObjType:Any, Hue:Any) -> Any
```

## 매개변수

- `ObjType` — 섹션 static art의 필수 Graphic/type: 정수 0..65535, 동일한 번호 또는 저장된 이름 AddType를 포함하는 문자열. 예를 들어, 0x0EED는 금 더미 예술입니다. 이것은 아이템의 serial도 아니고, map/tile 좌표도 아니고, 바디의 애니메이션 번호도 아닙니다. 로드된 항목의 아트를 얻으려면 UO.GetType(item)를 전달합니다. 여기서 item는 해당 serial입니다. 숫자 type가 범위를 벗어나면 빈 배열이 얻어집니다. 알 수 없는 문자열 이름으로 인해 변환 오류가 발생합니다.
- `Hue` — 필수 정수 색상 값: 0 — 예술의 원래 색상. 양수 값은 클라이언트 파일의 hue입니다. 결과 UO.GetColor(item)를 포함하여 숫자 문자열이 허용됩니다. 값은 0..65535 범위로 제한됩니다. 음수는 0로 바뀌고 너무 크면 65535로 변합니다. 여기서 -1는 어떤 색상도 의미하지 않습니다. PartialHue 플래그 아트는 부분 색상을 사용합니다. 다른 사람들을 위해 - 완료되었습니다. 특정 hue의 결과는 로드된 색상표에 따라 달라집니다.

## 반환값

Array는 1차원 배열 Integer이며, 각 요소 0..255는 헤더부터 시작하여 전체 BMP 파일의 1바이트를 나타냅니다. 0를 사용한 인덱싱. Boolean도 아니고, ID도 아니고, 경로도 아니고, Bitmap 객체도 아니고, RGB 색상 배열도 아닙니다. 빈 배열은 숫자 type가 유효하지 않거나 아트가 누락되었거나 필요한 게임 파일이 로드되지 않았음을 의미합니다. 제목을 읽기 전에 GetArrayLength를 확인하세요. 빈 배열은 숫자 0와 동일하지 않습니다.

## 동작

- 정확히 두 개의 인수가 필요합니다. 서버에 대한 요청 없이 클라이언트의 로컬 리소스에서 읽기가 수행됩니다. 세계에 객체가 존재할 필요는 없습니다. mobile의 경우 GetType의 숫자는 body를 의미합니다. 여기서 동일한 번호는 다른 리소스 섹션을 나타내며 캐릭터 애니메이션의 이미지를 제공하지 않습니다.
- 결과 형식: 압축되지 않은 24-bit BMP. 바이트 [0]=66 및 [1]=77 - BM; [2..5] - 전체 파일의 크기입니다. [10..13] - 픽셀의 시작 부분, 이제 54; [14..17] - DIB 헤더의 크기, 이제 40; [18..21] - 너비; [22..25] - 양수 높이; [26..27] - 1 평면; [28..29] - 24 비트. 멀티바이트 숫자는 little-endian로 작성됩니다.
- 각 픽셀은 B, G, R 순서로 3바이트를 차지합니다. 줄은 아래에서 위로 이동하며 4의 배수까지 0바이트로 채워집니다. 문자열 길이 = Int((width * 3 + 3) / 4) * 4. 왼쪽 위 모서리부터 좌표 x,y의 경우 오프셋 = 54 + (height - 1 - y) * stride + x * 3. 액세스하기 전에 배열의 경계와 크기를 확인하세요.
- 원본 아트의 투명성은 유지되지 않습니다. BMP에는 여기에 alpha가 포함되어 있지 않습니다. 투명한 배경이 검게 변하며, 결과적으로 원래의 검은색 픽셀과 구별이 불가능합니다. 스크린샷, 게임 창 크기 조정, 조명, 가시 범위 및 개체 좌표는 포함되지 않습니다.
- 호출할 때마다 이미지 배열이 생성됩니다. 아트가 여러 번 필요한 경우 결과를 변수에 저장하고 다시 처리하십시오. 루프 내부의 모든 픽셀에 대해 로딩/채색을 호출하지 마십시오. 동일한 매개변수와 변경되지 않은 파일은 동일한 결과를 제공합니다. 특히 PartialHue의 경우 모든 픽셀을 변경하기 위해 다른 hue가 필요하지 않습니다.
- 실제 .bmp에는 텍스트 인코딩 없이 정확한 바이트의 바이너리 출력이 필요합니다. 일반 File.WriteLine 또는 JsonSave는 BMP를 생성하지 않습니다. 아래 예제는 메모리의 배열을 처리하며 존재하지 않는 File.WriteBytes의 존재를 보장하지 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

숫자 변환을 통해 ObjType부터 ResolveType, Hue까지 변환합니다. bridge.GetStaticArt를 호출합니다.

각 byte 결과는 BASIC Array 내부의 Integer로 변환됩니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticArt

게임 스트림에서는 type 및 리소스 로딩을 확인합니다. 파티션 오프셋 static art를 추가한 다음 ArtInfo를 읽습니다.

픽셀이 없으면 빈 int[]를 반환합니다. BMP 헤더에는 양수 width/height가 사용됩니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

#### 3. GetStaticArt

54 바이트에 대한 헤더를 형성합니다. hue를 제한하고 PartialHue를 고려합니다. 역순으로 행을 통과하여 정렬하여 BGR를 씁니다.

전체 24-bit BMP를 int[]로 반환합니다. 픽셀 투명도는 출력 형식으로 전송되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticArt`.

이는 리소스를 바이트 배열로 로컬 변환하는 것입니다. 창을 표시하거나 디스크에 저장하는 것은 명령의 일부입니다.


## 예제

### 직접 처리하기 전에 아이콘 크기를 확인하세요.

```vb
FUNCTION ArtSizeField(bytes, offset)
    # Little-endian DWORD; 확인된 헤더에 대해서만 호출하세요.
    RETURN bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216
END FUNCTION

SUB Main()
    # 0x0EED - Graphic 금; 0 - 원래 색상.
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    IF GetArrayLength(bmp) < 54 THEN
        UO.Print("Gold art is unavailable")
        RETURN
    END IF
    VAR width = ArtSizeField(bmp, 18)
    VAR height = ArtSizeField(bmp, 22)
    # 예를 들어 그리드는 최대 64x64의 이미지를 수용하도록 설계되었습니다.
    IF width > 64 OR height > 64 THEN
        UO.Print("Use a larger cell for this icon")
        RETURN
    END IF
    UO.Print("Icon fits: " + CStr(width) + " x " + CStr(height))
END SUB
```

**매개변수 및 실행 설명:**

- ObjType=0x0EED는 리소스를 선택하고 Hue=0는 원래 색상을 유지합니다. 오프셋 18 및 22를 읽기 전에 배열을 확인합니다. 64는 명령 제한이 아니라 예제 자체의 제한입니다.
- ArtSizeField는 UO 명령이 아닌 사용자 기능 BASIC입니다. 가중치가 1, 256, 65536, 16777216인 4바이트를 추가합니다. 이 스크립트는 셀 크기를 선택하는 데 도움이 됩니다. 검프를 자동으로 생성하지 않습니다.

### 반전된 행 BMP를 고려하여 RGB 픽셀을 계산합니다.

```vb
FUNCTION ArtPixelRGB(bmp, x, y)
    IF GetArrayLength(bmp) < 54 THEN
        RETURN -1
    END IF
    VAR width = bmp[18] + bmp[19]*256 + bmp[20]*65536 + bmp[21]*16777216
    VAR height = bmp[22] + bmp[23]*256 + bmp[24]*65536 + bmp[25]*16777216
    IF x < 0 OR y < 0 OR x >= width OR y >= height THEN
        RETURN -1
    END IF
    # Int는 내림됩니다. 줄은 4 바이트의 배수로 채워집니다.
    VAR stride = Int((width * 3 + 3) / 4) * 4
    VAR offset = 54 + (height - 1 - y) * stride + x * 3
    IF offset + 2 >= GetArrayLength(bmp) THEN
        RETURN -1
    END IF
    # BMP에서 순서는 BGR이고 함수의 결과는 0xRRGGBB 숫자입니다.
    RETURN bmp[offset+2]*65536 + bmp[offset+1]*256 + bmp[offset]
END FUNCTION

SUB Main()
    VAR bmp = UO.GetStaticArt(0x0EED, 0)
    VAR rgb = ArtPixelRGB(bmp, 0, 0)
    IF rgb < 0 THEN
        UO.Print("No pixel at this position")
        RETURN
    END IF
    IF rgb = 0 THEN
        UO.Print("Black pixel: may also be the original transparent background")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- GetStaticArt는 BMP를 반환합니다. ArtPixelRGB는 이 형식에 대한 별도의 예제 함수입니다. x=0,y=0는 세계 좌표가 아닌 이미지의 왼쪽 상단 픽셀을 의미합니다. 아래에서 위로 선의 순서로 인해 교체 height-1-y가 필요합니다.
- 이 함수는 RGB Integer 0..16777215를 반환하고 -1를 픽셀이 없음을 나타내는 표시로만 사용합니다. 검정색 0는 False가 아닌 유효한 색상이며 오류가 아닙니다. 따라서 IF rgb < 0 검사는 IF rgb = 0와 구분됩니다.

### 동일한 작품의 원본 버전과 페인팅 버전을 비교하세요.

```vb
SUB Main()
    # 루프 내부가 아닌 두 개의 배열을 한 번 로드합니다.
    VAR original = UO.GetStaticArt(0x1F03, 0)
    VAR colored = UO.GetStaticArt(0x1F03, 0x0044)
    VAR size = GetArrayLength(original)
    IF size < 54 OR size <> GetArrayLength(colored) THEN
        UO.Print("Cannot compare these art resources")
        RETURN
    END IF
    VAR changed = 0
    # 제목은 생략합니다. 이미지 데이터를 비교해보세요.
    FOR offset = 54 TO size - 1
        IF original[offset] <> colored[offset] THEN
            changed = changed + 1
        END IF
    NEXT
    IF changed = 0 THEN
        UO.Print("This hue did not change the exported bytes")
    ELSE
        UO.Print("Changed color bytes: " + CStr(changed))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0x1F03 - Graphic 로브; 0 및 0x0044 - 원본 및 선택된 hue. 동일한 Graphic는 동일한 치수를 제공합니다. 결과가 비어 있으면 비교가 시작되지 않습니다.
- changed는 객체나 픽셀 수가 아닌 다양한 바이트의 색상 채널을 계산합니다. 1픽셀은 최대 3바이트까지 변경할 수 있습니다. PartialHue, 색상표 및 원본 색상은 이미지의 일부 또는 전체를 동일하게 유지할 수 있습니다. 이는 팀 오류의 증거가 아닙니다.

---

[ru](API-UO-GetStaticArt) · [en](API-UO-GetStaticArt-en) · [uk](API-UO-GetStaticArt-uk) · [de](API-UO-GetStaticArt-de) · [fr](API-UO-GetStaticArt-fr) · [it](API-UO-GetStaticArt-it) · [es](API-UO-GetStaticArt-es) · [zh-tw](API-UO-GetStaticArt-zh-tw) · [ja](API-UO-GetStaticArt-ja) · [ko](API-UO-GetStaticArt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
