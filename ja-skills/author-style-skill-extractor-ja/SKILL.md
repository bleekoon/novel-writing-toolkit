---
name: author-style-skill-extractor-ja
description: Reverse-engineer Japanese sample novels into a modular, quantitative, anti-AI-fingerprint writing Skill suite (Universal Japanese Prose Craft Skill + Protagonist Persona Skill + optional Worldview & Book-Isolation templates). Supports three modes: (A) extracting from the user's own past manuscripts, (B) dissecting human-written hit web novels while stripping plot/name traces and keeping AI structural strengths, or (C) A/B benchmarking the user's drafts/existing Skills against human reference works to diagnose and fix AI flavor.
---

# 日本語Web小説 文体・人物Skill逆算抽出＆比較診断プロトコル（`author-style-skill-extractor-ja`）

本スキルは、ユーザーが投入した小説テキスト（**自身の過去原稿、参考にしたい人間の人気作、または両者の比較サンプル**）を読み込み、**作品全体の時期横断精読 ＋ 複数作品の定量データ計測 ＋ 会話常識・時間歩幅の分解**を通じて、元作品の固有名詞や独自エピソードを一切漏らさず、人間が書いたような自然な呼吸とAIの緻密な考証・台帳管理力を両立する執筆Skill一式を生成する。

---

## 零、起動エントリ：今回の抽出モードを確認する（3モード対応）

小説ファイルや本文テキストを受け取った際、目的が未指定であれば最初に一言で以下のどのモードか確認する（指定済みなら即座に該当フローへ進む）：

- **【モードA：自分の過去原稿から抽出する】**：作者本人の文の力み具合、段落・会話の呼吸、1話の時間歩幅、漢字とひらがなの開き具合、好みの主人公像を抽出・固定化し、安定再現できる専用Skillを生成する。
- **【モードB：他者の人気作・標本作を分解する（人間の呼吸を学び、AIの強みを残す）】**：1〜6本の参考作品（`.txt` 等）が投入された際、**元作品のストーリー、固有名詞、人物名、独自エピソードの流用は厳禁**とする。「なぜ人間が書いたように自然に読めるのか」「1話でどれだけの時間を描くか」「会話がなぜわざとらしくないのか」という構造のみを抽出し、日刊連載特有の水増しや設定ブレを除外しつつAIの考証精度を残す。
- **【モードC：自分の原稿／現行Skill vs 人間の標本作（A/B比較診断アップデート）】**：自分の原稿と人間の標本作を同じ定量テーブルで突き合わせ、**「なぜ整っているのにAI臭いのか」**（20日間の出来事を1話に詰め込むダイジェスト進行、背景の小道具への過剰な製法修飾、会話に混じる硬い書き言葉、非常識な軽口、当たり前の常識を台詞で説明する癖、毎話の叙情空撮引きエンド等）を特定して改訂版Skillを出力する。

---

## 一、深層読解の鉄則：冒頭数百行だけのつまみ読み厳禁（時期横断精読＋定量計測）

1. **全体骨格と1話あたりの時間歩幅の把握**：総文字数・総話数を集計し、人間の標本作が**1話（2,800〜4,300字）でどれだけの時間・場面を描いているか**（通常は連続する1〜2場面・半日〜1日程度であり、20日間の行軍や築城を1話で早送りしない）を確認した上で、序盤・中盤・後半から計6〜10話を全文精読する。
2. **複数作品の同一テーブル定量データ計測（開幕・話末テンプレ率を含む）**：

