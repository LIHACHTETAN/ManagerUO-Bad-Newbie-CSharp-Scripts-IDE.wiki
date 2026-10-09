# UO.GetSex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントモデルから性別と人種のコードを読み取ります。

## 正確な構文

```text
UO.GetSex() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer - 互換性コード: 0=human male、1=human female、2=elf male、3=elf female、 4=gargoyle male、5=gargoyle female。キャラクターなしの0もありますので、Exists(self)の在庫状況をご確認ください。これは単純な Boolean female ではありません。

## 動作

- 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. RegisterCharacterGetterAliases

クライアントモデルから性別と人種のコードを読み取ります。 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。 これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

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

AddInteger(() => bridge.Sex, "Sex", "GetSex");
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `RegisterCharacterGetterAliases`.

#### 2. Invoke

クライアントモデルから性別と人種のコードを読み取ります。 Integer - 互換性コード: 0=human male、1=human female、2=elf male、3=elf female、 4=gargoyle male、5=gargoyle female。キャラクターなしの0もありますので、Exists(self)の在庫状況をご確認ください。これは単純な Boolean female ではありません。

```csharp
public int Sex => Invoke(() => CurrentPlayer is { } player
            ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Invoke`.

外部コマンド概要：Integer - 互換コード：0=human male、1=human female、2=elf male、3=elf female、 4=gargoyle male、5=gargoyle female。キャラクターなしの0もありますので、Exists(self)の在庫状況をご確認ください。これは単純な Boolean female ではありません。


## 使用例

### キャラクターの現在の値を表示します

```vb
# キャラクターの現在の値を表示します
#
# クライアントモデルから性別と人種のコードを読み取ります。
#
# Integer - 互換性コード: 0=human male、1=human female、2=elf male、3=elf female、 4=gargoyle
# male、5=gargoyle female。キャラクターなしの0もありますので、Exists(self)の在庫状況をご確認ください。これは単純な Boolean female
# ではありません。

SUB Main()
    # 引数なしの呼び出しは、self を参照します。性別と人種コードは value に格納されます。
    # STR は数値を変換して出力しますが、結果の意味は変わりません。

    # 引数なしの呼び出しは、self を参照します。性別と人種コードは value に格納されます。
    VAR value = UO.GetSex()
    UO.Print('GetSex: ' + STR(value))
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの呼び出しは、self を参照します。性別と人種コードは value に格納されます。
- STR は数値を変換して出力しますが、結果の意味は変わりません。

### アプリケーションの検証で値を使用する

```vb
# アプリケーションの検証で値を使用する
#
# クライアントモデルから性別と人種のコードを読み取ります。
#
# Integer - 互換性コード: 0=human male、1=human female、2=elf male、3=elf female、 4=gargoyle
# male、5=gargoyle female。キャラクターなしの0もありますので、Exists(self)の在庫状況をご確認ください。これは単純な Boolean female
# ではありません。

SUB Main()
    # 値は引数なしで 1 回読み取られます。性別と人種コードは、表示される計算または条件に使用されます。
    # 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

    # 値は引数なしで 1 回読み取られます。性別と人種コードは、表示される計算または条件に使用されます。
    VAR value = UO.GetSex()
    IF value = 4 OR value = 5 THEN
        UO.Print('Gargoyle sex/race code')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 値は引数なしで 1 回読み取られます。性別と人種コードは、表示される計算または条件に使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

### 変化を1秒で確認

```vb
# 変化を1秒で確認
#
# クライアントモデルから性別と人種のコードを読み取ります。
#
# Integer - 互換性コード: 0=human male、1=human female、2=elf male、3=elf female、 4=gargoyle
# male、5=gargoyle female。キャラクターなしの0もありますので、Exists(self)の在庫状況をご確認ください。これは単純な Boolean female
# ではありません。

SUB Main()
    # 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) は、スナップショット間にミリ秒単位の一時停止を与えます。
    # 性別と人種コードの変更を比較します。例は世界を変えることはなく、無限に待つこともありません。この 1 秒以内のイベントは見逃される可能性があります。

    # 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) は、スナップショット間にミリ秒単位の一時停止を与えます。
    VAR before = UO.GetSex()
    WAIT(1000)
    VAR after = UO.GetSex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) は、スナップショット間にミリ秒単位の一時停止を与えます。
- 性別と人種コードの変更を比較します。例は世界を変えることはなく、無限に待つこともありません。この 1 秒以内のイベントは見逃される可能性があります。

---

[ru](API-UO-GetSex) · [en](API-UO-GetSex-en) · [uk](API-UO-GetSex-uk) · [de](API-UO-GetSex-de) · [fr](API-UO-GetSex-fr) · [it](API-UO-GetSex-it) · [es](API-UO-GetSex-es) · [zh-tw](API-UO-GetSex-zh-tw) · [ja](API-UO-GetSex-ja) · [ko](API-UO-GetSex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
