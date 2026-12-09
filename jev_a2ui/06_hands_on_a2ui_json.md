# JSONから画面を表示して、A2UIの裏側を体験しよう

A2UIは、AIが考えた画面の構成をアプリに伝える、裏側の仕組みです。  
このハンズオンでは、AIが画面の指示をJSONで作り、アプリがそれを読み取って画面を組み立てます。  

JSONを自分で受け渡し、AIとアプリがそれぞれ何をしているのかを触りながら体験してみましょう。

## 1. 試す仕組み

CodePenで作成したアプリ上で、AIが作ったJSONを貼り付けると、観光スポットを選べる画面を表示できる仕組み

> <img src="https://i.gyazo.com/7d979dec886ef05af32689266db17670.png" width="450" alt="福井限定 A2UI体験アプリの完成例" />

> <img src="https://i.gyazo.com/0453e93e715346db19b646c351b41743.png" width="450" alt="JSONから表示した観光スポットと旅行スタイルの選択画面" />

サンプルアプリ：[福井限定 A2UI体験アプリの完成例（CodePen）](https://codepen.io/editor/riyu_11/pen/01a2361c-5aa4-78a1-bda0-2295120ce060)

## 2. ハンズオン

### 2-1. CodePenで体験アプリを作る

1.  [CodePen](https://codepen.io/)にログインし、左上の `New Pen` をクリックします。

> <img src="https://i.gyazo.com/3ad644f2c3cbc88c6b41d8e8ee484f22.png" width="450" alt="既存の作品を黒塗りし、左上のNew Penボタンを赤枠で示したCodePenの画面" />
   
2. 新しいPenが開きます。

> <img src="https://i.gyazo.com/96184c9aad8ce2748df7e206d15a81da.png" width="450" alt="新規Penの初期コード" />
  

3. `index.html` と `style.css` に入っている初期コードをすべて消しましょう。  
（`script.js` にコードが入っている場合は、その内容も消します。）

> <img src="https://i.gyazo.com/56dcfd52321df354f494a45956c03267.png" width="450" alt="初期コードを消した画面" />

4. 以下のHTMLコードを全文コピーし、左上の `index.html` 欄に貼り付けます。

<details>
<summary>貼り付けるHTMLを表示</summary>

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>福井限定 A2UI体験アプリ</title>
  <style>
    :root {
      color-scheme: light;
    }

    body {
      font-family: sans-serif;
      max-width: 800px;
      margin: 20px auto;
      padding: 16px;
      background: #f5f5f5;
      color: #222;
    }

    textarea {
      width: 100%;
      height: 300px;
      box-sizing: border-box;
      font-family: monospace;
      font-size: 14px;
      padding: 12px;
      color: #222;
      background: #fff;
      border: 1px solid #ccc;
      border-radius: 8px;
    }

    #presets {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    #presets button {
      padding: 8px 16px;
      background: white;
      color: #222;
      border: 1px solid #ccc;
      border-radius: 6px;
      cursor: pointer;
    }

    #presets button:hover {
      background: #e8e8e8;
    }

    #render {
      margin: 12px 0;
      padding: 12px 24px;
      background: #2563eb;
      color: white;
      border: none;
      border-radius: 6px;
      cursor: pointer;
    }

    #preview {
      background: white;
      color: #222;
      border: 1px solid #ddd;
      border-radius: 12px;
      padding: 24px;
      min-height: 100px;
    }

    #log {
      background: #eee;
      color: #222;
      padding: 16px;
      border-radius: 8px;
      white-space: pre-wrap;
      overflow-wrap: anywhere;
      min-height: 24px;
    }
  </style>
