# UO.InfoFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

保存された AddFindList 定義をクライアントのローカル ログに出力します。ルールを追加または削除した後に、名前、順序、type および hue を確認するのに役立ちます。 Does not show objects found in the world.

## 正確な構文

```text
UO.InfoFindList() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit: 戻り値はありません。呼び出しを変数に割り当てたり、TRUE/1 に対してテストしたりしないでください。定義の状態は、UO.InfoFindList() によって推論できます。検索自体は、UO.FindList() を介して個別に起動されます。

## 動作

- Does not accept arguments;現在の runtime のすべてのセットを 1 行に出力します。
- AddFindList が 2 つの引数を指定して呼び出された場合、エントリ list|type|color には色がありません。 " | " is used between records. Numeric literals are displayed in decimal text; the order corresponds to addition.
- FindList は実行されず、FindItem/FindCount は変更されません。空のストアの場合、空の文字列がメッセージ チャネルに渡されます。これは、明示的な「リストが空です」というメッセージではありません。
- 定義は、指定されたスクリプト状態 runtime にあります。独立した他の runtime には独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。セットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、受信済みの FindItem/FindCount/GetFoundItems はクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は "3821" として保存され、文字列 "0x0EED" は "0x0EED" として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを正確に比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteLegacyManualAlias

グループ AddFindList から " | " の保存された行を接続します。

受信したテキストは SystemMessage に送信されます。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SystemMessage

systemMessageColor を使用して bridge.Print 経由でテキストを送信します。

FontColor は別のコマンド UO.UOAMessage によって使用されます。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SystemMessage`.

検索結果の機械処理には、InfoFindList テキスト解析ではなく GetFoundItems を使用します。


## 使用例

### 作成したルールを確認する

```vb
SUB BuildLoot()
    # セットのみをクリアすると、再度呼び出されたときに重複が防止されます。
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**パラメーターと実行の説明:**

- このために、行 loot|3821|-1 | を設定します。 loot|3962|-1: 3821 = 0x0EED、3962 = 0x0F7A。これは見つかったアイテムの serial ではなく、type です。

### 削除前と削除後の定義を比較する

```vb
SUB Main()
    UO.ClearFindList("check")
    UO.AddFindList("check", 0x0EED, 0)
    UO.AddFindList("check", 0x0EED, 0x0044)
    UO.Print("Before:")
    # たとえ世界にそのようなものがないとしても、定義はここで導き出されます。
    UO.InfoFindList()
    UO.DeleteFindList("check", 0x0EED, 0x0044)
    UO.Print("After:")
    UO.InfoFindList()
END SUB
```

**パラメーターと実行の説明:**

- 出力 Before/After では、1 色だけが削除されていることがわかります。他の名前付きセットが存在する場合は、それらも表示されます。

### ルールと物事の実際の存在を区別する

```vb
SUB Main()
    UO.ClearFindList("stock")
    UO.AddFindList("stock", 0x0EED)
    # 最初にルールの説明があり、次にバックパック内の個別の検索が行われます。
    UO.InfoFindList()
    VAR first = UO.FindList("stock", "backpack")
    IF first = "" THEN
        UO.Print("Rule exists, but no matching item is loaded")
    ELSE
        UO.Print("Objects: " + CStr(UO.FindCount()))
        UO.Print("Units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- stock|3821 という行の存在はルールを確認しますが、金の存在は確認しません。検索が成功すると、数量 serial と単位の合計が読み取られます。

---

[ru](API-UO-InfoFindList) · [en](API-UO-InfoFindList-en) · [uk](API-UO-InfoFindList-uk) · [de](API-UO-InfoFindList-de) · [fr](API-UO-InfoFindList-fr) · [it](API-UO-InfoFindList-it) · [es](API-UO-InfoFindList-es) · [zh-tw](API-UO-InfoFindList-zh-tw) · [ja](API-UO-InfoFindList-ja) · [ko](API-UO-InfoFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