```python
import pathlib, re

def benchmark_jp_novels(book_list: list[tuple[str, str]]):
    ai_ticks = [
        '静寂が支配', '空気が凍', '唾を飲み込', '瞳を細め', '口角を上げ',
        '指先', '茶碗', 'グラス', '頷いた', '肩をすくめ', '溜息をつ', '表情一つ変え'
    ]
    pronouns = ['彼は', '彼女は', '彼の', '彼女の', 'あなた']
    scenery_tail = re.compile(r'(海風|夜風|冷風|初雪|吹雪|夜霧|湯気|白煙|残り火|船体|刃光|月明かり|朝霧|夕闇)')
    date_head = re.compile(r'^[　\s]*([零一二三四五六七八九十0-9]+年|[正一二三四五六七八九十0-9]+月|早朝|夜明け|午後|夕刻)')
    kanji_rx = re.compile(r'[\u4e00-\u9fff]')
    ep_rx = re.compile(r'^\s*(第[零一二三四五六七八九十百千0-9]+(話|章)|[0-9]{1,4}[\.．　 ])')

    for label, path_str in book_list:
        txt = pathlib.Path(path_str).read_text(encoding='utf-8-sig', errors='ignore')
        raw_lines = [ln for ln in txt.splitlines() if ln.strip()]
        ch_idx = [i for i, ln in enumerate(raw_lines) if ep_rx.match(ln)]
        paras = [ln.strip() for i, ln in enumerate(raw_lines) if i not in ch_idx and len(ln.strip()) > 1]
        p_lens = [len(p) for p in paras]
        quotes = re.findall(r'「([^」\n]+)」', txt)
        q_chars = sum(len(q) for q in quotes)
        split_q = len(re.findall(r'」[^\n「]{2,30}「', txt)) / max(1, len(quotes))
        kanji_rate = len(kanji_rx.findall(txt)) / max(1, len(re.sub(r'\s+', '', txt)))
        tick_10k = sum(txt.count(w) for w in ai_ticks) / max(0.1, len(txt) / 10000)
        pron_10k = sum(txt.count(w) for w in pronouns) / max(0.1, len(txt) / 10000)

        firsts, lasts = [], []
        for pos, s_i in enumerate(ch_idx):
            e_i = ch_idx[pos + 1] if pos + 1 < len(ch_idx) else len(raw_lines)
            body = [ln.strip() for ln in raw_lines[s_i + 1:e_i]]
            if body:
                firsts.append(body[0])
                lasts.append(body[-1])
        head_rate = sum(bool(date_head.search(s)) for s in firsts) / max(1, len(firsts))
        view_end = sum((not s.endswith('」')) and bool(scenery_tail.search(s)) for s in lasts) / max(1, len(lasts))

        print(
            f"{label:14s} | 話:{len(ch_idx):3d} | 平均段:{sum(p_lens)/max(1,len(p_lens)):4.1f}字 "
            f"(>=100字:{sum(L>=100 for L in p_lens)/max(1,len(p_lens)):4.1%}) | 漢字率:{kanji_rate:4.1%} "
            f"| 会話率:{q_chars/max(1,len(txt)):4.1%} | 分割率:{split_q:4.1%} "
            f"| 日付頭:{head_rate:4.1%} | 空撮尾:{view_end:4.1%} | 仕草/万:{tick_10k:4.1f} | 代名詞/万:{pron_10k:4.1f}"
        )
```

---

## 二、標本作から「人間らしく読める骨格」を抜き出す6つの解剖視点

1. **解剖視点 ①：7割の力まない平易な文 ＆ 地の文（70〜80%）と会話（20〜30%）の役割分担**
   - 優れた人間の小説は**約7割が力まない平易な叙述**であり、背景の樽や石材ごとに3〜4重の製法修飾語を盛らない。大局情勢、数ヶ月の訓練・造船の進捗、現場の寸法（橋の幅や井戸の数）、生活費や軍資金の小勘定はすべて地の文が平易に担い、会話を200字の状況説明から解放しているか確認する。