</head>
<body class="a2ui-light">
  <h1>福井限定 A2UI体験アプリ</h1>
  <p>AIが作ったJSONを使って、操作できる画面を表示してみましょう。</p>

  <h3>サンプルを選ぶ</h3>
  <div id="presets"></div>

  <h3><label for="json">画面の指示（A2UI JSON）</label></h3>
  <textarea id="json" spellcheck="false"></textarea>
  <button id="render" type="button">画面を表示する</button>

  <h3>プレビュー</h3>
  <div id="preview"></div>

  <h3>操作で送られたデータ</h3>
  <pre id="log" aria-live="polite"></pre>

  <script type="module">
    import { A2uiSurface } from "https://esm.sh/@a2ui/lit@0.16.0";
    import { MessageProcessor } from "https://esm.sh/@a2ui/web_core@0.16.1";
    import { basicCatalog } from "https://esm.sh/@a2ui/web_core@0.16.1/catalogs/basic/v1";

    const editor = document.querySelector("#json");
    const preview = document.querySelector("#preview");
    const log = document.querySelector("#log");
    const presetArea = document.querySelector("#presets");

    function createMessages(components, dataModel = {}) {
      return [
        {
          version: "1.0",
          createSurface: {
            surfaceId: "demo",
            catalogId: basicCatalog.id,
            dataModel
          }
        },
        {
          version: "1.0",
          updateComponents: {
            surfaceId: "demo",
            components
          }
        }
      ];
    }

    // ランチ：3つのボタンから選ぶ。
    const lunchOptions = [
      { id: "katsudon", label: "ソースカツ丼" },
      { id: "saba_sushi", label: "焼き鯖寿司" },
      { id: "oroshi_soba", label: "おろしそば" }
    ];

    const fukuiLunch = createMessages([
      {
        id: "root",
        component: "Column",
        children: ["title", "description", "choices"]
      },
      {
        id: "title",
        component: "Text",
        text: "ランチ"
      },
      {
        id: "description",
        component: "Text",
        text: "お昼は何にしますか？"
      },
      {
        id: "choices",
        component: "Row",
        children: lunchOptions.map(({ id }) => id)
      },
      ...lunchOptions.flatMap(({ id, label }) => [
        {
          id,
          component: "Button",
          child: `${id}_label`,
          action: {
            event: {
              name: "choose_lunch",
              context: { menu: label }
            }
          }
        },
        {
          id: `${id}_label`,
          component: "Text",
          text: label
        }
      ])
    ]);

    // 恐竜博物館：見たい展示にチェックを入れる。
    const dinosaurMuseum = createMessages([
      {
        id: "root",
        component: "Column",
        children: ["title", "description", "skeletons", "fossils", "confirm"]
      },
      {
        id: "title",
        component: "Text",
        text: "恐竜博物館で見たい展示"
      },
      {
        id: "description",
        component: "Text",
        text: "気になる展示にチェックを入れてください。"
      },
      {
        id: "skeletons",
        component: "CheckBox",
        label: "恐竜の全身骨格",
        value: { "@path": "/skeletons" }
      },
      {
        id: "fossils",
        component: "CheckBox",
        label: "化石の展示",
        value: { "@path": "/fossils" }
      },
      {
        id: "confirm",
        component: "Button",
        variant: "primary",
        child: "confirm_label",
        action: {
          event: {
            name: "confirm_exhibits",
            context: {
              skeletons: { "@path": "/skeletons" },
              fossils: { "@path": "/fossils" }
            }
          }
        }
      },
      {
        id: "confirm_label",
        component: "Text",
        text: "選んだ展示を確認する"
      }
    ], {
      skeletons: false,
      fossils: false
    });

    // 越前がにのお店：人数と福井駅からの距離の目安を選ぶ。
    const echizenCrab = createMessages([
      {
        id: "root",
        component: "Column",
        children: ["title", "party_size", "distance_meters", "confirm"]
      },
      {
        id: "title",
        component: "Text",
        text: "越前がにのお店"
      },
      {
        id: "party_size",
        component: "ChoicePicker",
        label: "何人で食べますか？",
        variant: "mutuallyExclusive",
        options: [
          { label: "1人", value: "1" },
          { label: "2人", value: "2" },
          { label: "3人", value: "3" },
          { label: "4人", value: "4" }
        ],
        value: { "@path": "/partySize" }
      },
      {
        id: "distance_meters",
        component: "Slider",
        label: "福井駅からの距離の目安（m）",
        min: 100,
        max: 2000,
        value: { "@path": "/maxDistanceMeters" }
      },
      {
        id: "confirm",
        component: "Button",
        variant: "primary",
        child: "confirm_label",
        action: {
          event: {
            name: "confirm_crab_search",
            context: {
              partySize: { "@path": "/partySize" },
              maxDistanceMeters: { "@path": "/maxDistanceMeters" }
            }
          }
        }
      },
      {
        id: "confirm_label",
        component: "Text",
        text: "条件を確認する"
      }
    ], {
      partySize: ["2"],
      maxDistanceMeters: 500
    });

    const presets = {
      "ランチ": fukuiLunch,
      "恐竜博物館": dinosaurMuseum,
      "越前がにのお店": echizenCrab
    };

    Object.entries(presets).forEach(([name, messages]) => {
      const button = document.createElement("button");
      button.type = "button";
      button.textContent = name;

      button.addEventListener("click", () => {
        editor.value = JSON.stringify(messages, null, 2);
      });

      presetArea.appendChild(button);
    });

    function renderUI() {
      preview.replaceChildren();
      log.textContent = "";

      try {
        const data = JSON.parse(editor.value);

        if (!Array.isArray(data)) {
          throw new Error("JSON配列を入力してください。");
        }

        const processor = new MessageProcessor([basicCatalog], (action) => {
          log.textContent = JSON.stringify(action, null, 2);
        });

        processor.onSurfaceCreated((surface) => {
          const element = document.createElement("a2ui-surface");
          element.surface = surface;
          preview.appendChild(element);
        });

        processor.processMessages(data);

        if (!preview.children.length) {
          log.textContent = "画面を表示できませんでした。";
        }
      } catch (error) {
        console.error(error);
        log.textContent = error.stack || error.message;
      }
    }

    document.querySelector("#render").addEventListener("click", renderUI);

    editor.value = JSON.stringify(fukuiLunch, null, 2);
    renderUI();
  </script>
