# UO.GetRace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントモデルからキャラクターの種族を読み取ります。

## 正確な構文

```text
UO.GetRace() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer - クライアント モデルに応じて、1=human、2=elf、3=gargoyle。 0 はキャラクターがロードされていないことを意味します。これはbody/graphicでもserialでもありません。

## 動作

- 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. RegisterCharacterGetterAliases

クライアントモデルからキャラクターの種族を読み取ります。 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。 これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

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

AddInteger(() => bridge.Race, "Race", "GetRace");
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `RegisterCharacterGetterAliases`.

#### 2. Invoke

クライアントモデルからキャラクターの種族を読み取ります。 Integer - クライアント モデルに応じて、1=human、2=elf、3=gargoyle。 0 はキャラクターがロードされていないことを意味します。これはbody/graphicでもserialでもありません。

```csharp
public int Race => Invoke(() => (int)(CurrentPlayer?.Race ?? 0));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Invoke`.

外部コマンドの結果: Integer - 1=human、2=elf、3=gargoyle (クライアント モデルに応じて)。 0 はキャラクターがロードされていないことを意味します。これはbody/graphicでもserialでもありません。


## 使用例

### キャラクターの現在の値を表示します

```vb
# キャラクターの現在の値を表示します
#
# クライアントモデルからキャラクターの種族を読み取ります。
#
# Integer - クライアント モデルに応じて、1=human、2=elf、3=gargoyle。 0
# はキャラクターがロードされていないことを意味します。これはbody/graphicでもserialでもありません。

SUB Main()
    # 引数なしの呼び出しは、self を参照します。キャラクターの種族はvalueに保存されます。
    # STR は数値を変換して出力しますが、結果の意味は変わりません。

    # 引数なしの呼び出しは、self を参照します。キャラクターの種族はvalueに保存されます。
    VAR value = UO.GetRace()
    UO.Print('GetRace: ' + STR(value))
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの呼び出しは、self を参照します。キャラクターの種族はvalueに保存されます。
- STR は数値を変換して出力しますが、結果の意味は変わりません。

### アプリケーションの検証で値を使用する

```vb
# アプリケーションの検証で値を使用する
#
# クライアントモデルからキャラクターの種族を読み取ります。
#
# Integer - クライアント モデルに応じて、1=human、2=elf、3=gargoyle。 0
# はキャラクターがロードされていないことを意味します。これはbody/graphicでもserialでもありません。

SUB Main()
    # 値は引数なしで 1 回読み取られます。表示される計算や条件にはキャラクターの種族が使用されます。
    # 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

    # 値は引数なしで 1 回読み取られます。表示される計算や条件にはキャラクターの種族が使用されます。
    VAR value = UO.GetRace()
    IF value = 3 THEN
        UO.Print('Player race is gargoyle')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 値は引数なしで 1 回読み取られます。表示される計算や条件にはキャラクターの種族が使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

### 変化を1秒で確認

```vb
# 変化を1秒で確認
#
# クライアントモデルからキャラクターの種族を読み取ります。
#
# Integer - クライアント モデルに応じて、1=human、2=elf、3=gargoyle。 0
# はキャラクターがロードされていないことを意味します。これはbody/graphicでもserialでもありません。

SUB Main()
    # 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) は、スナップショット間にミリ秒単位の一時停止を与えます。
    # 比較した変更点: キャラクターの種族。例は世界を変えることはなく、無限に待つこともありません。この 1 秒以内のイベントは見逃される可能性があります。

    # 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) は、スナップショット間にミリ秒単位の一時停止を与えます。
    VAR before = UO.GetRace()
    WAIT(1000)
    VAR after = UO.GetRace()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) は、スナップショット間にミリ秒単位の一時停止を与えます。
- 比較した変更点: キャラクターの種族。例は世界を変えることはなく、無限に待つこともありません。この 1 秒以内のイベントは見逃される可能性があります。

---

[ru](API-UO-GetRace) · [en](API-UO-GetRace-en) · [uk](API-UO-GetRace-uk) · [de](API-UO-GetRace-de) · [fr](API-UO-GetRace-fr) · [it](API-UO-GetRace-it) · [es](API-UO-GetRace-es) · [zh-tw](API-UO-GetRace-zh-tw) · [ja](API-UO-GetRace-ja) · [ko](API-UO-GetRace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
