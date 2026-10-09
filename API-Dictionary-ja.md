# Dictionary

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Dictionary() はキーと値のコレクションを作ります。返されたオブジェクトのメソッドを使います。数値キーと文字列キー、また "ore" と "Ore" は異なります。

## 正確な構文

```text
Dictionary() -> Object
Dictionary(source:Any) -> Object
```

## パラメーター

- `source` — source：省略すると空になります。List は配列または List、Dictionary は Dictionary を受け取ります。外側の容器をコピーし、入れ子の参照は共有します。

## 戻り値

生成は Object:Dictionary を返します。Item／添字／Get は値、Count はキー数を返します。ContainsKey/Remove は 1=TRUE または 0=FALSE、Add/Set/Clear は Unit、Keys/Values は新しい Array を返します。For Each はエントリーを返し、Key() がキー、Value() が値を返します。

## 動作

- index / key：List の位置は 0 からの整数値です。Insert は Count() も許可します。Dictionary のキーは文字列または有限数です。数値 1 と 1.0 は同じキー、文字列 "1" は別です。
- value：初期化済み Basic 値です。配列やコレクションも含みます。Unit は保存できません。数値、大小文字を区別する文字列、配列／オブジェクトの参照同一性で比較します。
- fallback：キーがなければ Get はこの代替値を返し、挿入しません。fallback の式を含むすべての引数はメソッド呼び出し前に評価します。
- Add は既存キーを上書きせず拒否します。Set／添字代入は作成または置換、Item／添字読み取りには既存キーが必要で、Get は代替値を指定できます。Remove は不在なら 0、Clear は全削除です。
- NaN、無限大、配列、オブジェクト、Unit はキーに使えません。キーの順序は未規定です。各エントリーは自身のペアを保持し、次の反復へ進んでも変わりません。
- Keys/Values は浅いスナップショットです。削除や置換には Keys() を反復し、辞書を直接反復するとエントリーオブジェクトを得ます。
- 直接 For Each 中に Set を含む変更を行うと、次のステップで捕捉可能なエラーになります。Try/Finally は通常どおり終了処理します。失敗した変更は元のデータを保ちます。
- 別名と ByVal 引数はコレクションを共有します。コピーやスナップショットは外側だけを複製します。添字付き ByRef と複合代入は容器／キーを一度評価し、変数を置換しても書き戻し先は変わりません。
- ローカルのスクリプトデータです。メソッドはゲーム内アイテムを動かさず、ネットワークも使いません。一つの要素として格納したスタックは一つの位置を占めます。

### 内部関数: パラメータ、状態、および実際の実装

Dictionary の作成と、その後の例からのオブジェクト メソッドへの明示的な呼び出しが分析されます。コンストラクターは空の辞書を作成するか、エントリをコピーします。 Add とインデックス付き GetAt は、結果のオブジェクトに対して別々の操作で実行されます。

#### 1. BasicDictionary

Dictionary() はキー→値の辞書を作成します。受信したオブジェクトに対してメソッドが呼び出されます。数字キーとテキストキーは異なります。 "ore" と "Ore" は別のキーです。 index / key: 位置 List は、0 からの整数値です。 Insert では Count() も許可されます。キー Dictionary - テキストまたは最後の番号。数値 1 と 1.0 は 1 つのキーであり、文字列 "1" は別のキーです。 value: Basic の初期化された値 (配列とネストされたコレクションを含む)。 Unitは収納できません。数値、大文字と小文字を区別するテキスト、または配列/オブジェクト参照の ID が比較されます。 fallback: Get は、キーがない場合、キーを追加せずにこの値を返します。式 fallback を含むすべての引数は、メソッドが呼び出される前に評価されます。 Add は既存のキーを上書きしませんが、エラーが生成されます。 Set とキー入力により、値が追加または置換されます。 Item/index にはキーが必要ですが、Get ではフォールバック値が許可されます。キーがない場合、Remove は 0 を返します。 Clear は辞書をクリアします。 NaN、無限大、配列、オブジェクト、および Unit はキーとして使用できません。キーの順序は保証されません。各検索エントリは独自のペアを保存します。保存されたレコードは次の反復では変更されません。 Keys/Values は浅いコピーを返します。反復時に削除/置換するには、Keys(); を使用します。 For Each は、辞書自体を使用してレコード オブジェクトを生成します。 Set を含む、即時 For Each 中にコレクションを変更すると、次のステップでキャッチ可能なエラーが発生します。 Try/Finally は正常に終了します。変更が失敗しても、元のデータは保持されます。 ByVal のエイリアスと引数は、共通のコレクションを共有します。コピー コンストラクターとスナップショットは、外側のコンテナーのみをコピーします。インデックス付き ByRef と複合割り当てはコンテナ/キーを 1 回評価します。変数を置き換えても書き込みはリダイレクトされません。これはローカル スクリプト データです。このメソッドはゲーム内のアイテムを転送したり、ネットワークにアクセスしたりしません。 1 つの要素によって格納されるスタックは、1 つのリスト位置を占有します。