</body>
</html>
```

</details>

> <img src="https://i.gyazo.com/709b6251192ca08591d517d702ef6dbd.png" width="450" alt="HTMLを貼り付けた直後のプレビュー" />

右側に体験アプリのプレビューが表示されます。

### 2-2. サンプルのJSONから画面を表示してみよう

1. 右側の `サンプルを選ぶ` で `恐竜博物館` を押します。  
`画面の指示（A2UI JSON）` 欄が自動で入力されたら、`画面を表示する` ボタンを押します。

> <img src="https://i.gyazo.com/28e70f10cc10667d5ce4c06613678e8d.png" width="450" alt="恐竜博物館を選び、画面の指示にサンプルJSONが入った状態" />

2. プレビューに表示された展示にチェックを入れ、`選んだ展示を確認する` ボタンを押します。  
`操作で送られたデータ` 欄で、選んだ展示の値が `true（選んだ）` になっていることを確認してみてください。

> <img src="https://i.gyazo.com/843db51d1d576661e2f38d890aad3f9c.png" width="450" alt="恐竜の全身骨格を選んだプレビューと送信データ" />

他のサンプルも試してみましょう。

### 2-3. AIに新しい画面の指示を作ってもらおう

1. 以下の`サンプルプロンプトを表示する` を開き、全文コピーします。

<details>
<summary>サンプルプロンプトを表示する</summary>

```md
あなたはA2UI（Agent-to-User Interface）のUI生成エージェントです。

私が指定する内容に合わせて、A2UI 1.0の仕様に準拠したUIのJSONを生成してください。  

## 実行環境

