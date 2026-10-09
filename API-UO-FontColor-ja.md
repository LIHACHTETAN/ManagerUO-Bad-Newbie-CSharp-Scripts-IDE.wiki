# UO.FontColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

このスクリプトの後続のローカル UO.UOAMessage の hue を設定します。キャラクターの音声の色、通常の UO.Print、InfoFindList、または IDE のテーマは変更しません。

## 正確な構文

```text
UO.FontColor(color:Any) -> Unit
```

## パラメーター

- `color` — 必須の数値インデックス hue 0..65535 (たとえば、0x0044)。これはRGBではありません。内部には Integer が格納され、出力が ushort に変換されると、 -1 はリセットを意味せず、65535 になります。新しい runtime の開始値は 0x03B2 です。引数のない形式は存在しません。

## 戻り値

Unit: 結果なし、古い色または成功のサイン。後で設定を元に戻すには、選択した hue をスクリプト変数に保存します。

## 動作

- state.FontColor のみを変更し、メッセージの出力やネットワーク パケットの送信は行いません。
- 同じ runtime 内の次の FontColor まで有効です。別の独立したスクリプトには独自の状態があります。 UO.Print(text,color) は色を直接設定し、FontColor を読み取りません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteLegacyManualAlias

FontColor は数値を state.FontColor に格納します。 UOAMessage はそれを読み取り、テキストを bridge.Print に渡します。

この設定は現在の runtime に属します。両方のコマンド Unit の結果。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Print

オーバーロード Print(color,msg) は、色を 16 ビット hue にします。

これはクライアントのローカル出力であり、キャラクターのサーバー音声ではありません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Print`.

#### 3. PrintClientMessage

テキストを標準の最終行/ログに送信し、メッセージを IDE 出力に複製します。

IDE にエントリが存在すること自体は、実際のレンダリング カラーを検証するものではありません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PrintClientMessage`.

状態を変更しない 1 つのメッセージの場合、UO.Print(text,color) を使用できます。


## 使用例

### 在庫アラートを強調表示する

```vb
SUB Main()
    # Hue は、このスクリプト内で次の UOAMessage によってのみ使用されます。
    UO.FontColor(0x0021)
    VAR first = UO.FindList("0x0EED", "backpack")
    IF first = "" THEN
        UO.UOAMessage("No gold in the loaded backpack")
    ELSE
        UO.UOAMessage("Gold units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0x0021 — インデックス hue;最終的な色合いはクライアントの hues ファイルによって異なります。メッセージはローカルで表示されます。それはキャラクターによって話されるものではありません。

### 一般的な色の届出手順

```vb
SUB Main()
    Notice("Supplies checked", 0x0044)
    Notice("Restock needed", 0x0021)
END SUB

SUB Notice(text, hue)
    # hue - カラー インデックス、text - サーバー上の音声ではなく、ローカル メッセージ。
    UO.FontColor(hue)
    UO.UOAMessage(text)
END SUB
```

**パラメーターと実行の説明:**

- 完全な Notice はテキストと hue を受け入れます。最後にインストールされた hue は、この runtime の次の UOAMessage のために残ります。ここで読み取るための組み込みの FontColor() はありません。

### 既知の基本色に戻す

```vb
SUB Main()
    VAR baseHue = 0x03B2
    TRY
        UO.FontColor(0x0021)
        UO.UOAMessage("Check the route before moving")
    FINALLY
        # これは特定の基本設定であり、前の色の読み取り値ではありません。
        UO.FontColor(baseHue)
    END TRY
    UO.UOAMessage("Ready")
    UO.Print("Regular Print keeps its own color")
END SUB
```

**パラメーターと実行の説明:**

- 0x03B2 は、新しい runtime の FontColor の初期値です。 Finally は、通常の完了/エラー処理に基づいて選択されたものを正確に返します。不明な以前の値は復元されません。

---

[ru](API-UO-FontColor) · [en](API-UO-FontColor-en) · [uk](API-UO-FontColor-uk) · [de](API-UO-FontColor-de) · [fr](API-UO-FontColor-fr) · [it](API-UO-FontColor-it) · [es](API-UO-FontColor-es) · [zh-tw](API-UO-FontColor-zh-tw) · [ja](API-UO-FontColor-ja) · [ko](API-UO-FontColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
