# UO.GetNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントモデルからキャラクターの評判を読み取ります。

## 正確な構文

```text
UO.GetNotoriety() -> Integer
UO.GetNotoriety(ObjID:Any) -> Any
UO.GetNotoriety(id:Integer) -> Integer
UO.GetNotoriety(id:String) -> Integer
```

## パラメーター

- `id` — 指定された単一パラメータ形式の場合のみのオプションのオブジェクト: serial 数値/hex 文字列、"self"、"lasttarget"、または名前 AddObject。これはgraphic/typeではありません。議論がなければ、自分の文字が読み取られます。別のオブジェクトを読み取る前に UO.Exists を確認してください。不明な名前ではスコープが開きません。
- `ObjID` — 指定された単一パラメータ形式の場合のみのオプションのオブジェクト: serial 数値/hex 文字列、"self"、"lasttarget"、または名前 AddObject。これはgraphic/typeではありません。議論がなければ、自分の文字が読み取られます。別のオブジェクトを読み取る前に UO.Exists を確認してください。不明な名前ではスコープが開きません。

## 戻り値

Integer - 0=unknown、1=innocent、2=ally、3=gray、4=criminal、5=enemy、 6=murderer、7=invulnerable。これはステータス コードであり、hue、karma、fame ではありません。不明な mobile は 0 になります。

## 動作

- 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. RegisterCharacterGetterAliases

クライアントモデルからキャラクターの評判を読み取ります。 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。 これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddInteger(() => bridge.GetNotoriety(bridge.Self), "Notoriety", "GetNotoriety");
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `RegisterCharacterGetterAliases`.

#### 2. GetNotoriety

`GetNotoriety` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetNotoriety`.

#### 3. GetNotoriety

`GetNotoriety` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetNotoriety` が呼び出されます。

```csharp
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetNotoriety`.

#### 4. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetNotoriety` が呼び出されます。

```csharp
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 5. GetNotoriety

`GetNotoriety` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetNotoriety`.

外部コマンドの結果: Integer - 0=unknown、1=innocent、2=ally、3=gray、4=criminal、5=enemy、 6=murderer、7=invulnerable。これはステータス コードであり、hue、karma、fame ではありません。不明な mobile は 0 になります。


## 使用例

### キャラクターの現在の値を表示します

```vb
# キャラクターの現在の値を表示します
#
# クライアントモデルからキャラクターの評判を読み取ります。
#
# Integer - 0=unknown、1=innocent、2=ally、3=gray、4=criminal、5=enemy、
# 6=murderer、7=invulnerable。これはステータス コードであり、hue、karma、fame ではありません。不明な mobile は 0 になります。

SUB Main()
    # 引数なしの呼び出しは、self を参照します。キャラクターの評判はvalueに保存されます。
    # STR は数値を変換して出力しますが、結果の意味は変わりません。

    # 引数なしの呼び出しは、self を参照します。キャラクターの評判はvalueに保存されます。
    VAR value = UO.GetNotoriety()
    UO.Print('GetNotoriety: ' + STR(value))
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの呼び出しは、self を参照します。キャラクターの評判はvalueに保存されます。
- STR は数値を変換して出力しますが、結果の意味は変わりません。

### アプリケーションの検証で値を使用する

```vb
# アプリケーションの検証で値を使用する
#
# クライアントモデルからキャラクターの評判を読み取ります。
#
# Integer - 0=unknown、1=innocent、2=ally、3=gray、4=criminal、5=enemy、
# 6=murderer、7=invulnerable。これはステータス コードであり、hue、karma、fame ではありません。不明な mobile は 0 になります。

SUB Main()
    # 値は引数なしで 1 回読み取られます。キャラクターの評判は、表示される計算または条件に使用されます。
    # 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

    # 値は引数なしで 1 回読み取られます。キャラクターの評判は、表示される計算または条件に使用されます。
    VAR value = UO.GetNotoriety()
    IF value = 3 OR value = 4 THEN
        UO.Print('Gray or criminal notoriety')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 値は引数なしで 1 回読み取られます。キャラクターの評判は、表示される計算または条件に使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

### 選択したオブジェクトのプロパティを読み取ります

```vb
# 選択したオブジェクトのプロパティを読み取ります
#
# クライアントモデルからキャラクターの評判を読み取ります。
#
# Integer - 0=unknown、1=innocent、2=ally、3=gray、4=criminal、5=enemy、
# 6=murderer、7=invulnerable。これはステータス コードであり、hue、karma、fame ではありません。不明な mobile は 0 になります。

SUB Main()
    # 単一の引数はオブジェクト lasttarget を選択します。その serial はクライアントに知られている必要があります。 Graphic/typeはここでは送信されません。
    # Exists が正であっても、別のオブジェクトのデータは不明である可能性があります。バッグ内のアイテムの座標はワールドポイントではなくコンテナの位置を取得します。

    # 単一の引数はオブジェクト lasttarget を選択します。その serial はクライアントに知られている必要があります。 Graphic/typeはここでは送信されません。
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetNotoriety('lasttarget')
        UO.Print('Selected value: ' + STR(targetValue))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 単一の引数はオブジェクト lasttarget を選択します。その serial はクライアントに知られている必要があります。 Graphic/typeはここでは送信されません。
- Exists が正であっても、別のオブジェクトのデータは不明である可能性があります。バッグ内のアイテムの座標はワールドポイントではなくコンテナの位置を取得します。

---

[ru](API-UO-GetNotoriety) · [en](API-UO-GetNotoriety-en) · [uk](API-UO-GetNotoriety-uk) · [de](API-UO-GetNotoriety-de) · [fr](API-UO-GetNotoriety-fr) · [it](API-UO-GetNotoriety-it) · [es](API-UO-GetNotoriety-es) · [zh-tw](API-UO-GetNotoriety-zh-tw) · [ja](API-UO-GetNotoriety-ja) · [ko](API-UO-GetNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