2. **解剖視点 ②：生きた会話の「日常口語水位・75%の実務対話・純増食いつき」（最重要！）**
   - **日常口語水位**：面と向かって真面目に話す人間が実際には口にしない硬い書き言葉二字熟語や、`「力を惜しむわけではございませぬが……」` のような自己弁解の前置きを削っているか；
   - **75%は素朴で実務的な会話**：切り石を積んだ駄馬を見たら素直に `「オアシスに石砦を築くのですか？」` と問い、`「敵に墓でも建ててやる気か？」` のような非常識な軽口を無理にひねり出さない；
   - **常識説明の省略・語尾食いつき・幽霊カットイン禁止**：「砦を築いて**井戸を壁の中に囲い込む**」のような当たり前の常識や既知の設定数を台詞に入れない。直前の最も驚くべき新情報にそのまま食いついて問い返し（`「仮に［直前の復唱］としても……」` のクッション禁止）、背後階段から主君が突然台詞を継いで登場する幽霊カットインを禁じる。
3. **解剖視点 ③：1話の時間歩幅上限、リアルな損耗・棚上げ、および建築規模の1語固定**
   - 1話は連続する1〜2場面（半日〜1日）に絞り、20日間の工程を1話で早送りしない。糧船の転覆や部隊の分散を「3行の美談（粥にして士気が上がった等）」で片付けず、鉄や資金が足りない計画の棚上げや末端のサボタージュを描く。また同一の拠点を `都市 → 城郭（数年工期） → 石砦（数十日急造） → 壁を積む` と類義語で言い換えて規模をブレさせない。
4. **解剖視点 ④：開幕と話末の脱テンプレ（叙情空撮引きエンドの厳格制限）**
   - 人間の標本作では「海風・初雪・湯気＋残り火・船体・刃光」で終わる空撮フェードアウト率は **`0%〜2%`** に過ぎない。伝令飛び込みエンド、地図を眺めて翌朝の出陣を命じる予告エンドと合わせ、**叙情空撮エンドも全話の `10%未満`（連続厳禁）** に封じ、生きた台詞や未解決の勘定でスパッと切る。
5. **解剖視点 ⑤：主人公の権限階層（細事に口を出さない）と脇役の現実的な抵抗**
   - 主人公の判断基準、予算限界を認める現実感覚、**「統率者として何を握り何を部下に任せるか」**（駄馬引きの喧嘩に介入しない理由を地の文で言い訳しない）、外敵と身内への温度差、**日常の8割は素朴に要点を問う話し方**、および味方の保身・値切りを抽出する。
6. **解剖視点 ⑥（モードB/C専用）：人間の呼吸を採り、連載の水増し粗を捨て、AIの考証・台帳精度を残す**。

---

## 三、出力構成と「ルールの副作用」を防ぐ6つの安全ガードレール

1. **標準の階層分離出力（元作品のタイトル・人名・地名・固有エピソード100%除去）**：`my-jp-prose-craft/SKILL.md`（汎用文体）＋ `my-protagonist-style/SKILL.md`（主人公プラグイン）＋ 任意の `L2 / L3`。
2. **6つの副作用防止ガードレール**：① 硬直した短文%ノルマや仕草強要を書かない（2行ごとの茶碗・印章いじり防止）；② 交渉の要所で相手の立場上の懸念を1〜2文で平易に示す余地を残す（英語等の厳格制限視点作品を除き、不自然な目配せパントマイムを防ぐ）；③ 段落分割時は文脈の橋渡しを必須とし、度量衡は1作品1体系に固定；④ 難読古語や未説明の比喩を避け平易に書く；⑤ 禁止語修正時は単語パッチではなく**一文丸ごと自然な日本語に組み直す**；⑥ Skill内に載せる `✅` 例文自体が「台詞のみの声出し点検」をクリアしていること。

---

## 四、4ステップ納品フロー

1. **サンプリング範囲と《定量データ比較・AI臭さ原因診断レポート》の提示**；
2. **固有名詞・固有エピソード完全除去済みの《汎用文体Skill》および《主人公スタイルSkill》全文出力**；
3. **「1話1〜2場面」の自然な歩幅でのテスト執筆または推敲サンプル提示**；
4. **地の文を隠した `「」` 台詞のみの声出し点検**（硬い書き言葉、非常識な軽口、常識説明台詞、空撮引きエンドがゼロであることを確認して納品）。