# 意思決定モデル「Jev」に触れてみよう

LLM（大規模言語モデル）は、文章の作成や要約ができるAIモデルです。  
用途によっては、詳しい文章を生成することで、判定に必要な分以上のトークンを使い、結果を待つ時間が長くなることがあります。  

たとえば、カメラで撮影した画像から、人が立入禁止エリアに入ったかどうかを判定する場面では、「入っている」か「入っていない」かが分かれば、すぐに通知などの次の処理に進むことができます。  

こうした用途に向けて、判定結果を選択肢や数値で返す**意思決定モデル**が誕生しました。

## 1. 意思決定モデルとJevについて

意思決定モデル（Decision model）とは、文章や画像、音声などの情報をもとに、あらかじめ決めた選択肢や評価尺度に沿って判断を返すAIモデルです。

### 1-1. 意思決定モデルの代表例

| モデル | 提供元 | 判定に使える情報  | 公式資料 |
| --- | --- | --- | --- |
| **Jev** | TypeSafe AI | 文章や画像をもとに判定することができます。<br>動画・音声の直接入力は未対応です（2026年12月2日時点）。 | [TypeSafe公式仕様](https://docs.typesafe.ai/introduction/quickstart) |
| **Clef-omni** | Cloudflare | 文章・画像・音声に加え、**動画**を組み合わせて判定することができます。 | [Cloudflare公式発表](https://blog.cloudflare.com/clef-faster-cheaper-multimodal/) |
| **Gemini Decision 1** | Google | 文章・画像・音声・動画に加え、**PDF**も直接入力することができます。<br>同じ資料について、一度に最大1,000問を判定できます。 | [Google公式発表](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/) |
| **Strands Decider v2** | Strands Agents（AWS発のプロジェクト） | 文章や画像をもとにをもとに判定することができます。<br>動画・音声の直接入力は未対応です（2026年12月2日時点）。 | [Strands公式発表](https://strandsagents.com/blog/introducing-strands-decider-v2/) |

> TypeSafe AIとStrands Agentsは、この種のモデルを「System Oneモデル」とも呼んでいます。 

今回は、意思決定モデルが注目されるきっかけの一つとなった TypeSafe AIの「Jev」に触れていきましょう。

### 1-1. Jevとは

Jevは、TypeSafe AIが2026年9月中旬に発表した意思決定モデルです。  
渡された情報をもとに、選択肢から答えを選んだり、条件に当てはまる確率を数値で返す処理に特化しています。  

参考：[TypeSafe AI公式サイト](https://typesafe.ai/)

### 1-2. LLMとJevの回答の違い

LLMとJevの回答はそれぞれどのような違いがあるのでしょうか。   
調理中に、食材の表面や断面の画像を見て、焼き加減をすばやく確認する場面を考えてみましょう。

両方のモデルに「肉の焼き加減は『生焼け』『ちょうど良い』『焦げている』のどれですか？」と聞いた場合の回答例です。

| 見比べる点 | 汎用LLM（文章で答える場合） | Jev（Choice） |
| --- | --- | --- |
| 回答の例 | 表面にほどよい焼き色がついているので、見た目ではちょうど良い焼き加減です。 | ちょうど良い |
| 受け取る形式 | 判定と理由を含む文章 | あらかじめ決めた3つの選択肢から選んだ結果 |

## 2. Jevの特徴について触れてみよう

### 2-1. Jevに渡している情報

Jevには、判断の材料となる情報と、判断してほしいことを指定する質問を渡します。

- **State（判断の材料）**：問い合わせの本文や画像など、判断のもとになる情報のこと
- **Questions（判断してほしいこと）**：Jevに判定してほしい内容と質問の種類を指定する

| 質問の種類 | 何ができる？ |
| --- | --- |
| `noul`（はい／いいえ） | 条件に当てはまるか判定する |
| `choice`（選択） | 候補から一つ選ぶ |
| `score`（評価） | 基準に沿って程度を評価する |
| `box`（画像内の位置） | 画像内で対象の位置を特定する |

### 2-2. Jevで判断すると何がいいのか

Jevの利点は、細かいルールにしづらい判断を任せながら、結果を受け取るまでの時間やコストを抑えられることです。

- **状況に応じた判定力**：判定ルールを一つずつ実装しなくても、与えた情報をもとに、あらかじめ用意した選択肢から最も当てはまるものを選ぶことができます。
- **速さ**：理由を説明する文章を生成する工程が省けるため、結果を早く受け取ることができます。
- **コスト**：説明文の出力トークンが不要な分、LLMに理由まで文章で答えてもらう場合に比べて、コストを抑えることができます。

判定の条件が明確である場合は、`if` 文で処理を分けることができます。  
一方で、判定の条件を細かく定義するのが難しい場合や、実装に時間をかけられない場合には、Jevの活用が向いています。

Jevの判定結果をもとに、通知を出したり担当先を振り分けることもできるため、ワークフロー設計の幅も広がります。

### 2-3. Jevの取り入れ方

Jevは、ブラウザの[TypeSafe公式Playground](https://console.typesafe.ai/playground)で試すことができます。（従量課金制）     
また、開発ツールを使って実装を進めたり、アプリやワークフローに組み込んで使うこともできます。

| 方法 | 使い方 | 参考記事 |
| --- | --- | --- |
| 開発ツールを使って実装する | Claude CodeやCodexにTypeSafe公式のAgent Skillを追加し、Jevを呼び出す機能の実装に活用します。 | ・[TypeSafe公式のAgent Skill](https://docs.typesafe.ai/agent-skill) |
| アプリやワークフローに組み込む | REST APIやTypeSafeのSDKでJevを呼び出し、判定結果をアプリの処理に使います。<br>LangChainやDify、Node-REDなど、HTTPリクエストを送れる環境からJevのREST APIを呼び出せます。 | ・[TypeSafe公式Quick Start](https://docs.typesafe.ai/introduction/quickstart)<br>・[LangChain Quick Start](https://docs.typesafe.ai/cookbooks/langchain_quickstart)<br>・[Dify Marketplace](https://marketplace.dify.ai/plugin/langgenius/typesafe_ai)<br>・[Node-REDとJevでカメラの検知イベントを仕分けるサンプル](https://github.com/ayali/node-red-contrib-jev#camera-event-triage) |

## 3. 活用事例・参考記事

- [文章を返さないAI「Jev」を試してみた ── 社内問い合わせのエスカレーション先は判定できるか](https://zenn.dev/yesodco/articles/yesod-jev-typesafe-inquiry-triage)
- [「見てみたかった世界が、ここに集まった」卒業後も“つくる”を楽しむ仲間たちのMVPイベント#5](https://note.com/protoout/n/ncebcf1c89844#8e8d5a92-1f16-4dc9-aa87-29774acbc869)
- [TypeSafe AI JevとDifyで、保育者の「声かけ」を振り分ける小さなプロトタイプつくってみた](https://x.com/riyu__li/status/2101895097344561196)
- [Mesa × Jevで“判断する避難者”を作る ― 判断特化AIを避難シミュレーションに組み込むには](https://qiita.com/rino_yume/items/416e9f4c2b4ed1f19a81)
- [Jev にゲームをプレイさせてみたい！](https://qiita.com/yu-Matsu/items/5c0915a70cc3afba4552)
- [Jevで水平思考クイズのWebアプリを作ったよ〖ウミガメのスープ〗](https://qiita.com/tetsuro731/items/daa5c5938d874af3a335)
- [Jevにウォーリーを探させたら0.4秒で見つけやがった!!](https://qiita.com/kikuziro/items/c1b47d4bfaa64960ca18)

---

[目次へ戻る](./readme.md)
