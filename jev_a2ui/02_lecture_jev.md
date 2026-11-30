# 意思決定モデル「Jev」に触れてみよう

LLM（大規模言語モデル）は、文章の作成や要約ができるAIモデルです。  
用途によっては、詳しい文章を生成することで、判定に必要な分以上のトークンを使い、結果を待つ時間が長くなることがあります。  

たとえば、問い合わせの緊急性を判定するだけなら、「緊急」か「緊急ではない」かが分かれば、次の処理に進むことができます。   
こうした用途に向けて、判定結果を選択肢や数値で返す**意思決定モデル**が誕生しました。

今回は、その代表例である「Jev」に触れてみます。

## 1. 意思決定モデルとJevについて

意思決定モデル（Decision model）とは、文章や画像などの情報をもとに、あらかじめ決めた選択肢や評価尺度に沿って判断を返すAIモデルです。

### 1-1. Jevとは

Jevは、TypeSafe AIが2026年9月中旬に発表した意思決定モデルです。  
渡された情報をもとに、選択肢から答えを選んだり、条件に当てはまる確率を数値で返す処理に特化しています。  

参考：[TypeSafe AI公式サイト](https://typesafe.ai/)

### 1-2. LLMとJevの回答の違い

LLMとJevの回答はそれぞれどのような違いがあるのでしょうか。  
お客様から「注文画面でエラーが発生し、注文できません」というお問い合わせが届いた場合を見てみましょう。   

両方のモデルに「すぐに対応が必要ですか？」と聞くと以下のように回答が返ってきます。

| 見比べる点 | 汎用LLM（文章で答える場合） | Jev（Choice） |
| --- | --- | --- |
| 回答の例 | 注文できない状態なので、すぐに対応が必要です。 | はい |
| 受け取る形式 | 判定と理由を含む文章 | 	「はい」「いいえ」から選ばれた結果 |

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

判定だけが必要な場面では、Jevを使うと、LLMが説明文を生成する際に使う出力トークンを省くことができます。  
また、説明文を生成する工程が省ける分、結果を受け取るまでの時間を短縮できる場合があります。

さらに、Jevが返す選択肢や数値は、そのまま次の処理を決める条件に使うことも可能です。  
そのため、すぐに対応が必要かどうかの判定結果に応じて処理を分岐することもでき、ワークフロー設計の幅が広がります。

### 2-3. Jevの取り入れ方

Jevを取り入れるには、主に3つの方法があります。

| 方法 | 使い方 |
| --- | --- |
| 業務ワークフローに組み込む | Difyに「TypeSafe AI」プラグインを追加し、APIキーを登録して、質問分類器でJevを使います。<br>参考：[Dify Marketplace](https://marketplace.dify.ai/plugin/langgenius/typesafe_ai) |
| 開発ツールから使う | Claude CodeやCodexにTypeSafe公式スキルを追加し、Jevを使う機能を実装します。<br>参考：[Agent skill](https://docs.typesafe.ai/agent-skill) |
| 自分のアプリに組み込む | APIやSDKでJevを呼び出し、判定結果をアプリの処理に使います。LangChainとの連携もできます。<br>参考：[Quick start](https://docs.typesafe.ai/introduction/quickstart)<br>参考：[LangChain quickstart](https://docs.typesafe.ai/cookbooks/langchain_quickstart) |

ブラウザで手軽に試すことができる[TypeSafe公式Playground](https://console.typesafe.ai/playground)もあります。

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
