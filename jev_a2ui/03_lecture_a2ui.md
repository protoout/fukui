# Generative UIを実現する仕組みの一つ「A2UI」に触れよう

現在（2026年11月時点）、「Generative UI（生成UI）」という技術によって、AIとのチャットでは文章に加えて、表やグラフを表示したり、画面上で候補を選んだりできるようになっています。

使う人の目線で、どのような画面であれば迷わず選べるか表現の幅を知り、今後のプロトタイプ制作に活用できそうなヒントを探してみましょう。

## 1. Generative UI（生成UI）とは

Generative UIとは、AIが会話の内容に合わせて、ボタンやグラフなどを使った画面をその場で組み立てて返す仕組みです。    

### 1-1. 生成AIのテキストチャットとGenerative UIの違い

テキストチャットでは希望を文章で伝えますが、Generative UIではチャットに表示されたカードやフォームを操作して、候補を選んだり条件を変えることができます。  

簡単な質問にはテキスト回答で十分ですが、予約のように複数の項目を入力するときは、カレンダーで空いている日や時間帯を見ながら選べると、希望の日時を指定しやすくなります。

**■ 例：旅行の計画をする場面**

生成AIに「福井旅行に行きます。プランを3つ出してください」と頼むと、左のテキストチャットでは、3つのプランが文章で返ってきます。  
気に入ったプランがあれば、「定番満喫コースでお願いします」と入力して、希望を伝えます。

一方で右のGenerative UIでは、予算の目安がカードで表示され、観光スポットやグルメなどの項目ごとにプランの違いを視覚的に比べることができます。

> <img src="https://i.gyazo.com/81dd80230b39fa3a2e6cc63b61676b04.png" width="70%" alt="福井旅行の3つのプランを、左は文章で、右はカードと比較表で表示した例" />

### 1-2. Generative UIを試すには

Generative UIは、ブラウザのデモや公開サンプルで試すことができたり、自分のアプリに組み込んで使う方法もあります。  
また、ChatGPT、Gemini、Claudeなど、Generative UIに対応する身近な生成AIサービスでも体験することが可能です。  
 
