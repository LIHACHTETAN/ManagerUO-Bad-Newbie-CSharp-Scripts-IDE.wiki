[Українська](CSharp-Classes) · [Русский](RU-CSharp-Classes) · [English](EN-CSharp-Classes) · [Deutsch](DE-CSharp-Classes) · [Français](FR-CSharp-Classes) · [Italiano](IT-CSharp-Classes) · [Español](ES-CSharp-Classes) · [繁體中文](ZH-TW-CSharp-Classes) · [日本語](JA-CSharp-Classes) · [한국어](KO-CSharp-Classes)

# クラス、オブジェクト、コンストラクター

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

クラスはオブジェクトの状態と動作を記述します。 `new` はインスタンスを作成し、コンストラクターは初期状態を設定し、フィールドはデータを保存し、プロパティはアクセスを制御し、メソッドはアクションを実行します。 `this` は現在のインスタンスを示します。

```csharp
sealed class Report
{
    public string Name { get; }
    public int Count { get; private set; }
    public Report(string name) => Name = name;
    public void Add() => Count++;
    public override string ToString() => $"{Name}: {Count}";
}

var report = new Report("Attempts");
report.Add();
report.Add();
UO.Print(report.ToString());
```

通常の`.cs` プロジェクトでは、タイプをファイルに分割すると便利です。 `.csx` は独自の型を宣言できますが、クラス内のコードは `UO` オブジェクトを自動的に取得しません。API または目的のデリゲートを明示的に渡します。

```csharp
sealed class MessageWriter
{
    private readonly Action<string> write;
    public MessageWriter(Action<string> write) => this.write = write;
    public void Send(string text) => write(text);
}

var writer = new MessageWriter(text => UO.Print(text));
writer.Send("A class uses the current session API");
```

公式ドキュメント: [クラス、オブジェクト、およびコンストラクター - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/classes)。
