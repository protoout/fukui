# Generative UI（生成UI）を実現する仕組みの一つ「A2UI」に触れよう

現在（2026年11月時点）、「Generative UI（生成UI）」という技術によって、AIとのチャットでは文章に加えて、表やグラフを表示したり、画面上で候補を選んだりできるようになっています。

使う人の目線で、どのような画面であれば迷わず選べるか表現の幅を知り、今後のプロトタイプ制作に活用できそうなヒントを探してみましょう。

## 1. Generative UI（生成UI）とは

Generative UI（生成UI）とは、AIが会話の内容に合わせて、ボタンやグラフなどを使った画面をその場で組み立てて返す仕組みです。    
この教材では「生成UI」と呼んでいきます。

参考：[Google Cloud「生成 UI とは」](https://cloud.google.com/discover/generative-ui?hl=ja)

### 1-1. 生成AIのテキストチャットと生成UIの違い

テキストチャットでは希望を文章で伝えますが、生成UIではチャットに表示されたカードやフォームを操作して、候補を選んだり条件を変えることができます。  

簡単な質問にはテキスト回答で十分ですが、予約のように複数の項目を入力するときは、カレンダーで空いている日や時間帯を見ながら選べると、希望の日時を指定しやすくなります。

**■ 例：旅行の計画をする場面**

生成AIに「福井旅行に行きます。プランを3つ出してください」と頼むと、左のテキストチャットでは、3つのプランが文章で返ってきます。  
気に入ったプランがあれば、「定番満喫コースでお願いします」と入力して、希望を伝えます。

一方で右の生成UIでは、予算の目安がカードで表示され、観光スポットやグルメなどの項目ごとにプランの違いを視覚的に比べることができます。

> <img src="https://i.gyazo.com/81dd80230b39fa3a2e6cc63b61676b04.png" width="70%" alt="福井旅行の3つのプランを、左は文章で、右はカードと比較表で表示した例" />

### 1-2. 生成UIを試すには

生成UIは、ブラウザのデモや公開サンプルで試すことができたり、自分のアプリに組み込んで使う方法もあります。  
また、ChatGPT、Gemini、Claudeなど、生成UIに対応する身近な生成AIサービスでも体験することが可能です。  
 
- **ChatGPTのIntelligent UI**：質問に合わせて、操作できるグラフやフォームがチャット内に表示されます。   
参考：[ChatGPT公式ヘルプ](https://help.openai.com/en/articles/20001598-intelligent-ui-in-chatgpt)
- **GoogleのGemini**：条件を変えながら結果を確認できるグラフやシミュレーションを生成できます。   
参考：[Google公式ブログ](https://blog.google/innovation-and-ai/products/gemini-app/3d-models-charts/)
- **AnthropicのClaude Artifacts**：会話の横にダッシュボードや小さなツールを作り、その場で操作できます。  
参考：[Claude公式ヘルプ](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)

> <img src="https://i.gyazo.com/431f2cbacc4a483411d069ceb79aa2b6.png" width="70%" alt="ChatGPT・Gemini・Claudeで生成した旅行プランの画面を並べた比較" />

### 1-3. 生成UIをアプリに組み込むには

自分のアプリに組み込む場合は、どのような方法があるのでしょうか。

たとえば旅行アプリで宿の写真と料金を表示するのであれば、アプリ側で紹介カードを作っておくことも、AIに写真や料金の並べ方を決めてもらうこともできます。  
このように、アプリ側で何を用意し、AIに何を決めてもらうかによって、実装方法が変わります。  

ここでは、開発者向けに実装方式を比較しているGoogle Cloudの解説を例に、3つの方法を紹介します。 

| 実装方法 | 宿の写真と料金を表示する場合 | 	関連技術の例 |
| --- | --- | --- |
| 静的（Static） | AIが用意済みの宿カードを選び、アプリが決まった位置に写真と料金を入れます。 | Vercel AI SDK UI、CopilotKit Tool Rendering |
| 宣言型（Declarative） | AIが「左に写真、右に料金」と指定し、アプリが手元の部品を組み合わせて表示します。 | **A2UI**、Open-JSON-UI |
| 自由形式（Open-Ended） | AIが写真と料金を並べる画面のコードを生成し、アプリが表示します。 | MCP Apps |

参考：[Google Cloud「生成 UI とは」](https://cloud.google.com/discover/generative-ui?hl=ja)

#### ◼️ 宣言型の代表例

宣言型の実装に使える仕組みの一つとして、2026年11月、Googleから **A2UI 1.0** が登場しました。  
A2UIは、AIが画面の構成をアプリに伝えるための共通ルールです。 

今回はA2UIを使い、アプリに用意した部品の選び方や並べ方を変えると、同じ情報でも見せ方がどう変わるかを試してみましょう。

参考：[GoogleによるA2UI 1.0の公開発表](https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences/)  

#### ◼️ 参考資料（Google Cloud以外の解説）

- [CopilotKitの開発者向けガイド](https://copilotkit-public-assets.s3.us-east-1.amazonaws.com/socials/generative-ui-guide.pdf#page=5)：CopilotKitのガイドでも、画面構成の自由度に応じて「静的」「宣言型」「自由形式」の3つを紹介しています。
- [koromo「Generative UI完全ガイド」](https://koromo.io/blog/llm-generative-ui-guide/)：AIが画面のコードを生成する方式と、用意済みの画面部品を使う方式の2つに整理しています。 

## 2. A2UIについて

A2UI（Agent-to-UI）とは、Googleが2025年12月にオープンソースで公開した、AIエージェントとアプリの間で画面の構成を伝える **プロトコル（通信ルール）** です。  

A2UIでは、AIとアプリが、表示の指示や選択の結果を決まった項目名で読み取れるようにするため**JSON**という形式でメッセージをやり取りしています。   

> **JSONとは**：データを「項目名」と「値」の組み合わせなどで表す形式のことです。   
> たとえば、以下図の `"text": "森の宿"` では、`text` が項目名で、「森の宿」がその値です。  
> アプリはこの値を読み取り、画面に「森の宿」と表示します。

> <img src="https://i.gyazo.com/22c88961515eb46306007799011f9fe8.png" width="70%" alt="AIが宿カードの表示をJSONで指示し、利用者が「森の宿」を選ぶと、アプリが選ばれた宿のIDをJSONでAIに返す" />  
> 
> OpenAI（ChatGPT）による生成

青い矢印は「AIがアプリへ送る表示の指示」で、緑の矢印が「利用者が“森の宿“を選んだあと、アプリがAIへ返す操作の結果」です。

### 2-1. A2UIの仕組みに触れよう

前の図では、AIエージェントが表示の指示を送り、アプリが宿のカードを表示していました。  
では、AIエージェントは、どんな画面の部品が使えると分かるのでしょうか。

アプリには、画像・文字・ボタンなどの部品（コンポーネント）があらかじめ用意されています。  
使える部品と、それぞれの部品に指定できる項目をまとめたものが **カタログ** です。

AIエージェントはカタログをもとに、どの部品を使い、どう並べ、何を表示するかをJSONで伝えます。  
アプリがその指示に沿って写真・宿の名前・料金・「選ぶ」ボタンを並べると、「森の宿」のカードが表示されるという仕組みになっています。

### 2-2. 参考記事

- [A2UI Quickstart](https://a2ui.org/quickstart/) — 公式サンプルの動かし方を確認できます。
- [A2UI公式GitHubリポジトリ](https://github.com/a2ui-project/a2ui) — サンプルコードを確認したり、GitHub Codespacesで試すことができます。

#### 活用事例など

- [【Generative UI】3Dアバターとの対話体験を壊さない設計 - ホワイトボードAIエージェントを作った話](https://qiita.com/Takenoko4594/items/a39a8123a6d4e4962022)
- [A2UIの仕組みを整理して動かしてみる](https://zenn.dev/rh820/articles/0e9950c7af40f4)
- [AWS Summit で感じた Generative UI の可能性](https://zenn.dev/aws_japan/articles/a0a738c0834b70)
- [【A2UI x AG-UI】CopilotKit と StrandsAgentsを使ってA2UI(v0.9)に対応したAIエージェントを作ってみる](https://qiita.com/Takenoko4594/items/dab65ccac9038fa2ad6b)
- [Google A2UI 入門：Angular で「喋るUI」を扱ってみる](https://qiita.com/shida_h/items/57eb0aba542b8e6cdb5c)

---

[目次へ戻る](./readme.md)
