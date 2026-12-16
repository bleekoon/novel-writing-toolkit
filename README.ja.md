# Web小説の執筆に使える6つのSkill

[简体中文](README.md)　／　日本語

自分で直した原稿を、次の一話に生かすためのツール集です。書き直す前と後の文章を比べて、台詞の間の取り方や、主人公が何を優先して動くのかを言葉にできます。

[![日本語版 ZIP](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E%E7%89%88-ZIP-196A58?style=for-the-badge&logo=github&logoColor=white)](https://github.com/brjs0027-coder/novel-writing-toolkit/releases/download/v1.1.0/novel-writing-skills-ja.zip) [![日本語版のダウンロード数](https://img.shields.io/github/downloads/brjs0027-coder/novel-writing-toolkit/novel-writing-skills-ja.zip?displayAssetName=false&style=for-the-badge&label=%E6%97%A5%E6%9C%AC%E8%AA%9E%E7%89%88%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89%E6%95%B0&color=315B87)](https://github.com/brjs0027-coder/novel-writing-toolkit/releases/tag/v1.1.0)

[日本語版をダウンロードする（ZIP）](https://github.com/brjs0027-coder/novel-writing-toolkit/releases/download/v1.1.0/novel-writing-skills-ja.zip)　·　[ファイルを個別に読む](ja-skills/)　·　[スマホで原稿を直す](#スマホで原稿を直す)

## 最初に試すなら

自分で書いた一場面の初稿と改稿を用意します。下の「文体と構成の分析」を開き、`SKILL.md` と原稿を普段使っているAIに渡して、こう頼んでみてください。

> 初稿と改稿を比べて、台詞を短くした箇所と、逆に説明を足した箇所を探してください。それぞれ前後の文を引用し、読んだときに何が変わるかを説明してください。一例だけでは判断できないことは、質問として残してください。

## 目的に合わせて選ぶ

| やりたいこと | 使うSkill |
| --- | --- |
| 長編の設定、プロット、各話の進行を作品ごとに整理する | [長編の設計](ja-skills/novel-layered-architecture-framework-ja/SKILL.md) |
| 手直しの傾向を見つけ、次の原稿に生かす | [文体と構成の分析](ja-skills/author-style-skill-extractor-ja/SKILL.md) |
| 地の文と会話のバランスを整え、場面を書き進める | [日本語の小説執筆](ja-skills/novel-three-layer-architect-ja/SKILL.md) |
| 複数の場面から主人公の判断基準や行動パターンを読み取る | [主人公の行動分析](ja-skills/protagonist-persona-extractor-ja/SKILL.md) |
| 読者層や競合作品を調べ、連載の企画を絞り込む | [題材選びと企画](ja-skills/novel-market-topic-scout-ja/SKILL.md) |
| 英語圏の読者に合わせて語り口や一話の長さを調整する | [英語での執筆とローカライズ](ja-skills/english-webnovel-craft-ja/SKILL.md) |

ZIPを解凍すると、`ja-skills` の中に6つのフォルダがあります。使いたいものだけ選んでください。各フォルダの `SKILL.md` に、AIへの指示が日本語で書かれています。スマホで原稿を直したい方は、下のツールを別途ダウンロードしてください。

## スマホで原稿を直す

[添削ツールをダウンロード（日本語・簡体字中国語対応）](https://github.com/brjs0027-coder/novel-writing-toolkit/releases/download/v1.2.0/manuscript-review.zip)

1. パソコンに Python 3.11 以上を用意し、ZIP を解凍します。`manuscript-review` フォルダでターミナルを開き、次のコマンドを実行します。

   ```sh
   python server.py --inbox "./antigravity-inbox" --lang ja
   ```

2. ターミナルに表示されたパソコン用の URL を開き、原稿を読み込みます。「プロローグ」「第1話」「第二章」「エピローグ」などの見出しで分割できます。
3. スマホをパソコンと同じ信頼できる Wi-Fi に接続します。画面右上で日本語を選び、「スマホ接続」の QR コードを読み取ると、スマホでも日本語で添削できます。
4. 「アップロードしてSkill抽出」を押すと、上の設定ではパソコンの `antigravity-inbox` に修正前後の文章やメモが保存されます。Antigravity で分析するには、画面の案内に従って指示を送ってください。

接続用の URL と QR コードにはアクセスキーが含まれます。第三者には共有しないでください。終了時はターミナルで Ctrl+C を押します。
