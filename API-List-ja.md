# List

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

List() は順序を持つ可変長コレクションを作ります。結果を変数に保存してください。items.Add はオブジェクトのメソッドであり、グローバルな List.Add 命令はありません。

## 正確な構文

```text
List() -> Object
List(source:Any) -> Object
```

## パラメーター

- `source` — source：省略すると空になります。List は配列または List、Dictionary は Dictionary を受け取ります。外側の容器をコピーし、入れ子の参照は共有します。

## 戻り値

生成は Object:List を返します。Item／添字は格納値、Count は要素数、IndexOf は 0 からの位置または -1 を返します。Contains/Remove は 1=TRUE または 0=FALSE、Add/Insert/Set/RemoveAt/Clear は Unit、ToArray は新しい Array を返します。

## 動作

- index / key：List の位置は 0 からの整数値です。Insert は Count() も許可します。Dictionary のキーは文字列または有限数です。数値 1 と 1.0 は同じキー、文字列 "1" は別です。
- value：初期化済み Basic 値です。配列やコレクションも含みます。Unit は保存できません。数値、大小文字を区別する文字列、配列／オブジェクトの参照同一性で比較します。
- fallback：キーがなければ Get はこの代替値を返し、挿入しません。fallback の式を含むすべての引数はメソッド呼び出し前に評価します。
- Add は末尾に追加、Insert は位置の前に挿入、Set／添字代入は既存要素を置換します。Item／添字は読み取りです。Remove は最初の等しい値、RemoveAt は指定位置、Clear は全要素を削除します。
- Contains は存在確認、IndexOf は最初の一致位置を検索します。負数、小数、文字列、範囲外の添字は捕捉可能なエラーとなり、リストは変わりません。
- For Each は順序を保ちます。ToArray は浅いスナップショットです。元のリストを変更しながら処理する場合はこちらを反復してください。
- 直接 For Each 中に Set を含む変更を行うと、次のステップで捕捉可能なエラーになります。Try/Finally は通常どおり終了処理します。失敗した変更は元のデータを保ちます。
- 別名と ByVal 引数はコレクションを共有します。コピーやスナップショットは外側だけを複製します。添字付き ByRef と複合代入は容器／キーを一度評価し、変数を置換しても書き戻し先は変わりません。
- ローカルのスクリプトデータです。メソッドはゲーム内アイテムを動かさず、ネットワークも使いません。一つの要素として格納したスタックは一つの位置を占めます。

### 内部関数: パラメータ、状態、および実際の実装

List の作成と例からの方法が分析されます。コンストラクターは入力配列またはスナップショット List をコピーします。 GetAt は、後続のインデックス付き読み取りで使用されます。

#### 1. BasicList

List() は、可変長の順序付きリストを作成します。結果のオブジェクトを変数に保存します。items.Add はオブジェクト メソッドです。個別のグローバル コマンド List.Add はありません。 index / key: 位置 List は、0 からの整数値です。 Insert では Count() も許可されます。キー Dictionary - テキストまたは最後の番号。数値 1 と 1.0 は 1 つのキーであり、文字列 "1" は別のキーです。 value: Basic の初期化された値 (配列とネストされたコレクションを含む)。 Unitは収納できません。数値、大文字と小文字を区別するテキスト、または配列/オブジェクト参照の ID が比較されます。 fallback: Get は、キーがない場合、キーを追加せずにこの値を返します。式 fallback を含むすべての引数は、メソッドが呼び出される前に評価されます。 Add を最後に追加します。 Insert は位置の前に挿入します。 Set またはインデックス エントリは、既存の要素を置き換えます。 Item とインデックスがそれを読み取ります。 Remove は最初の等しい値を削除し、RemoveAt は位置ごとに要素を削除し、Clear はコンテンツ全体を削除します。 Contains は存在をチェックし、IndexOf は最初の一致を探します。負のインデックス、小数インデックス、テキストインデックス、または範囲外のインデックスは、リストを変更しなくてもキャッチ可能なエラーを引き起こします。 For Each はリストの順序を維持します。 ToArray は浅いコピーを作成します。元のリストを同時に変更する場合は、それを反復処理します。 For Set を含む Each 自体中にコレクションを変更すると、次のステップでキャッチ可能なエラーが発生します。 Try/Finally は正常に終了します。変更が失敗しても、元のデータは保持されます。 ByVal のエイリアスと引数は、共通のコレクションを共有します。コピー コンストラクターとスナップショットは、外側のコンテナーのみをコピーします。インデックス付き ByRef と複合割り当てはコンテナ/キーを 1 回評価します。変数を置き換えても書き込みはリダイレクトされません。これはローカル スクリプト データです。このメソッドはゲーム内のアイテムを転送したり、ネットワークにアクセスしたりしません。 1 つの要素によって格納されるスタックは、1 つのリスト位置を占有します。