- **ChatGPTのIntelligent UI**：質問に合わせて、操作できるグラフやフォームがチャット内に表示されます。   
参考：[ChatGPT公式ヘルプ](https://help.openai.com/en/articles/20001598-intelligent-ui-in-chatgpt)
- **GoogleのGemini**：条件を変えながら結果を確認できるグラフやシミュレーションを生成できます。   
参考：[Google公式ブログ](https://blog.google/innovation-and-ai/products/gemini-app/3d-models-charts/)
- **AnthropicのClaude Artifacts**：会話の横にダッシュボードや小さなツールを作り、その場で操作できます。  
参考：[Claude公式ヘルプ](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)

> <img src="https://i.gyazo.com/431f2cbacc4a483411d069ceb79aa2b6.png" width="70%" alt="ChatGPT・Gemini・Claudeで生成した旅行プランの画面を並べた比較" />

### 1-3. Generative UIをアプリに組み込むには

自分のアプリに組み込む場合は、どのような方法があるのでしょうか。

たとえば旅行アプリで宿の写真と料金を表示するのであれば、アプリ側で紹介カードを作っておくことも、AIに写真や料金の並べ方を決めてもらうこともできます。  
このように、アプリ側で何を用意し、AIに何を決めてもらうかによって、実装方法が変わります。  

ここでは、開発者向けに実装方式を比較しているGoogle Cloudの解説を例に、3つの方法を紹介します。 

| 実装方法 | 宿の写真と料金を表示する場合 | 	関連技術の例 |
| --- | --- | --- |
| 静的（Static） | AIが用意済みの宿カードを選び、アプリが決まった位置に写真と料金を入れます。 | Vercel AI SDK UI、CopilotKit Tool Rendering |
| 宣言型（Declarative） | AIが「左に写真、右に料金」と指定し、アプリが手元の部品を組み合わせて表示します。 | **A2UI**、Open-JSON-UI |
| 自由形式（Open-Ended） | AIが写真と料金を並べる画面のコードを生成し、アプリが表示します。 | MCP Apps |

参考：[Google CloudによるGenerative UIの解説](https://cloud.google.com/discover/generative-ui?hl=ja)

#### ◼️ 参考資料（Google Cloud以外の解説）

- [CopilotKitの開発者向けガイド](https://copilotkit-public-assets.s3.us-east-1.amazonaws.com/socials/generative-ui-guide.pdf#page=5)：CopilotKitのガイドでも、画面構成の自由度に応じて「静的」「宣言型」「自由形式」の3つを紹介しています。
- [koromo「Generative UI完全ガイド」](https://koromo.io/blog/llm-generative-ui-guide/)：AIが画面のコードを生成する方式と、用意済みの画面部品を使う方式の2つに整理しています。 

## 2. A2UIについて

従来のGenerative UIの実装には、次のような課題がありました。

- **操作の自由度**：用意済みの画面では、新しい操作を追加しにくい。
- **見た目の一貫性**：AIが生成した画面コードでは、既存のデザインにそろえにくい。
- **安全性**：AIが生成したコードを実行するには、安全対策が必要。
- **別のアプリへの展開**：指示の形式が違うと、アプリごとに調整が必要。

こうした課題を背景に、Googleは2025年12月に **「A2UI（Agent-to-UI）」** をオープンソースで公開しました。

**A2UIは、AIエージェントが「どの部品をどう並べるか」を共通の形式でアプリに伝えるための「プロトコル（通信ルール）」** です。  
対応するアプリは、受け取った指示に沿って、用意している部品で画面を組み立てます。

> プロトコル：機器やアプリが情報をやり取りするときの共通の決まりのこと 

参考：[GoogleによるA2UIの初回発表](https://developers.googleblog.com/en/introducing-a2ui-an-open-project-for-agent-driven-interfaces/)

2026年11月には **A2UI 1.0** が登場しました。

参考：[GoogleによるA2UI 1.0の公開発表（2026年11月）](https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences/)

### 2-1. A2UIの実装例

#### ① Gemini Notebook｜スライド作成前の設定

スライドを作る前に、発表用か詳しい資料かを選び、条件などを指定することができます。  
A2UIは、こうした選択や設定の確認に使うカードに採用されています。

> <img src="https://i.gyazo.com/9b8a0de21d1c584571fe091e893b81c5.png" width="60%" alt="Gemini Notebookでスライドの形式と重点を置くトピックを選ぶ画面" />

参考：[A2UI公式の活用事例](https://a2ui.org/built-with-a2ui/)

#### ② Oracle × Gemini Enterprise｜在庫管理の実装サンプル

Oracleのエージェントが在庫移動案や承認ボタンの構成をA2UIで伝え、Gemini Enterpriseが画面を組み立てています。  
別々の会社が作ったシステムの間で、画面の指示をやり取りする例です。

参考：[Oracle公式の実装記事](https://blogs.oracle.com/developers/develop-a2ui-and-mcp-apps-with-oracle-ai-database-and-the-java-mcp-toolkit-running-in-google-gemini-enterprise-app-chatgpt-and-claude#:~:text=Run%20Native%20A2UI%20in%20Gemini%20Enterprise)

#### ③ Alation × Claude｜同じ分析レポートを2つのアプリで表示

データカタログ製品システムの「Alation」がA2UIで記述した分析レポートを、自社アプリでもClaudeのチャット内でも表示することができます。  
公式記事では、同じ指標カードやグラフが2つの画面に表示される様子を見比べることが可能です。

参考1：[Alation公式の画面比較記事](https://www.alation.com/blog/a2ui-traceable-ai-answers/)　  
参考2：[Alation公式の技術解説](https://www.alation.com/blog/a2ui-mcp-apps-component-catalog/)

### 2-2. A2UIの仕組みに触れよう

では、航空便のカードのような画面は、どのように表示されるのでしょうか。ここでは、宿のカードを例に見ていきます。  

アプリには、画像や文字、ボタンなどの画面部品（コンポーネント）が用意されています。     

> <img src="https://i.gyazo.com/f5417fd2cc4141f66e84d526a869c6d3.png" width="60%" alt="A2UI Playgroundの標準コンポーネント一覧を青枠で示した画面" />

参考：[A2UI Playgroundのコンポーネント一覧](https://a2ui.open.bot/components)

**カタログ**には、AIが使える部品と、部品ごとに何を指定できるかがまとまっています。  
たとえば文字を表示する部品には、表示したい文字を指定することができます。

参考：[A2UI公式ドキュメント「Catalogs」](https://a2ui.org/concepts/catalogs/)

AIはカタログをもとに、使う部品や並べ方など表示する内容を指定し、アプリはその指示を受け取り、用意した部品で画面を組み立てます。  
利用者が「選ぶ」ボタンを押すと、アプリはどの宿が選ばれたかをAIに返すことができます。  

A2UIでは、AIとアプリのやり取りに、コンピューターが読み取りやすいデータ形式である **JSON** を使います。    
JSONでは、たとえば `"text": "森の宿"` のように、「項目名」と「値」を組み合わせて情報を表すことができます。 

> <img src="https://i.gyazo.com/22c88961515eb46306007799011f9fe8.png" width="70%" alt="AIからアプリへの表示の指示と、アプリからAIへの選択結果を示した図" />
>
> OpenAI（ChatGPT）による生成


### 2-3. 参考記事

- [A2UI Quickstart](https://a2ui.org/quickstart/) — 公式サンプルの動かし方を確認できます。
- [A2UI公式GitHubリポジトリ](https://github.com/a2ui-project/a2ui) — サンプルコードを確認したり、GitHub Codespacesで試すことができます。

A2UIの公式サンプル「Travel A2UI」では、旅行の条件に応じて表示されるフライトの候補や旅程を、ブラウザ上で確認できます。
AIがA2UIで画面の構成を伝え、アプリが用意したカードなどの部品を使って表示します。  

> <img src="https://i.gyazo.com/6cb24472de3e74ed93bfdb297bc981b3.png" width="70%" alt="Travel A2UIで沖縄旅行の帰りの航空便を比較する画面" />

> <img src="https://i.gyazo.com/1c500b0c58fe61ef7c26c38eeda49f4c.png" width="70%" alt="Travel A2UIで沖縄旅行の日ごとの予定と、選んだ航空便・宿泊先を表示した画面" />

参考：[A2UIの公式サンプル「Travel A2UI」](https://a2ui.org/quickstart/step-by-step/)


#### 活用事例など

- [【Generative UI】3Dアバターとの対話体験を壊さない設計 - ホワイトボードAIエージェントを作った話](https://qiita.com/Takenoko4594/items/a39a8123a6d4e4962022)
- [A2UIの仕組みを整理して動かしてみる](https://zenn.dev/rh820/articles/0e9950c7af40f4)
- [AWS Summit で感じた Generative UI の可能性](https://zenn.dev/aws_japan/articles/a0a738c0834b70)
- [【A2UI x AG-UI】CopilotKit と StrandsAgentsを使ってA2UI(v0.9)に対応したAIエージェントを作ってみる](https://qiita.com/Takenoko4594/items/dab65ccac9038fa2ad6b)
- [Google A2UI 入門：Angular で「喋るUI」を扱ってみる](https://qiita.com/shida_h/items/57eb0aba542b8e6cdb5c)

---

[目次へ戻る](./readme.md)
