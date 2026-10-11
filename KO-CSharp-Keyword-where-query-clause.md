[Українська](CSharp-Keyword-where-query-clause) · [Русский](RU-CSharp-Keyword-where-query-clause) · [English](EN-CSharp-Keyword-where-query-clause) · [Deutsch](DE-CSharp-Keyword-where-query-clause) · [Français](FR-CSharp-Keyword-where-query-clause) · [Italiano](IT-CSharp-Keyword-where-query-clause) · [Español](ES-CSharp-Keyword-where-query-clause) · [繁體中文](ZH-TW-CSharp-Keyword-where-query-clause) · [日本語](JA-CSharp-Keyword-where-query-clause) · [한국어](KO-CSharp-Keyword-where-query-clause)

# C#: `where` — LINQ 절

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

논리적 조건에 따라 LINQ 쿼리의 요소를 필터링합니다. 일반적인 제한사항은 아닙니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System.Linq;
int[] values = [1, 2, 3];
var result = from n in values where n > 1 select n;
System.Console.WriteLine(string.Join(",", result));
```

결과:

```text
2,3
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
where condition
```

쿼리는 일반적으로 순회 중에 지연된 방식으로 실행됩니다. ToArray/ToList는 새 컬렉션에 결과를 캡처합니다.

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
        var items = new[] { new { Id = 1, Name = "ore" }, new { Id = 2, Name = "wood" } };
        var counts = new[] { new { Id = 1, Count = 4 }, new { Id = 2, Count = 2 } };
        var query = from item in items
                    join count in counts on item.Id equals count.Id
                    let total = count.Count * 2
                    where total > 3
                    orderby total descending, item.Name ascending
                    select new { item.Name, Total = total };
        foreach (var item in query) Console.WriteLine($"{item.Name}:{item.Total}");
    }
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
        int[] values = [1, 2, 3, 4, 5];
        var query = from value in values
                    let parity = value % 2
                    group value by parity into grouped
                    where grouped.Any()
                    orderby grouped.Key ascending
                    select new { Key = grouped.Key, Total = grouped.Sum() };
        foreach (var item in query) Console.WriteLine($"{item.Key}:{item.Total}");
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-clause).