```csharp
private static InjectionObject BasicList() => new ListObject();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `BasicList`.

#### 2. BasicList

`BasicList` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
private static InjectionObject BasicList(InjectionValue source) => new ListObject(source);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `BasicList`.

#### 3. ListObject

`ListObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal ListObject() : base("List")
        {
            Register(new NativeSubrutineDefinition("Add", (Action<InjectionValue>)Add));
            Register(new NativeSubrutineDefinition("Insert", (Action<InjectionValue, InjectionValue>)Insert));
            Register(new NativeSubrutineDefinition("Item", (Func<InjectionValue, InjectionValue>)GetAt));
            Register(new NativeSubrutineDefinition("Set", (Action<InjectionValue, InjectionValue>)SetAt));
            Register(new NativeSubrutineDefinition("Count", (Func<int>)Count));
            Register(new NativeSubrutineDefinition("Contains", (Func<InjectionValue, int>)Contains));
            Register(new NativeSubrutineDefinition("IndexOf", (Func<InjectionValue, int>)IndexOf));
            Register(new NativeSubrutineDefinition("Remove", (Func<InjectionValue, int>)Remove));
            Register(new NativeSubrutineDefinition("RemoveAt", (Action<InjectionValue>)RemoveAt));
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("ToArray", (Func<InjectionValue[]>)ToArray));
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; 機能 `ListObject`.

#### 4. ListObject

`ListObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。エラー分岐は StatementFailedException をスローします: 条件はコードで指定されます。

```csharp
internal ListObject(InjectionValue source) : this()
        {
            InjectionValue[] values;
            if (source.Kind == InjectionValueKind.Array) values = source.Array;
            else if (source.Object is ListObject list) values = list.Snapshot();
            else throw new StatementFailedException("List(source) requires an array or a List.");
            foreach (var value in values) CollectionArguments.Value(value);
            items.AddRange(values);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; 機能 `ListObject`.

#### 5. GetAt

`GetAt` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public InjectionValue GetAt(InjectionValue index)
        {
            lock (gate) return items[CollectionArguments.Index(index, items.Count)];
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; 機能 `GetAt`.

#### 6. Snapshot

`Snapshot` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
private InjectionValue[] Snapshot() { lock (gate) return items.ToArray(); }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/ListObject.cs`; 機能 `Snapshot`.

外部コマンドの結果: コンストラクターは Object:List を返します。 Item を実行し、インデックスを読み取ると、格納された値が返されます。 Count - 要素の数、IndexOf - 0 または -1 からの位置。 Contains/Remove は、1=TRUE または 0=FALSE を返します。 Add/Insert/Set/RemoveAt/Clear は Unit を返します。 ToArray - 新しい Array。


## 使用例

### リストの作成と合計

```vb
# リストの作成と合計
#
# List() は順序を持つ可変長コレクションを作ります。結果を変数に保存してください。items.Add はオブジェクトのメソッドであり、グローバルな List.Add 命令はありません。
#
# 生成は Object:List を返します。Item／添字は格納値、Count は要素数、IndexOf は 0 からの位置または -1 を返します。Contains/Remove は
# 1=TRUE または 0=FALSE、Add/Insert/Set/RemoveAt/Clear は Unit、ToArray は新しい Array を返します。

Option Explicit On
Sub Main()
    # Add で [3,7]、Insert(1,5) で [3,5,7]、Set(0,2) で [2,5,7] になります。For Each が三つの値を合計します。Main は Integer
    # 14 を返します。

    Var items = List()
    items.Add(3)
    items.Add(7)
    items.Insert(1, 5)
    items.Set(0, 2)
    Var total = 0
    For Each item In items
        total += item
    Next
    Return total
End Sub
```

**パラメーターと実行の説明:**

- Add で [3,7]、Insert(1,5) で [3,5,7]、Set(0,2) で [2,5,7] になります。For Each が三つの値を合計します。Main は Integer 14 を返します。

### 独立したコピーとスナップショット

```vb
# 独立したコピーとスナップショット
#
# List() は順序を持つ可変長コレクションを作ります。結果を変数に保存してください。items.Add はオブジェクトのメソッドであり、グローバルな List.Add 命令はありません。
#
# 生成は Object:List を返します。Item／添字は格納値、Count は要素数、IndexOf は 0 からの位置または -1 を返します。Contains/Remove は
# 1=TRUE または 0=FALSE、Add/Insert/Set/RemoveAt/Clear は Unit、ToArray は新しい Array を返します。

Option Explicit On
Sub Main()
    # seed=[4,6]。copied と snapshot は値を保持します。元は [9,6] になり、Remove(6) は TRUE=1、RemoveAt(0) で空、Clear
    # でも空です。Main は 4*100+6*10+1+0、Integer 461 を返します。

    Dim seed[1]
    seed[0] = 4
    seed[1] = 6
    Var items = List(seed)
    Var copied = List(items)
    Var snapshot = items.ToArray()
    items[0] = 9
    Var removed = items.Remove(6)
    items.RemoveAt(0)
    items.Clear()
    Return snapshot[0]*100 + copied[1]*10 + removed + items.Count()
End Sub
```

**パラメーターと実行の説明:**

- seed=[4,6]。copied と snapshot は値を保持します。元は [9,6] になり、Remove(6) は TRUE=1、RemoveAt(0) で空、Clear でも空です。Main は 4*100+6*10+1+0、Integer 461 を返します。

### 検索と ByRef による変更

```vb
# 検索と ByRef による変更
#
# List() は順序を持つ可変長コレクションを作ります。結果を変数に保存してください。items.Add はオブジェクトのメソッドであり、グローバルな List.Add 命令はありません。
#
# 生成は Object:List を返します。Item／添字は格納値、Count は要素数、IndexOf は 0 からの位置または -1 を返します。Contains/Remove は
# 1=TRUE または 0=FALSE、Add/Insert/Set/RemoveAt/Clear は Unit、ToArray は新しい Array を返します。

Option Explicit On
Function NextIndex(ByRef calls)
    calls += 1
    Return 0
End Function
Sub Bump(ByRef value)
    value += 1
End Sub
Sub Main()
    # NextIndex は一度だけ実行され、calls=1、添字は 0。Bump が 5 を 6 にします。Contains(6)=TRUE、IndexOf(6)=0、Item(0) は
    # 6。Main は Integer 601 を返します。

    Var items = List()
    items.Add(5)
    Var calls = 0
    Bump(items[NextIndex(calls)])
    If items.Contains(6) AndAlso items.IndexOf(6) = 0 Then
        Return items.Item(0)*100 + calls
    End If
    Return -1
End Sub
```

**パラメーターと実行の説明:**

- NextIndex は一度だけ実行され、calls=1、添字は 0。Bump が 5 を 6 にします。Contains(6)=TRUE、IndexOf(6)=0、Item(0) は 6。Main は Integer 601 を返します。

---

[ru](API-List) · [en](API-List-en) · [uk](API-List-uk) · [de](API-List-de) · [fr](API-List-fr) · [it](API-List-it) · [es](API-List-es) · [zh-tw](API-List-zh-tw) · [ja](API-List-ja) · [ko](API-List-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
