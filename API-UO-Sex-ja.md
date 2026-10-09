# UO.Sex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントモデルから性別と人種のコードを読み取ります。

## 正確な構文

```text
UO.Sex() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer - 互換性コード: 0=human male、1=human female、2=elf male、3=elf female、 4=gargoyle male、5=gargoyle female。キャラクターなしの0もありますので、Exists(self)の在庫状況をご確認ください。これは単純な Boolean female ではありません。

## 動作

- 受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

クライアントモデルから性別と人種のコードを読み取ります。

登録フォーム:
```text
UO.Sex() -> Any
```

受信済みのローカルデータを読み込みます。このリクエストは status をオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。

テストされたフラグメント C#:
```csharp
case "sex": return new InjectionValue(bridge.Sex);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Integer - 互換性コード: 0=human male、1=human female、2=elf male、3=elf female、 4=gargoyle male、5=gargoyle female。キャラクターなしの0もありますので、Exists(self)の在庫状況をご確認ください。これは単純な Boolean female ではありません。


## 使用例

### キャラクターの現在の値を表示します

```vb
# キャラクターの現在の値を表示します
#
# クライアントモデルから性別と人種のコードを読み取ります。
#
# Integer - 互換コード: 0=human male、1=human female、2=elf male、3=elf female、 4=gargoyle
# male、5=gargoyle female。キャラクターなしの0もありますので、Exists(self)の在庫状況をご確認ください。
# これは単純な Boolean female ではありません。

SUB Main()
    # 引数なしの呼び出しは、self を参照します。性別と人種コードは value に格納されます。
    # STR は数値を変換して出力しますが、結果の意味は変わりません。

    VAR value = UO.Sex()
    UO.Print('Sex: ' + STR(value))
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
# Integer - 互換コード: 0=human male、1=human female、2=elf male、3=elf female、 4=gargoyle
# male、5=gargoyle female。キャラクターなしの0もありますので、Exists(self)の在庫状況をご確認ください。
# これは単純な Boolean female ではありません。

SUB Main()
    # 値は引数なしで 1 回読み取られます。計算に使用される性別と人種コードを示します
    # または状態。
    # 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。フィールドセーブサーバー
    # 上記の単位と制限事項。

    VAR value = UO.Sex()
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
# Integer - 互換コード: 0=human male、1=human female、2=elf male、3=elf female、 4=gargoyle
# male、5=gargoyle female。キャラクターなしの0もありますので、Exists(self)の在庫状況をご確認ください。
# これは単純な Boolean female ではありません。

SUB Main()
    # 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) はミリ秒単位で一時停止を与えます
    # 写真の間。
    # 性別と人種コードの変更を比較します。例は世界を何も変えず、待ちません
    # 無限に。この 1 秒以内のイベントは見逃される可能性があります。

    VAR before = UO.Sex()
    WAIT(1000)
    VAR after = UO.Sex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 引数なしの両方の呼び出しは、現在の値を読み取ります。 WAIT(1000) は、スナップショット間にミリ秒単位の一時停止を与えます。
- 性別と人種コードの変更を比較します。例は世界を変えることはなく、無限に待つこともありません。この 1 秒以内のイベントは見逃される可能性があります。

---

[ru](API-UO-Sex) · [en](API-UO-Sex-en) · [uk](API-UO-Sex-uk) · [de](API-UO-Sex-de) · [fr](API-UO-Sex-fr) · [it](API-UO-Sex-it) · [es](API-UO-Sex-es) · [zh-tw](API-UO-Sex-zh-tw) · [ja](API-UO-Sex-ja) · [ko](API-UO-Sex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