- A2UI 1.0
- 公式Lit Renderer
- @a2ui/lit@0.16.0
- @a2ui/web_core@0.16.1
- Basic Catalog

## JSON生成ルール

- JSON配列として出力してください。
- versionは必ず文字列の"1.0"にしてください。
- createSurfaceとupdateComponentsの2つのメッセージを含めてください。
- surfaceIdは"demo"に統一してください。
- catalogIdは"https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json"にしてください。
- ルートコンポーネントのidは"root"にしてください。
- 各コンポーネントには一意のidとcomponentを指定してください。
- コンポーネントはupdateComponents.componentsの配列に定義してください。
- RowやColumnのchildrenには子コンポーネントのidの配列を指定してください。
- CardやButtonのchildには子コンポーネントのidを指定してください。
- Buttonのイベントはaction.event.nameで指定してください。
- 入力コンポーネントの初期値はcreateSurface.dataModelに定義してください。
- データバインディングには{"@path": "/変数名"}という形式を使用してください。
- ユーザーの入力値をボタンのイベントに含める場合はaction.event.contextを使用してください。
- A2UI 0.8や0.9など、他のバージョンの仕様を混ぜないでください。
- UIの表示テキストにはMarkdown記法（#、##、**など）を使用しないでください。
- HTML、CSS、JavaScriptを生成せず、JSONのみを出力してください。

## 利用可能なコンポーネント

Text、Image、Icon、Row、Column、List、Card、Divider、Button、TextField、CheckBox、ChoicePicker、Slider、DateTimeInput、Tabs、Modal、Video、AudioPlayer

コンポーネントのプロパティは公式仕様に従い、存在しないプロパティを作らないでください。

## 公式リファレンス

https://a2ui.org/reference/components/

https://a2ui.org/concepts/data-binding/

https://a2ui.org/specification/v1.0-basic-catalog-implementation-guide/

## UIの概要

福井旅行の行き先を選ぶ画面を作ってください。

恐竜博物館、東尋坊、永平寺、一乗谷朝倉氏遺跡、あわら温泉を、それぞれ短い紹介文付きのカードで表示してください。

行き先は複数選択でき、旅行スタイルは「観光を満喫」「グルメ重視」「のんびり旅行」「体験・アクティビティ」から一つ選択できるようにしてください。

