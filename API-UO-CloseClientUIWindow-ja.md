# UO.CloseClientUIWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

特定のオブジェクトの指定されたタイプのローカル クライアント ウィンドウを閉じます。たとえば、キャラクターの紙人形、ステータス、バックパックのウィンドウを削除できます。このコマンドはゲーム クライアントを閉じず、サーバー gump のボタンに応答しません。

## 正確な構文

```text
UO.CloseClientUIWindow(UIWindowType:Any, ID:Any) -> Unit
```

## パラメーター

- `UIWindowType` — 必須の数値ウィンドウコード: 0 - paperdoll (装備)、1 - キャラクターステータス、2 - プロフィール、3 - コンテナ。これは 4 つのコードの別のリストであり、本体の graphic/type やサーバー gump の ID ではありません。他の番号ではウィンドウが見つかりません。
- `ID` — ウィンドウが属するオブジェクトの Serial: タイプ 0..2 の文字の self/serial、タイプ 3 のコンテナの backpack/serial。数値、hex 文字列、または解決可能なオブジェクト エイリアスを受け入れます。これはリスト InfoGumps のウィンドウ番号ではありません。不明なオブジェクトのエイリアスは 0 に変換されます。

## 戻り値

Unit - 値なし。呼び出しは、VAR result = および IF UO.CloseClientUIWindow(...) を使用せずに、別の行に記述されます。適切な開いているウィンドウがない場合は、何も起こりません。コマンドは TRUE/FALSE を返しません。

## 動作

- 両方のパラメータが必要です。ウィンドウクラスとLocalSerialの両方が比較されます。 (3、self) で呼び出すことはバックパックを意味するものではありません。バックパックには backpack が必要です。
- バイパスは、まだ破棄されていないこのタイプの開いているウィンドウ/serial に影響します。ゲーム スレッド上で一致するすべてのウィンドウが閉じられます。残りのウィンドウは開いたままになります。
- インターフェイスが閉じても、アイテムはコンテナから削除されず、キャラクターも世界から消えません。繰り返しても問題ありません。ウィンドウがすでに閉じている場合、一致するものはありません。
- サーバーダイアログについては、[UO.CloseSimpleGump](API-UO-CloseSimpleGump-ja) と [UO.NumGumpButton](API-UO-NumGumpButton-ja) を学習してください。このコマンドのコード 0..3 はそこには適用されません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteClientApiCompatibility

ウィンドウコードとserialを変換し、bridge.CloseClientWindowを呼び出します。

ウィンドウの有無に関係なく、Unit を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CloseClientWindow

ゲーム ストリームで、同じ LocalSerial を持つ PaperDollGump、StatusGumpBase、ProfileGump、または ContainerGump を選択します。

一致ごとに、Dispose を呼び出します。サポートされていないコードはどのウィンドウにも一致しません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseClientWindow`.

BASIC 呼び出しでは、内部リターンや閉じられたウィンドウの数は発生しません。


## 使用例

### 紙人形をしまってください

```vb
SUB Main()
    # あなたのキャラクターの0 - paperdoll、self - serial。
    UO.CloseClientUIWindow(0, self)
END SUB
```

**パラメーターと実行の説明:**

- キャラクターの装備のウィンドウのみが閉じます。彼のステータス、プロフィール、バックパックは別のウィンドウのままです。

### 物を扱った後はバックパックのウィンドウを閉じます

```vb
SUB Main()
    IF UO.Connected() AndAlso UO.Exists(backpack) THEN
        # 3 - コンテナ。キャラクターのIDではなく、バックパックのIDを転送します。
        UO.CloseClientUIWindow(3, backpack)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- バックパックを開けていない場合、アクションは何も変わりません。このコマンドは項目を移動せず、結果を返しません。

### 選択したキャラクターのステータスとプロフィールを削除します

```vb
SUB CloseMobilePanels(id)
    IF id = 0 OrElse NOT UO.Exists(id) THEN
        RETURN
    END IF
    # 同じ serial ですが、窓の種類が異なります。
    UO.CloseClientUIWindow(1, id)
    UO.CloseClientUIWindow(2, id)
END SUB

SUB Main()
    # まず、ゲーム内で通常の target を持つキャラクターを選択します。
    VAR selected = ASC(UO.GetSerial("lasttarget"), 0)
    CloseMobilePanels(selected)
END SUB
```

**パラメーターと実行の説明:**

- 1 - ステータス、2 - プロフィール。選択した mobile の id ～ serial。ここで、ASC(text,0) は、文字列 serial を予備の 0 を含む数値に解析します。ユーザー プロシージャはウィンドウの存在について何も保証しません。どちらの呼び出しも Unit です。

---

[ru](API-UO-CloseClientUIWindow) · [en](API-UO-CloseClientUIWindow-en) · [uk](API-UO-CloseClientUIWindow-uk) · [de](API-UO-CloseClientUIWindow-de) · [fr](API-UO-CloseClientUIWindow-fr) · [it](API-UO-CloseClientUIWindow-it) · [es](API-UO-CloseClientUIWindow-es) · [zh-tw](API-UO-CloseClientUIWindow-zh-tw) · [ja](API-UO-CloseClientUIWindow-ja) · [ko](API-UO-CloseClientUIWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
