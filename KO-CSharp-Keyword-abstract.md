[Українська](CSharp-Keyword-abstract) · [Русский](RU-CSharp-Keyword-abstract) · [English](EN-CSharp-Keyword-abstract) · [Deutsch](DE-CSharp-Keyword-abstract) · [Français](FR-CSharp-Keyword-abstract) · [Italiano](IT-CSharp-Keyword-abstract) · [Español](ES-CSharp-Keyword-abstract) · [繁體中文](ZH-TW-CSharp-Keyword-abstract) · [日本語](JA-CSharp-Keyword-abstract) · [한국어](KO-CSharp-Keyword-abstract)

# C#: `abstract`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

직접 인스턴스화되지 않은 클래스 또는 비추상 하위 항목에 필요한 구현되지 않은 멤버를 나타냅니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Shape shape = new Square();
System.Console.WriteLine(shape.Area);
abstract class Shape { public abstract int Area { get; } }
class Square : Shape { public override int Area => 4; }
```

결과:

```text
4
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
abstract class Base { public abstract void Run(); }
```

## 예시 1: 기본 형태

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Entity entity = new Player("Archer");
        Console.WriteLine(entity.Describe());
        Console.WriteLine(entity.Code);
    }
}
public interface ILabel { string Label { get; } }
public abstract class Entity : ILabel
{
    private readonly string name;
    protected Entity(string name) { this.name = name; }
    protected string Name => name;
    internal int Code { get; set; } = 7;
    public virtual string Label => Name;
    public abstract string Describe();
}
public sealed class Player : Entity
{
    public Player(string name) : base(name) { }
    public override string Label => "Player: " + base.Label;
    public override string Describe() => Label;
}
```

## 예 2: 또 다른 실제 형식

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Shape shape = new Square(3);
        Console.WriteLine(shape.Area);
    }
}
public abstract class Shape { public abstract int Area { get; } }
public sealed class Square(int side) : Shape { public override int Area => side * side; }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract).
