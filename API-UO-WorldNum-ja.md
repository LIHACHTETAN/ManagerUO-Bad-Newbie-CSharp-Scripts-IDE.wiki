# UO.WorldNum

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントモデルから現在のカード番号を読み取ります。

## 正確な構文

```text
UO.WorldNum() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer - クライアントの現在のカードのインデックス。通常は 0=Felucca、1=Trammel、2=Ilshenar、3=Malas、4=Tokuno、5=Ter Mur。ユーザーサーバーは異なるカードセットを使用する場合があります。 0 は本格的なカードであり、エラーの兆候ではありません。

## 動作

- 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

クライアントモデルから現在のカード番号を読み取ります。

登録フォーム:
```text
UO.WorldNum() -> Any
```

受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。

テストされたフラグメント C#:
```csharp
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Integer - クライアントの現在のカードのインデックス。通常は 0=Felucca、1=Trammel、2=Ilshenar、3=Malas、4=Tokuno、5=Ter Mur。ユーザーサーバーは異なるカードセットを使用する場合があります。 0 は本格的なカードであり、エラーの兆候ではありません。


## 使用例

### キャラクターの現在の値を表示します

```vb
# キャラクターの現在の値を表示します
#
# クライアントモデルから現在のカード番号を読み取ります。
#
# Integer - クライアントの現在のカードのインデックス。通常は 0=Felucca、1=Trammel、2=Ilshenar、3=Malas、
# 4=Tokuno、5=Ter Mur。ユーザーサーバーは異なるカードセットを使用する場合があります。 0 —
# 完全な地図であり、エラーの兆候ではありません。

SUB Main()
    # 引数なしの呼び出しは、self を参照します。現在のカード番号はvalueに格納されます。
    # STR は数値を変換して出力しますが、結果の意味は変わりません。

    VAR value = UO.WorldNum()
    UO.Print('WorldNum: ' + STR(value))
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの呼び出しは、self を参照します。現在のカード番号はvalueに格納されます。
- STR は数値を変換して出力しますが、結果の意味は変わりません。

### アプリケーションの検証で値を使用する

```vb
# アプリケーションの検証で値を使用する
#
# クライアントモデルから現在のカード番号を読み取ります。
#
# Integer - クライアントの現在のカードのインデックス。通常は 0=Felucca、1=Trammel、2=Ilshenar、3=Malas、
# 4=Tokuno、5=Ter Mur。ユーザーサーバーは異なるカードセットを使用する場合があります。 0 —
# 完全な地図であり、エラーの兆候ではありません。

SUB Main()
    # 値は引数なしで 1 回読み取られます。現在のカード番号が表示されています。
    # 計算とか条件とか。
    # 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。フィールドセーブサーバー
    # 上記の単位と制限事項。

    VAR value = UO.WorldNum()
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value)
    UO.Print('Land record length: ' + STR(GetArrayLength(land)))
END SUB
```

**パラメーターと実行の説明:**

- 値は引数なしで 1 回読み取られます。現在のカード番号は、表示される計算または条件に使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

### 変化を1秒で確認

```vb
# 変化を1秒で確認
#
# クライアントモデルから現在のカード番号を読み取ります。
#
# Integer - クライアントの現在のカードのインデックス。通常は 0=Felucca、1=Trammel、2=Ilshenar、3=Malas、
# 4=Tokuno、5=Ter Mur。ユーザーサーバーは異なるカードセットを使用する場合があります。 0 —
# 完全な地図であり、エラーの兆候ではありません。

SUB Main()
    # 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) はミリ秒単位で一時停止を与えます
    # 写真の間。
    # 比較される変化は現在のカードの番号です。例は世界を何も変えず、待ちません
    # 無限に。この 1 秒以内のイベントは見逃される可能性があります。

    VAR before = UO.WorldNum()
    WAIT(1000)
    VAR after = UO.WorldNum()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) は、スナップショット間にミリ秒単位の一時停止を与えます。
- 比較される変化は現在のカードの番号です。例は世界を変えることはなく、無限に待つこともありません。この 1 秒以内のイベントは見逃される可能性があります。

---

[ru](API-UO-WorldNum) · [en](API-UO-WorldNum-en) · [uk](API-UO-WorldNum-uk) · [de](API-UO-WorldNum-de) · [fr](API-UO-WorldNum-fr) · [it](API-UO-WorldNum-it) · [es](API-UO-WorldNum-es) · [zh-tw](API-UO-WorldNum-zh-tw) · [ja](API-UO-WorldNum-ja) · [ko](API-UO-WorldNum-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