最後に「旅行プランを作成する」ボタンを配置し、選択した行き先と旅行スタイルをイベントデータに含めてください。
```

</details>

2. 生成AIサービスのチャット欄に貼り付けて送ります。

> <img src="https://i.gyazo.com/8819a497e16f4c459c96be00a8b883aa.png" width="450" alt="ChatGPTのチャット欄にサンプルプロンプトを貼り付けた状態" />

3. AIが生成したJSONを全文コピーし、CodePenの `画面の指示（A2UI JSON）` 欄の内容に貼り付けます。  
貼り付けできたら、`画面を表示する` をボタンを押します。

> <img src="https://i.gyazo.com/2a86b5222b86c88ce781703ea7754be8.png" width="450" alt="観光スポットのJSONを貼り付けた画面" />

4.  プレビューで観光スポットを複数選び、旅行スタイルを一つ選んで `旅行プランを作成する` ボタンを押します。

> <img src="https://i.gyazo.com/0453e93e715346db19b646c351b41743.png" width="450" alt="観光スポットと旅行スタイルの選択画面" />

5. `操作で送られたデータ` 欄の内容をコピーしてみましょう。  
ここには、ボタンを押したときにアプリが受け取ったデータが表示されます。   

> <img src="https://i.gyazo.com/0cc9a05e870d0659fcdb528fe62a5086.png" width="450" alt="選択した条件の送信データ" />

選択を変えてもう一度ボタンを押し、送られた行き先や旅行スタイルの値が変わることを確かめてみてください。 

### 2-4. 旅行の日数を選べるようにする

1. 同じチャットで、次のプロンプトを送ります。

   ```text
   現在の福井の観光スポット選択画面に、旅行の日数を選ぶ欄を追加してください。
   ```

> <img src="https://i.gyazo.com/30ec6e748bbe9e0bfc1d83f2bb17d0d1.png" width="450" alt="日数を追加する指示をチャット欄に入力した画面" />


2. 返ってきたJSONを `画面の指示（A2UI JSON）` 欄に貼り替え、`画面を表示する` ボタンを押します。  

> <img src="https://i.gyazo.com/38e8bbaf59239bc8cfdd2148d6a99120.png" width="450" alt="日数を追加したJSON" />

3. 好きな日数を選んで `旅行プランを作成する` ボタンを押します。  
`操作で送られたデータ` に、観光スポットに加えて選んだ日数の値も含まれていることを確認してみてください。

> <img src="https://i.gyazo.com/080d8619fb5fb50faa7930a71bdc212d.png" width="450" alt="2泊3日を選択したときの送信結果" />

## 3. Tips

### 3-1. JSONがうまく表示されない場合

AIが生成したJSONは、必ずしも指定した実行環境の仕様に準拠しているとは限りません。  
A2UIのバージョンや公式リファレンスをプロンプトに記載していても、AIが存在しないプロパティや設定値を生成する場合があります。

#### ◼️ エラーログを確認する

CodePenの画面右上のメニューをクリックし、Console（コンソール）を開きます。    
表示されたエラーログをコピーし、AIにも相談してみましょう。

> <img src="https://i.gyazo.com/3f290229d3a5e414d9fbf9a00617cf48.png" width="450" />

#### ◼️ 公式リファレンスをもとにAIと修正しよう

[A2UI 1.0 Basic Catalog 公式リファレンス](https://a2ui.org/specification/v1.0-basic-catalog-implementation-guide/)を添えて、AIにJSONの修正を依頼してみましょう。

### 3-2. カタログでほかの部品を見てみよう

今回のハンズオンで使う部品は[A2UI 1.0 基本カタログの部品一覧](https://a2ui.org/specification/v1.0-basic-catalog-implementation-guide/#1-components)です。   
部品一覧を開いて、画像を表示する部品や日付を選ぶ部品など、ほかにどんな部品があるか見てみましょう。

【今回登場したComponents】

| 部品名 | 画面での使い方 |
| --- | --- |
| `Card` | 観光スポットの名前と紹介文をひとまとめに表示する |
| `CheckBox` | 恐竜博物館で見たい展示にチェックを入れる |
| `ChoicePicker` | 観光スポットは複数、旅行スタイルや日数は一つ選ぶ |
| `Button` | 「旅行プランを作成する」を押して、選んだ条件をアプリに送る |


## 4. チャレンジ

### 4-1. 普段の業務を、操作できる画面にしてみよう

申請やアンケート、日程調整など、普段の業務から一つ選びます。  
文章でやり取りしている内容のうち、どれを入力欄や選択肢にすると操作しやすいか考えてみましょう。

### 4-2. 現状のアプリで、他の部品も試してみよう

3.Tipsを参考に、気になる部品を一つ選びましょう。    
Componentsで選んだ部品を指定して、どんな表示になるか試してみてください。  

## 5. まとめ

今回のハンズオンでは、AIが作ったJSONを体験アプリに自分で貼り付け、アプリが画面を組み立て、選んだ内容を受け取るまでの流れを体験しました。  
実際のアプリでは、このJSONの受け渡しを自動化できます。

A2UIは画面の指示を伝える共通ルール（プロトコル）です。  
同じカタログに対応するアプリなら、共通の形式で書かれた画面の指示を受け取ることができます。

普段の業務でも、使う人が何を見て、どんな入力欄や選択肢があれば迷わず操作できるかを考え、画面づくりのヒントにしてみましょう。

---

[目次へ戻る](./readme.md)
