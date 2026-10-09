# UO.UOAMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

hue を UO.FontColor に設定して、ローカル メッセージを ClassicUO に出力します。インベントリ、ルートステータス、ステージ完了に関するスクリプト通知に適しています。

## 正確な構文

```text
UO.UOAMessage(text:Any) -> Unit
```

## パラメーター

- `text` — 必須のテキスト。 Any は文字列に変換されます。複合メッセージの場合は、行と CStr(number) を使用します。宛先やネットワーク チャネルのオプションはありません。空行は操作の成功を示すものではありません。

## 戻り値

Unit: テキスト、ログ インデックス、または TRUE/FALSE を返しません。この呼び出しではローカル出力が実行されます。表示確認は返されません。

## 動作

- 現在の runtime、元々は 0x03B2 の state.FontColor を使用します。記録は、IDE 出力に加えて、下部のメッセージ領域とクライアント ログを経由します。
- サーバーに音声を送信したり、ポップアップ ウィンドウを表示したり、他のプレーヤーにメッセージを送信したりしません。通常のUO.Printには独自のカラーがございます。
- state.FontColor を変更せずに 1 つのメッセージの色を指定するには、UO.Print(text,color) を使用できます。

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

[ru](API-UO-UOAMessage) · [en](API-UO-UOAMessage-en) · [uk](API-UO-UOAMessage-uk) · [de](API-UO-UOAMessage-de) · [fr](API-UO-UOAMessage-fr) · [it](API-UO-UOAMessage-it) · [es](API-UO-UOAMessage-es) · [zh-tw](API-UO-UOAMessage-zh-tw) · [ja](API-UO-UOAMessage-ja) · [ko](API-UO-UOAMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
