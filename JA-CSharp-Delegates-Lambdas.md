[Українська](CSharp-Delegates-Lambdas) · [Русский](RU-CSharp-Delegates-Lambdas) · [English](EN-CSharp-Delegates-Lambdas) · [Deutsch](DE-CSharp-Delegates-Lambdas) · [Français](FR-CSharp-Delegates-Lambdas) · [Italiano](IT-CSharp-Delegates-Lambdas) · [Español](ES-CSharp-Delegates-Lambdas) · [繁體中文](ZH-TW-CSharp-Delegates-Lambdas) · [日本語](JA-CSharp-Delegates-Lambdas) · [한국어](KO-CSharp-Delegates-Lambdas)

# デリゲート、ラムダ、クロージャ

[マニュアルC#](JA-CSharp-Language-Manual) · [例題UO](JA-Runtime-API-Alphabetical-Index)

デリゲートは、特定のシグネチャの呼び出された関数を保存します。 `Action` は結果を返しません、`Func` は結果を返します、`Predicate<T>` は`bool` を返します。 Lambda は `arguments => expression` またはブロックと書きます。キャプチャされた変数はクロージャに属しているため、その値を変更すると後続の呼び出しに影響します。




<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Func<int, int> twice = value => value * 2;
System.Console.WriteLine(twice(4));
```

結果:

```text
8
```

<!-- SIMPLE-CSharp-END -->

```csharp
Func<int, int, int> add = (left, right) => left + right;
Action<string> report = text => UO.Print(text);
report($"Total={add(2, 3)}");
```

```csharp
int count = 0;
Action next = () => count++;
next();
next();
UO.Print($"Count={count}");
```

メソッドの署名がデリゲートと一致する場合、メソッドをメソッド グループとして渡すことができます。 `static`-lambda はローカル コンテキストをキャプチャしません。タスクを返すラムダの場合は、`Func<Task>` または `Func<T,Task>` を使用してタスクを待ちます。 `async void` は、`void` を必要とするイベント ハンドラーに任せられます。

公式ドキュメント: [デリゲート、ラムダ、クロージャ - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions)。

