# UO.GetDirection

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントモデルからキャラクターの方向を読み取ります。

## 正確な構文

```text
UO.GetDirection() -> Integer
UO.GetDirection(ObjID:Any) -> Any
```

## パラメーター

- `ObjID` — 指定された単一パラメータ形式の場合のみのオプションのオブジェクト: serial 数値/hex 文字列、"self"、"lasttarget"、または名前 AddObject。これはgraphic/typeではありません。議論がなければ、自分の文字が読み取られます。別のオブジェクトを読み取る前に UO.Exists を確認してください。不明な名前ではスコープが開きません。

## 戻り値

Integer - ランニングビットなしの mobile 方向: 0=N、1=NE、2=E、3=SE、4=S、5=SW、 6=W、7=NW。未知の mobile の場合、戻り値は 0 であり、これは北を意味します。

## 動作

- 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. RegisterCharacterGetterAliases

クライアントモデルからキャラクターの方向を読み取ります。 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。 これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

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

AddInteger(() => bridge.GetDir(bridge.Self), "Dir", "Direction", "GetDir", "GetDirection");
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `RegisterCharacterGetterAliases`.

#### 2. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetDir` が呼び出されます。

```csharp
case "getdirection": return new InjectionValue(bridge.GetDir(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 3. GetDir

`GetDir` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetDir`.

外部コマンドの結果: Integer - ランニングビットなしの mobile 方向: 0=N、1=NE、2=E、3=SE、4=S、 5=SW、6=W、7=NW。未知の mobile の場合、戻り値は 0 であり、これは北を意味します。


## 使用例

### キャラクターの現在の値を表示します

```vb
# キャラクターの現在の値を表示します
#
# クライアントモデルからキャラクターの方向を読み取ります。
#
# Integer - ランニングビットなしの mobile 方向: 0=N、1=NE、2=E、3=SE、4=S、5=SW、 6=W、7=NW。未知の mobile の場合、戻り値は 0
# であり、これは北を意味します。

SUB Main()
    # 引数なしの呼び出しは、self を参照します。キャラクターの方向はvalueに保存されます。
    # STR は数値を変換して出力しますが、結果の意味は変わりません。

    # 引数なしの呼び出しは、self を参照します。キャラクターの方向はvalueに保存されます。
    VAR value = UO.GetDirection()
    UO.Print('GetDirection: ' + STR(value))
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの呼び出しは、self を参照します。キャラクターの方向はvalueに保存されます。
- STR は数値を変換して出力しますが、結果の意味は変わりません。

### アプリケーションの検証で値を使用する

```vb
# アプリケーションの検証で値を使用する
#
# クライアントモデルからキャラクターの方向を読み取ります。
#
# Integer - ランニングビットなしの mobile 方向: 0=N、1=NE、2=E、3=SE、4=S、5=SW、 6=W、7=NW。未知の mobile の場合、戻り値は 0
# であり、これは北を意味します。

SUB Main()
    # 値は引数なしで 1 回読み取られます。キャラクターの方向は、表示される計算または条件に使用されます。
    # 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

    # 値は引数なしで 1 回読み取られます。キャラクターの方向は、表示される計算または条件に使用されます。
    VAR value = UO.GetDirection()
    IF value = 2 THEN
        UO.Print('Facing east')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 値は引数なしで 1 回読み取られます。キャラクターの方向は、表示される計算または条件に使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

### 選択したオブジェクトのプロパティを読み取ります

```vb
# 選択したオブジェクトのプロパティを読み取ります
#
# クライアントモデルからキャラクターの方向を読み取ります。
#
# Integer - ランニングビットなしの mobile 方向: 0=N、1=NE、2=E、3=SE、4=S、5=SW、 6=W、7=NW。未知の mobile の場合、戻り値は 0
# であり、これは北を意味します。

SUB Main()
    # 単一の引数はオブジェクト lasttarget を選択します。その serial はクライアントに知られている必要があります。 Graphic/typeはここでは送信されません。
    # Exists が正であっても、別のオブジェクトのデータは不明である可能性があります。バッグ内のアイテムの座標はワールドポイントではなくコンテナの位置を取得します。

    # 単一の引数はオブジェクト lasttarget を選択します。その serial はクライアントに知られている必要があります。 Graphic/typeはここでは送信されません。
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetDirection('lasttarget')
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

[ru](API-UO-GetDirection) · [en](API-UO-GetDirection-en) · [uk](API-UO-GetDirection-uk) · [de](API-UO-GetDirection-de) · [fr](API-UO-GetDirection-fr) · [it](API-UO-GetDirection-it) · [es](API-UO-GetDirection-es) · [zh-tw](API-UO-GetDirection-zh-tw) · [ja](API-UO-GetDirection-ja) · [ko](API-UO-GetDirection-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
