# irodori-v5-split-dict

[Irodori-TTS](https://github.com/Aratako/Irodori-TTS) v5 専用の語彙分割辞書です。
v5 が 1 トークンのままではうまく言えない語と、言えるようになる分け方をまとめています。

v5 のトークナイザ（[sbintuitions/modernbert-ja-310m](https://huggingface.co/sbintuitions/modernbert-ja-310m)）は、
「労働基準監督署」「キン肉マン」のような語を丸ごと 1 トークンにします。学習データにほとんど出てこないトークンは
読みが崩れやすいので、その語だけを短いトークンに分けて渡します。

```
キン肉マン → キン | 肉 | マン
```

## 収録語

1,644 語（日本語 1,206 語、英字の語 438 語。2026-12-27 時点）

人が耳で確かめたのは一部で、多くは音声認識（ASR）の判定で決めています。おかしな読みがあれば Issue で教えてください。

## ファイルの形式

`v5_token_splits.tsv`（UTF-8、タブ区切り、見出し行なし）

| 列 | 内容 | 例 |
|---|---|---|
| 1 | 語 | `キン肉マン` |
| 2 | 分け方（`\|` 区切り） | `キン\|肉\|マン` |
| 3 | 確かめ方のメモ | `2026-12-12 分けないと崩れ: …` |

- `#` で始まる行と空行は読み飛ばします。
- 2 列目をつなげると 1 列目と同じ文字（大文字・小文字の違いは許容）になります。1 トークン置換（`GOOGLE → Google`）やケース正規化＋分割（`SOFTWARE → Soft|ware`）も含みます。
- 語も片も、トークナイザの語彙に 1 トークンとしてあるものだけです。
- 語の頭の `▁`（U+2581）は、前に空白が付く形のトークンを表します。英文の途中の `HashMap` は `▁HashMap` という別のトークンになるので、行も分けています。
- メモとコメントにある `work/…` は開発時の作業フォルダで、このリポジトリには含まれません。

## 置き換え表

`v5_respellings.tsv` は、分けても直らない英字の語を、言えるつづりに替えるための表です（45 語。英語・日本語ともブラインド聴取で 2/2 確認済みの同字数置換・正規化分割は `v5_token_splits.tsv` に統合しています）。

```
GOOGLE → Google
RegExp → RegEx
```

v5 では大文字と小文字で別のトークンになります。`GOOGLE` は学習データにほとんど出てこないので崩れますが、`Google` は言えます。

| 列 | 内容 | 例 |
|---|---|---|
| 1 | 語 | `GOOGLE` |
| 2 | 読ませるつづり | `Google` |
| 3 | 確かめ方のメモ | `2026-12-26 Gemini の判定: …` |

使うときは、次の 2 段で替えます。

1. トークン化の前に、前後が英数字でない所を、文字列のまま替えます。
2. ほかの字とつながった語（`GOOGLEMAP`）は、トークン化したあと、表の語と一致したトークンだけを替えます（`GOOGLE | MAP` → `Google | MAP`）。

kataribe では、2 段目は文字数が変わらない置き換えだけに使っています（`RegExp` のような語は 1 段目だけ）。
分ければ言える語は `v5_token_splits.tsv` のほうに入れています。

## 使い方

文をふつうにトークン化したあと、辞書の語と一致したトークンだけを片に置き換えます。前後のトークンは変えません。
文字列の置換ではないので、別のトークンの一部になっている語には効きません。

```python
from pathlib import Path

from tokenizers import Tokenizer

tokenizer = Tokenizer.from_pretrained("sbintuitions/modernbert-ja-310m")

splits = {}
for line in Path("v5_token_splits.tsv").read_text(encoding="utf-8").splitlines():
    if line.strip() and not line.startswith("#"):
        word, pieces = line.split("\t")[:2]
        splits[tokenizer.token_to_id(word)] = [tokenizer.token_to_id(p) for p in pieces.split("|")]


def encode(text):
    ids = tokenizer.encode(text, add_special_tokens=False).ids
    return [piece for i in ids for piece in splits.get(i, [i])]
```

v5 で確かめた辞書です。v4 以前や、別のトークナイザを使うモデルには使わないでください。

## ひらがなで書くとよい語

次の語は、この辞書では直せません。もともと短いトークンに分かれているか、分けても崩れが残ります。
うまく言えないときは、文のほうをひらがなで書いてみてください。

| 崩れやすさ | 語（読み） |
|---|---|
| よく崩れる | 灰汁（あく）、浮腫み（むくみ）、松竹梅（しょうちくばい）、返戻（へんれい）、天壌（てんじょう）、国府津（こうづ）、中百舌鳥（なかもず）、飾磨港（しかまこう） |
| ときどき崩れる | 根魚（ねうお）、梅雨前線（ばいうぜんせん）、冠雪（かんせつ）、脊柱（せきちゅう） |

1 語につき 2〜4 回読ませて、人が聞いて選びました。
ひらがなにすると抑揚が不自然になることがあるので、自動では置き換えません。漢字のままで言えているなら、書き換えなくて大丈夫です。

## 日本語の文の中の英単語

日本語の文に入った英単語は、英語だけの文より崩れやすく、この辞書で分けても直りきらないことがあります。
うまく言えないときは、文のほうをカタカナで書いてみてください（例: `OPTIONAL` → `オプショナル`、`SOFTWARE` → `ソフトウェア`）。

置き換え表に無い全部大文字の語は、小文字か、先頭だけ大文字で書くと言えることもあります。

## 語を足すとき

`main` は配布する版です。アプリが自動で取得するので、追加や試しは別のブランチで行い、確かめてから `main` に入れてください。

- 入れるのは、分けないと音が崩れ、分けると言えるようになる語だけです。音読み・訓読みの選び違いは対象外です。
- 分けると別の読みになる語があります（例: `楽天|市場` は「らくてんしじょう」になる）。違う文をいくつか読ませて、分ける前と後を比べてください。
- 確かめた日と結果を 3 列目に書いてください。

English words are best judged by native speakers. If you find an English word that v5 misreads as a single token,
issues and pull requests are welcome.

## ライセンス

MIT License（[kataribe](https://github.com/Rose3a/kataribe) で作った辞書を分けたもので、ライセンスも同じです）