```csharp
private static InjectionObject BasicDictionary() => new DictionaryObject();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `BasicDictionary`.

#### 2. BasicDictionary

`BasicDictionary` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
private static InjectionObject BasicDictionary(InjectionValue source) => new DictionaryObject(source);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `BasicDictionary`.

#### 3. DictionaryObject

`DictionaryObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
internal DictionaryObject() : base("Dictionary")
        {
            Register(new NativeSubrutineDefinition("Add", (Action<InjectionValue, InjectionValue>)Add));
            Register(new NativeSubrutineDefinition("Item", (Func<InjectionValue, InjectionValue>)GetAt));
            Register(new NativeSubrutineDefinition("Set", (Action<InjectionValue, InjectionValue>)SetAt));
            Register(new NativeSubrutineDefinition("Get", (Func<InjectionValue, InjectionValue, InjectionValue>)Get));
            Register(new NativeSubrutineDefinition("Count", (Func<int>)Count));
            Register(new NativeSubrutineDefinition("ContainsKey", (Func<InjectionValue, int>)ContainsKey));
            Register(new NativeSubrutineDefinition("Remove", (Func<InjectionValue, int>)Remove));
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Keys", (Func<InjectionValue[]>)Keys));
            Register(new NativeSubrutineDefinition("Values", (Func<InjectionValue[]>)Values));
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; 機能 `DictionaryObject`.

#### 4. DictionaryObject

`DictionaryObject` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。エラー分岐は StatementFailedException をスローします: 条件はコードで指定されます。

```csharp
internal DictionaryObject(InjectionValue source) : this()
        {
            if (!(source.Object is DictionaryObject dictionary))
                throw new StatementFailedException("Dictionary(source) requires a Dictionary.");
            lock (dictionary.gate)
                foreach (var entry in dictionary.items) items.Add(entry.Key, entry.Value);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; 機能 `DictionaryObject`.

#### 5. Add

`Add` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。エラー分岐は StatementFailedException をスローします: 条件はコードで指定されます。

```csharp
public void Add(InjectionValue key, InjectionValue value)
        {
            CollectionArguments.Key(key);
            CollectionArguments.Value(value);
            lock (gate)
            {
                if (items.ContainsKey(key)) throw new StatementFailedException($"Dictionary already contains key '{key}'.");
                items.Add(key, value);
                version++;
            }
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; 機能 `Add`.

#### 6. GetAt

`GetAt` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。エラー分岐は StatementFailedException をスローします: 条件はコードで指定されます。

```csharp
public InjectionValue GetAt(InjectionValue key)
        {
            CollectionArguments.Key(key);
            lock (gate)
            {
                if (items.TryGetValue(key, out var value)) return value;
                throw new StatementFailedException($"Dictionary key '{key}' was not found.");
            }
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; 機能 `GetAt`.

外部コマンドの結果: コンストラクターは Object:Dictionary を返します。 Item、読み取りインデックスと Get 戻り値。 Count — キーの数。 ContainsKey/Remove は、1=TRUE または 0=FALSE を返します。 Add/Set/Clear は Unit を返します。 Keys/Values - 新しい Array。 For Each はレコードを生成します。 Key() はキーを返し、Value() は値を返します。


## 使用例

### キー型と代替値

```vb
# キー型と代替値
#
# Dictionary() はキーと値のコレクションを作ります。返されたオブジェクトのメソッドを使います。数値キーと文字列キー、また "ore" と "Ore" は異なります。
#
# 生成は Object:Dictionary を返します。Item／添字／Get は値、Count はキー数を返します。ContainsKey/Remove は 1=TRUE または
# 0=FALSE、Add/Set/Clear は Unit、Keys/Values は新しい Array を返します。For Each はエントリーを返し、Key() がキー、Value()
# が値を返します。

Option Explicit On
Sub Main()
    # "ore" は 5 から 8 になります。数値キー 1 は 2、文字列キー "1" は 3 を格納。Get("wood",7) は挿入せず 7 を返します。Main は
    # 8*100+2*10+3+7、Integer 830 を返します。

    Var values = Dictionary()
    values.Add("ore", 5)
    values.Set("ore", 8)
    values[1] = 2
    values["1"] = 3
    Return values.Item("ore")*100 + values[1]*10 + values["1"] + values.Get("wood", 7)
End Sub
```

**パラメーターと実行の説明:**

- "ore" は 5 から 8 になります。数値キー 1 は 2、文字列キー "1" は 3 を格納。Get("wood",7) は挿入せず 7 を返します。Main は 8*100+2*10+3+7、Integer 830 を返します。

### エントリー、スナップショット、削除

```vb
# エントリー、スナップショット、削除
#
# Dictionary() はキーと値のコレクションを作ります。返されたオブジェクトのメソッドを使います。数値キーと文字列キー、また "ore" と "Ore" は異なります。
#
# 生成は Object:Dictionary を返します。Item／添字／Get は値、Count はキー数を返します。ContainsKey/Remove は 1=TRUE または
# 0=FALSE、Add/Set/Clear は Unit、Keys/Values は新しい Array を返します。For Each はエントリーを返し、Key() がキー、Value()
# が値を返します。

Option Explicit On
Sub Main()
    # 二つの値の合計は 5。Keys() により反復中も削除できます。copied は ore=2、snapshot は二つの値を保持。Clear 後は Count()=0。Main は
    # 5*100+2*10+2+0、Integer 522 を返します。

    Var values = Dictionary()
    values.Add("ore", 2)
    values.Add("wood", 3)
    Var copied = Dictionary(values)
    Var snapshot = values.Values()
    Var total = 0
    For Each entry In values
        If values.ContainsKey(entry.Key()) Then
            total += entry.Value()
        End If
    Next
    For Each key In values.Keys()
        values.Remove(key)
    Next
    values.Clear()
    Return total*100 + copied["ore"]*10 + GetArrayLength(snapshot) + values.Count()
End Sub
```

**パラメーターと実行の説明:**

- 二つの値の合計は 5。Keys() により反復中も削除できます。copied は ore=2、snapshot は二つの値を保持。Clear 後は Count()=0。Main は 5*100+2*10+2+0、Integer 522 を返します。

### 重複キーの処理

```vb
# 重複キーの処理
#
# Dictionary() はキーと値のコレクションを作ります。返されたオブジェクトのメソッドを使います。数値キーと文字列キー、また "ore" と "Ore" は異なります。
#
# 生成は Object:Dictionary を返します。Item／添字／Get は値、Count はキー数を返します。ContainsKey/Remove は 1=TRUE または
# 0=FALSE、Add/Set/Clear は Unit、Keys/Values は新しい Array を返します。For Each はエントリーを返し、Key() がキー、Value()
# が値を返します。

Option Explicit On
Sub Main()
    # 最初の Add が ore=4 を保存。二回目の値 7 はエラーとなり Catch が caught=1 にします。元の ore=4 は残ります。Main は 4*10+1、Integer
    # 41 を返します。

    Var values = Dictionary()
    values.Add("ore", 4)
    Var caught = 0
    Try
        values.Add("ore", 7)
    Catch problem
        caught = 1
    End Try
    Return values["ore"]*10 + caught
End Sub
```

**パラメーターと実行の説明:**

- 最初の Add が ore=4 を保存。二回目の値 7 はエラーとなり Catch が caught=1 にします。元の ore=4 は残ります。Main は 4*10+1、Integer 41 を返します。

---

[ru](API-Dictionary) · [en](API-Dictionary-en) · [uk](API-Dictionary-uk) · [de](API-Dictionary-de) · [fr](API-Dictionary-fr) · [it](API-Dictionary-it) · [es](API-Dictionary-es) · [zh-tw](API-Dictionary-zh-tw) · [ja](API-Dictionary-ja) · [ko](API-Dictionary-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
