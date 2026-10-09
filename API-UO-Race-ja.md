# UO.Race

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントモデルからキャラクターの種族を読み取ります。

## 正確な構文

```text
UO.Race() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer - クライアント モデルに応じて、1=human、2=elf、3=gargoyle。 0 はキャラクターがロードされていないことを意味します。これはbody/graphicでもserialでもありません。

## 動作

- 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

クライアントモデルからキャラクターの種族を読み取ります。

登録フォーム:
```text
UO.Race() -> Any
```

受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。

テストされたフラグメント C#:
```csharp
case "race": return new InjectionValue(bridge.Race);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Integer - クライアント モデルに応じて、1=human、2=elf、3=gargoyle。 0 はキャラクターがロードされていないことを意味します。これはbody/graphicでもserialでもありません。


## 使用例

### キャラクターの現在の値を表示します

```vb
# キャラクターの現在の値を表示します
#
# クライアントモデルからキャラクターの種族を読み取ります。
#
# Integer - クライアント モデルに応じて、1=human、2=elf、3=gargoyle。 0 はロードされていないことを意味します
# キャラクター。これはbody/graphicでもserialでもありません。

SUB Main()
    # 引数なしの呼び出しは、self を参照します。キャラクターの種族はvalueに保存されます。
    # STR は数値を変換して出力しますが、結果の意味は変わりません。

    VAR value = UO.Race()
    UO.Print('Race: ' + STR(value))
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
# Integer - クライアント モデルに応じて、1=human、2=elf、3=gargoyle。 0 はロードされていないことを意味します
# キャラクター。これはbody/graphicでもserialでもありません。

SUB Main()
    # 値は引数なしで 1 回読み取られます。キャラクターの種族は以下の計算に使用されます
    # または状態。
    # 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。フィールドセーブサーバー
    # 上記の単位と制限事項。

    VAR value = UO.Race()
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
# Integer - クライアント モデルに応じて、1=human、2=elf、3=gargoyle。 0 はロードされていないことを意味します
# キャラクター。これはbody/graphicでもserialでもありません。

SUB Main()
    # 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) はミリ秒単位で一時停止を与えます
    # 写真の間。
    # 比較した変更点: キャラクターの種族。例は世界を変えることはなく、無限に待つこともありません。
    # この 1 秒以内のイベントは見逃される可能性があります。

    VAR before = UO.Race()
    WAIT(1000)
    VAR after = UO.Race()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) は、スナップショット間にミリ秒単位の一時停止を与えます。
- 比較した変更点: キャラクターの種族。例は世界を変えることはなく、無限に待つこともありません。この 1 秒以内のイベントは見逃される可能性があります。

---

[ru](API-UO-Race) · [en](API-UO-Race-en) · [uk](API-UO-Race-uk) · [de](API-UO-Race-de) · [fr](API-UO-Race-fr) · [it](API-UO-Race-it) · [es](API-UO-Race-es) · [zh-tw](API-UO-Race-zh-tw) · [ja](API-UO-Race-ja) · [ko](API-UO-Race-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
