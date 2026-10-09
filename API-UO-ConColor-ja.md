# UO.ConColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

このスクリプト実行環境における以後のシステムメッセージの UO hue を設定します。

## 正確な構文

```text
UO.ConColor(color:Any) -> Unit
```

## パラメーター

- `color` — UO の hue であり RGB ではありません。数値または16進文字列で、下位16ビットを使います。graphic/type ではありません。例では 0x0044 を選びます。

## 戻り値

Unit：戻り値はありません。独立した行で呼び出してください。結果は True/False、serial、個数ではありません。呼び出し終了はサーバーの応答を保証しません。

## 動作

- 以後の UO.ClientPrint、UO.AddToJournal、UO.AddToSystemJournal に影響します。過去の行、プロファイルの SpeechHue、色を指定しない UO.Print は変更しません。以前の色を読む getter はないので、通常の hue は自分の変数に保存してください。
- [UO.Print](API-UO-Print-ja) · [UO.CharPrint](API-UO-CharPrint-ja) · [UO.Say](API-UO-Say-ja) · [UO.ConColor](API-UO-ConColor-ja)

### 内部関数：呼び出しから結果まで

このスクリプト実行環境における以後のシステムメッセージの UO hue を設定します。

#### 1. ConColor

UO の hue であり RGB ではありません。数値または16進文字列で、下位16ビットを使います。graphic/type ではありません。例では 0x0044 を選びます。

以後の UO.ClientPrint、UO.AddToJournal、UO.AddToSystemJournal に影響します。過去の行、プロファイルの SpeechHue、色を指定しない UO.Print は変更しません。以前の色を読む getter はないので、通常の hue は自分の変数に保存してください。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `ConColor`.

#### 2. SystemMessage

以後の UO.ClientPrint、UO.AddToJournal、UO.AddToSystemJournal に影響します。過去の行、プロファイルの SpeechHue、色を指定しない UO.Print は変更しません。以前の色を読む getter はないので、通常の hue は自分の変数に保存してください。

このスクリプト実行環境のシステム色を使います。初期値は 0x0440、UO.ConColor で変更できます。ローカル記録であり、名前はサーバー送信を意味しません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `SystemMessage`.




## 使用例

### UO.ConColor — 1

```vb
# UO.ConColor — 1
#
# このスクリプト実行環境における以後のシステムメッセージの UO hue を設定します。
#
# Unit：戻り値はありません。独立した行で呼び出してください。結果は True/False、serial、個数ではありません。呼び出し終了はサーバーの応答を保証しません。

SUB Main()
    # 0x0044 が次のシステム行の色になります。ConColor 自体は表示しません。

    UO.ConColor(0x0044)
    UO.AddToSystemJournal("Notice")
END SUB
```

**パラメーターと実行の説明:**

- 0x0044 が次のシステム行の色になります。ConColor 自体は表示しません。

### UO.ConColor — 2

```vb
# UO.ConColor — 2
#
# このスクリプト実行環境における以後のシステムメッセージの UO hue を設定します。
#
# Unit：戻り値はありません。独立した行で呼び出してください。結果は True/False、serial、個数ではありません。呼び出し終了はサーバーの応答を保証しません。

SUB Main()
    # 通常の Print は 0x03B2 のままで、AddToJournal は 0x0044 を使います。両方ともローカルメッセージです。

    UO.ConColor(0x0044)
    UO.Print("Normal Print color")
    UO.AddToJournal("System color")
END SUB
```

**パラメーターと実行の説明:**

- 通常の Print は 0x03B2 のままで、AddToJournal は 0x0044 を使います。両方ともローカルメッセージです。

### UO.ConColor — 3

```vb
# UO.ConColor — 3
#
# このスクリプト実行環境における以後のシステムメッセージの UO hue を設定します。
#
# Unit：戻り値はありません。独立した行で呼び出してください。結果は True/False、serial、個数ではありません。呼び出し終了はサーバーの応答を保証しません。

SUB Main()
    # usualHue=0x0440 は明示的に選んだ通常色で、読み取った以前の値ではありません。TRY 内では一時的に 0x0035 を使用し、FINALLY で usualHue
    # に戻すため、次の行は通常色になります。

    VAR usualHue = 0x0440
    UO.ConColor(usualHue)
    TRY
        UO.ConColor(0x0035)
        UO.AddToSystemJournal("Temporary warning")
    FINALLY
        UO.ConColor(usualHue)
    END TRY
    UO.AddToSystemJournal("Normal messages again")
END SUB
```

**パラメーターと実行の説明:**

- usualHue=0x0440 は明示的に選んだ通常色で、読み取った以前の値ではありません。TRY 内では一時的に 0x0035 を使用し、FINALLY で usualHue に戻すため、次の行は通常色になります。

---

[ru](API-UO-ConColor) · [en](API-UO-ConColor-en) · [uk](API-UO-ConColor-uk) · [de](API-UO-ConColor-de) · [fr](API-UO-ConColor-fr) · [it](API-UO-ConColor-it) · [es](API-UO-ConColor-es) · [zh-tw](API-UO-ConColor-zh-tw) · [ja](API-UO-ConColor-ja) · [ko](API-UO-ConColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
