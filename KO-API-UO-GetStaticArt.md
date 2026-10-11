[Українська](API-UO-GetStaticArt) · [Русский](RU-API-UO-GetStaticArt) · [English](EN-API-UO-GetStaticArt) · [Deutsch](DE-API-UO-GetStaticArt) · [Français](FR-API-UO-GetStaticArt) · [Italiano](IT-API-UO-GetStaticArt) · [Español](ES-API-UO-GetStaticArt) · [繁體中文](ZH-TW-API-UO-GetStaticArt) · [日本語](JA-API-UO-GetStaticArt) · [한국어](KO-API-UO-GetStaticArt)

# UO.GetStaticArt

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetStaticArt(object? arg0, object? arg1);
```

설치된 Ultima Online 그래픽 파일에서 단일 그래픽 이미지를 가져와 BMP 형식으로 메모리에 반환합니다. 게임 리소스, 아이콘 크기를 확인하고, 픽셀 색상을 읽고, 항목의 색상 버전을 비교하는 데 유용합니다. 명령어 자체로는 창을 열거나, 파일을 저장하거나, 월드에 있는 아이템을 검색하는 기능은 없습니다.

## 매개변수

- `ObjType` — 정적 아트 섹션의 필수 그래픽/type: 정수 0..65535, 해당 숫자가 포함된 문자열 또는 저장된 이름 AddType. 예를 들어, 0x0EED는 금 더미를 위한 예술 작품입니다. 아이템의 serial, 지도/타일 좌표, 신체 애니메이션 번호가 아닙니다. 로드된 항목의 아트를 가져오려면 UO.GetType(item)를 전달하세요. 여기서 항목은 serial입니다. 숫자 type가 범위를 벗어나면 결과는 빈 배열입니다. 알 수 없는 문자열 이름으로 인해 변환 오류가 발생합니다.
- `Hue` — 필수 정수 색상 값: 0 — 예술의 원래 색상. 양수 값은 클라이언트 파일의 hue입니다. 결과 UO.GetColor(item)를 포함하여 숫자 문자열이 허용됩니다. 값은 0..65535 범위로 제한됩니다. 음수는 0가 되고 너무 크면 65535가 됩니다. 여기서 -1는 어떤 색상도 의미하지 않습니다. PartialHue 플래그 아트는 부분 색상을 사용합니다. 다른 사람들을 위해 - 완료되었습니다. 특정 hue의 결과는 로드된 색상표에 따라 달라집니다.

## 반환값

배열은 1차원 배열 int이며, 각 요소 0..255는 헤더부터 시작하여 전체 BMP 파일의 1바이트를 나타냅니다. 0로 색인을 생성합니다. bool도, ID도, 경로도, 비트맵 객체도, 색상 배열 RGB도 아닙니다. 빈 배열은 숫자 type가 유효하지 않거나, 아트가 누락되었거나, 필요한 게임 파일이 로드되지 않았음을 의미합니다. 제목을 읽기 전에 ArrayLength를 확인하세요. 빈 배열은 숫자 0와 동일하지 않습니다.

## 동작

- 정확히 두 개의 인수가 필요합니다. 서버에 대한 요청 없이 클라이언트의 로컬 리소스에서 읽기가 수행됩니다. 세계에 객체가 존재할 필요는 없습니다. mobile의 경우 GetType의 숫자는 body를 의미합니다. 여기서 동일한 번호는 다른 리소스 섹션을 나타내며 캐릭터 애니메이션의 이미지를 제공하지 않습니다.
- 결과 형식: 비압축 24비트 BMP. 바이트 [0]=66 및 [1]=77 - BM; [2..5] - 전체 파일 크기; [10..13] - 픽셀의 시작, 이제 54; [14..17] - DIB 헤더 크기, 이제 40; [18..21] - 너비; [22..25] - 양수 높이; [26..27] - 1 비행기; [28..29] - 24 비트. 멀티바이트 숫자는 리틀 엔디안으로 작성됩니다.
- 각 픽셀은 B, G, R 순서로 3바이트를 차지합니다. 선은 아래에서 위로 이동하며 최대 4의 배수까지 0바이트로 채워집니다. 문자열 길이 = Int((너비 * 3 + 3) / 4) * 4. 왼쪽 위 모서리부터 x,y 좌표의 경우 오프셋 = 54 + (높이 - 1 - y) * 보폭 + x * 3입니다. 액세스하기 전에 배열의 경계와 크기를 확인하세요.
- 원본 아트의 투명성은 유지되지 않습니다. BMP에는 여기에 알파가 포함되어 있지 않습니다. 투명한 배경이 검게 변하며, 결과적으로 원래의 검은색 픽셀과 구별이 불가능합니다. 스크린샷, 게임 창 크기 조정, 조명, 가시 범위 및 개체 좌표는 포함되지 않습니다.
- 호출할 때마다 이미지 배열이 생성됩니다. 아트가 여러 번 필요한 경우 결과를 변수에 저장하고 다시 처리하십시오. 루프 내부의 모든 픽셀에 대해 로딩/채색을 호출하지 마십시오. 동일한 매개변수와 변경되지 않은 파일은 동일한 결과를 제공합니다. 다른 hue는 모든 픽셀을 변경할 필요가 없습니다. 특히 PartialHue의 경우에는 더욱 그렇습니다.
- 실제 .bmp에는 텍스트 인코딩 없이 정확한 바이트의 바이너리 출력이 필요합니다. 일반 File.WriteLine 또는 JsonSave는 BMP를 생성하지 않습니다. 아래 예는 메모리의 배열을 처리하며 존재하지 않는 File.WriteBytes의 존재를 보장하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 처리하기 전에 아이콘 크기를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- ObjType=0x0EED는 리소스를 선택하고, Hue=0는 원래 색상을 그대로 유지합니다. 오프셋 18 및 22를 읽기 전에 배열을 확인합니다. 64는 명령 제한이 아닌 예제 자체의 제한입니다.
- ArtSizeField는 UO 명령이 아니라 사용자 정의 함수 C#입니다. 가중치가 1, 256, 65536, 16777216인 4바이트를 추가합니다. 스크립트는 셀 크기를 선택하는 데 도움이 됩니다. 검프를 자동으로 생성하지 않습니다.

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 반전된 선 BMP을 고려하여 픽셀의 RGB 계산 - 스크립트 기능

**매개변수와 실행 흐름:**

- GetStaticArt는 BMP을 반환합니다. ArtPixelRGB는 이 형식에 대한 별도의 예제 함수입니다. x=0,y=0는 세계 좌표가 아닌 이미지의 왼쪽 상단 픽셀을 의미합니다. 아래에서 위로 선의 순서 때문에 교체 높이-1-y가 필요합니다.
- 이 함수는 RGB int 0..16777215를 반환하고 -1를 픽셀이 없다는 표시로만 사용합니다. 검정색 0은 false가 아닌 유효한 색상이며 오류도 아닙니다. 따라서 rgb < 0인지에 대한 테스트는 rgb = 0인 경우와 별개입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 동일한 아트의 원본 버전과 컬러 버전 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0x1F03 — 그래픽 로브; 0 및 0x0044는 원본이고 선택된 hue입니다. 동일한 그래픽은 동일한 치수를 제공합니다. 결과가 비어 있으면 비교가 시작되지 않습니다.
- 변경됨은 객체나 픽셀 수가 아닌 다양한 바이트의 색상 채널을 계산합니다. 1픽셀은 최대 3바이트까지 변경할 수 있습니다. PartialHue, 색상표 및 원본 색상은 이미지의 일부 또는 전체가 동일하게 유지될 수 있습니다. 이는 팀 오류의 증거가 아닙니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
