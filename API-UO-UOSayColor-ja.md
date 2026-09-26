# UO.UOSayColor

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターの通常発言をサーバーへ送信します。銀行員への依頼やペットへの命令などに使います。

## 正確な構文

```text
UO.UOSayColor(Text:Any, Color:Any) -> Unit
```

## パラメーター

- `Text` — メッセージ文字列。数値は CStr で明示的に連結します。名前や座標の自動置換はありません。引用符は文字列の区切りであり送信されません。
- `Color` — UO の hue であり RGB ではありません。数値または16進文字列で、下位16ビットを使います。graphic/type ではありません。例では 0x0044 を選びます。 プロトコル 2.0.0 以降は Unicode 発言、それ以前は ASCII 発言です。SayU は古いプロトコルに Unicode を強制しません。色を省略するとプロファイルの SpeechHue を使い、UO.UOSayColor の 0xFFFF も同じ指定です。文字列をスクリプトとして実行しません。

## 戻り値

Unit：戻り値はありません。独立した行で呼び出してください。結果は True/False、serial、個数ではありません。呼び出し終了はサーバーの応答を保証しません。

## 動作

- 接続済みのキャラクターが必要です。Basic コマンド接頭辞を解釈せず、通常発言として送信します。bank と Shadow follow me は例なのでサーバーやペット名に合わせてください。距離、権限、NPC の反応はサーバー次第です。gump を待たず、動作成功も保証しません。
- プロトコル 2.0.0 以降は Unicode 発言、それ以前は ASCII 発言です。SayU は古いプロトコルに Unicode を強制しません。色を省略するとプロファイルの SpeechHue を使い、UO.UOSayColor の 0xFFFF も同じ指定です。文字列をスクリプトとして実行しません。
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

### 内部関数：呼び出しから結果まで

接続済みのキャラクターが必要です。Basic コマンド接頭辞を解釈せず、通常発言として送信します。bank と Shadow follow me は例なのでサーバーやペット名に合わせてください。距離、権限、NPC の反応はサーバー次第です。gump を待たず、動作成功も保証しません。

#### 1. ExecuteClientApiCompatibility

メッセージ文字列。数値は CStr で明示的に連結します。名前や座標の自動置換はありません。引用符は文字列の区切りであり送信されません。

Unit：戻り値はありません。独立した行で呼び出してください。結果は True/False、serial、個数ではありません。呼び出し終了はサーバーの応答を保証しません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `ExecuteClientApiCompatibility`.

#### 2. Say

キャラクターの通常発言をサーバーへ送信します。銀行員への依頼やペットへの命令などに使います。

接続済みのキャラクターが必要です。Basic コマンド接頭辞を解釈せず、通常発言として送信します。bank と Shadow follow me は例なのでサーバーやペット名に合わせてください。距離、権限、NPC の反応はサーバー次第です。gump を待たず、動作成功も保証しません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `Say`.

#### 3. Say

UO の hue であり RGB ではありません。数値または16進文字列で、下位16ビットを使います。graphic/type ではありません。例では 0x0044 を選びます。

プロトコル 2.0.0 以降は Unicode 発言、それ以前は ASCII 発言です。SayU は古いプロトコルに Unicode を強制しません。色を省略するとプロファイルの SpeechHue を使い、UO.UOSayColor の 0xFFFF も同じ指定です。文字列をスクリプトとして実行しません。

プロジェクトのソース: `src/ClassicUO.Client/Game/GameActions.cs`; 関数 `Say`.




## 使用例

### 銀行員に依頼

```vb
# 銀行員に依頼
#
# キャラクターの通常発言をサーバーへ送信します。銀行員への依頼やペットへの命令などに使います。
#
# Unit：戻り値はありません。独立した行で呼び出してください。結果は True/False、serial、個数ではありません。呼び出し終了はサーバーの応答を保証しません。

SUB Main()
    # 送信前に Connected を確認します。bank は発言文字列で API 名ではありません。通常は近くに適切な NPC が必要です。サーバーに応じて語句を変更してください。

    IF UO.Connected() THEN
        UO.UOSayColor("bank", 0x0044)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 送信前に Connected を確認します。bank は発言文字列で API 名ではありません。通常は近くに適切な NPC が必要です。サーバーに応じて語句を変更してください。

### 名前でペットに命令

```vb
# 名前でペットに命令
#
# キャラクターの通常発言をサーバーへ送信します。銀行員への依頼やペットへの命令などに使います。
#
# Unit：戻り値はありません。独立した行で呼び出してください。結果は True/False、serial、個数ではありません。呼び出し終了はサーバーの応答を保証しません。

SUB Main()
    # petName はペット名で、ここでは Shadow です。Shadow follow me を作り、ペットに自分を追従させます。UO.Follow
    # は自分のキャラクターを動かす別の機能です。

    VAR petName = "Shadow"
    IF UO.Connected() THEN
        UO.UOSayColor(petName + " follow me", 0x0044)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- petName はペット名で、ここでは Shadow です。Shadow follow me を作り、ペットに自分を追従させます。UO.Follow は自分のキャラクターを動かす別の機能です。

### 重量超過時だけ銀行を依頼

```vb
# 重量超過時だけ銀行を依頼
#
# キャラクターの通常発言をサーバーへ送信します。銀行員への依頼やペットへの命令などに使います。
#
# Unit：戻り値はありません。独立した行で呼び出してください。結果は True/False、serial、個数ではありません。呼び出し終了はサーバーの応答を保証しません。

SUB Main()
    # RequestBankIfHeavy は接続と既知の正の重量上限を確認します。超過時だけ bank
    # を送り、要求送信を表す1を返し、それ以外は0です。これは補助関数の結果であり発言コマンドの結果ではありません。

    RETURN RequestBankIfHeavy()
END SUB

SUB RequestBankIfHeavy()
    IF NOT UO.Connected() THEN
        RETURN 0
    END IF
    VAR maximum = UO.MaxWeight()
    IF maximum <= 0 OR UO.Weight() < maximum THEN
        RETURN 0
    END IF
    UO.UOSayColor("bank", 0x0044)
    RETURN 1
END SUB
```

**パラメーターと実行の説明:**

- RequestBankIfHeavy は接続と既知の正の重量上限を確認します。超過時だけ bank を送り、要求送信を表す1を返し、それ以外は0です。これは補助関数の結果であり発言コマンドの結果ではありません。

[Русский](API-UO-UOSayColor) · [English](API-UO-UOSayColor-en) · [Українська](API-UO-UOSayColor-uk) · [Deutsch](API-UO-UOSayColor-de) · [Français](API-UO-UOSayColor-fr) · [Italiano](API-UO-UOSayColor-it) · [Español](API-UO-UOSayColor-es) · [繁體中文](API-UO-UOSayColor-zh-tw) · [日本語](API-UO-UOSayColor-ja) · [한국어](API-UO-UOSayColor-ko)
