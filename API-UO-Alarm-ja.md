# UO.Alarm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

単語 Alarm をローカル syslog ClassicUO に出力します。スクリプト内の条件の発生に関するメモとして使用します。

## 正確な構文

```text
UO.Alarm() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 値なし。別行で実行してください。これは、Boolean ではなく、ユーザーがメッセージを見たという確認でもありません。

## 動作

- パラメーターのない形式 UO.Alarm() のみが登録されます。独自のテキストの場合は、UO.Print(text) を使用します。
- このコマンドは、サウンドの再生、アイコンの点滅、またはウィンドウのアクティブ化を行いません。メッセージはローカルに残ります。ゲーム チャットには送信されません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteClientApiCompatibility

alarm を選択し、SystemMessage("Alarm") を呼び出します。

SystemMessage は文字列をクライアント bridge に送信し、Unit を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

利用可能な登録構文を確認してください。内部ハンドラーは引数を読み取ることができますが、フォーム Alarm(text) は登録されていないため、呼び出すことができません。


## 使用例

### 日記にマークを付けてください

```vb
# 日記にマークを付けてください
#
# 単語 Alarm をローカル syslog ClassicUO に出力します。スクリプト内の条件の発生に関するメモとして使用します。
#
# Unit - 値なし。別行で実行してください。これは、Boolean ではなく、ユーザーがメッセージを見たという確認でもありません。

SUB Main()
    # パラメータはありません。 Alarm という単語がシステム ログに表示されます。

    # パラメータはありません。 Alarm という単語がシステム ログに表示されます。
    UO.Alarm()
END SUB
```

**パラメーターと実行の説明:**

- パラメータはありません。 Alarm という単語がシステム ログに表示されます。

### 体力が低下したときに警告する

```vb
# 体力が低下したときに警告する
#
# 単語 Alarm をローカル syslog ClassicUO に出力します。スクリプト内の条件の発生に関するメモとして使用します。
#
# Unit - 値なし。別行で実行してください。これは、Boolean ではなく、ユーザーがメッセージを見たという確認でもありません。

SUB Main()
    # Alarm にはテキスト パラメータがありません。 Life は数値 HP を返します。 Print は理由の明確な説明を追加します。

    # キャラクターの現在の健康状態をしきい値 30 HP と比較します。
    IF UO.Life() < 30 THEN
        UO.Alarm()
        UO.Print("Health is below 30")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Alarm にはテキスト パラメータがありません。 Life は数値 HP を返します。 Print は理由の明確な説明を追加します。

### 検索結果にマークを付ける

```vb
# 検索結果にマークを付ける
#
# 単語 Alarm をローカル syslog ClassicUO に出力します。スクリプト内の条件の発生に関するメモとして使用します。
#
# Unit - 値なし。別行で実行してください。これは、Boolean ではなく、ユーザーがメッセージを見たという確認でもありません。

SUB Main()
    # 0x0EED - ゴールドタイプ、-1 - 任意のカラー、backpack - バックパック。 Alarm は、serial
    # が見つかった場合にのみ呼び出されます。このような呼び出しをすぐにループに入れないでください。

    # 0x0EED - ゴールドタイプ、-1 - 任意のカラー、backpack - バックパック。 Alarm は、serial が見つかった場合にのみ呼び出されます。このような呼び出しをすぐにループに入れないでください。
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.Alarm()
        UO.Print("Gold stack found: " + CStr(item))
    ELSE
        UO.Print("No gold stack in the loaded backpack")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0x0EED - ゴールドタイプ、-1 - 任意のカラー、backpack - バックパック。 Alarm は、serial が見つかった場合にのみ呼び出されます。このような呼び出しをすぐにループに入れないでください。

---

[ru](API-UO-Alarm) · [en](API-UO-Alarm-en) · [uk](API-UO-Alarm-uk) · [de](API-UO-Alarm-de) · [fr](API-UO-Alarm-fr) · [it](API-UO-Alarm-it) · [es](API-UO-Alarm-es) · [zh-tw](API-UO-Alarm-zh-tw) · [ja](API-UO-Alarm-ja) · [ko](API-UO-Alarm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
