# UO.Direction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントモデルからキャラクターの方向を読み取ります。

## 正確な構文

```text
UO.Direction() -> Integer
```

## パラメーター

引数はありません。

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

#### 2. GetDir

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
    VAR value = UO.Direction()
    UO.Print('Direction: ' + STR(value))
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
    VAR value = UO.Direction()
    IF value = 2 THEN
        UO.Print('Facing east')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 値は引数なしで 1 回読み取られます。キャラクターの方向は、表示される計算または条件に使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

### 変化を1秒で確認

```vb
# 変化を1秒で確認
#
# クライアントモデルからキャラクターの方向を読み取ります。
#
# Integer - ランニングビットなしの mobile 方向: 0=N、1=NE、2=E、3=SE、4=S、5=SW、 6=W、7=NW。未知の mobile の場合、戻り値は 0
# であり、これは北を意味します。

SUB Main()
    # 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) は、スナップショット間にミリ秒単位の一時停止を与えます。
    # 比較した変更点: キャラクターの方向。例は世界を変えることはなく、無限に待つこともありません。この 1 秒以内のイベントは見逃される可能性があります。

    # 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) は、スナップショット間にミリ秒単位の一時停止を与えます。
    VAR before = UO.Direction()
    WAIT(1000)
    VAR after = UO.Direction()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) は、スナップショット間にミリ秒単位の一時停止を与えます。
- 比較した変更点: キャラクターの方向。例は世界を変えることはなく、無限に待つこともありません。この 1 秒以内のイベントは見逃される可能性があります。

---

[ru](API-UO-Direction) · [en](API-UO-Direction-en) · [uk](API-UO-Direction-uk) · [de](API-UO-Direction-de) · [fr](API-UO-Direction-fr) · [it](API-UO-Direction-it) · [es](API-UO-Direction-es) · [zh-tw](API-UO-Direction-zh-tw) · [ja](API-UO-Direction-ja) · [ko](API-UO-Direction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
