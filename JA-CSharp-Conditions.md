[Українська](CSharp-Conditions) · [Русский](RU-CSharp-Conditions) · [English](EN-CSharp-Conditions) · [Deutsch](DE-CSharp-Conditions) · [Français](FR-CSharp-Conditions) · [Italiano](IT-CSharp-Conditions) · [Español](ES-CSharp-Conditions) · [繁體中文](ZH-TW-CSharp-Conditions) · [日本語](JA-CSharp-Conditions) · [한국어](KO-CSharp-Conditions)

# 条件とスイッチ

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

`if` は `bool` を受け入れます。 `result != 0` など、契約に従って明示的に比較して、出場チームの数値結果を確認します。コマンドの説明がない場合は、ゼロをエラーとみなさないでください。




<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 80;
if (health < 50) System.Console.WriteLine("Low");
else System.Console.WriteLine("Ready");
```

結果:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

```csharp
int hp = UO.GetHP();
if (hp > 50)
{
    UO.Print("High HP");
}
else if (hp > 0)
{
    UO.Print("HP is available");
}
else
{
    UO.Print("Check character state");
}
```

`switch` オペレーターは、`case`、`when`、`default` で分岐を選択します。 `switch`-式は値を返します。ブランチでは、タイプ、プロパティ、範囲のテンプレートを使用できます。

```csharp
int distance = 3;
string label = distance switch
{
    0 => "here",
    <= 2 => "near",
    < 10 => "reachable area",
    _ => "far"
};
UO.Print(label);
```

公式ドキュメント: [条件とスイッチ - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements)。

