[Українська](Examples-and-Recipes) · [Русский](RU-Examples-and-Recipes) · [English](EN-Examples-and-Recipes) · [Deutsch](DE-Examples-and-Recipes) · [Français](FR-Examples-and-Recipes) · [Italiano](IT-Examples-and-Recipes) · [Español](ES-Examples-and-Recipes) · [繁體中文](ZH-TW-Examples-and-Recipes) · [日本語](JA-Examples-and-Recipes) · [한국어](KO-Examples-and-Recipes)

# C# 스크립트의 예

모든 예제는 `.csx`로 저장됩니다. 현재 세션의 게임 데이터를 사용합니다.

## 지역 메시지

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
```

## 여러 좌표 확인

```csharp
for (int i = 0; i < 3; i++)
{
    UO.Print($"Position: {UO.GetX()}, {UO.GetY()}, {UO.GetZ()}");
    await WaitAsync(500);
}
```

## 컬렉션 및 계산

```csharp
var values = new List<int> { 2, 3, 4 };
int total = values.Sum();
UO.Print($"Total = {total}");
```

## 인수 실행

```csharp
string message = Args.Length > 0 ? Args[0] : "No arguments";
UO.Print(message);
```

구문, 비동기, UO 호출 및 인수 분할은 자동 C# 프로브로 확인됩니다. 실제 서버 응답은 별도로 확인됩니다.
