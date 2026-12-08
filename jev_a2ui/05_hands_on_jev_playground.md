# Jevで料理に関する判定をしてみよう【従量課金制】

> [!CAUTION]
> このパートで体験する**Jev Playgroundは従量課金制です。**    
> 実行には、TypeSafeアカウントと、利用する組織のクレジット残高が必要です。  
> 試したい方は[クレジットのチャージ方法｜TypeSafe公式](https://help.typesafe.ai/articles/7771619341-how-do-i-add-credits)で設定を進めてください。

ここではJevを使って、AIに判断や評価をしてもらう体験をします。  
LLMに文章で答えてもらうときとは違い、Jevでは質問の種類に応じて、確率・選択結果・スコアが返ります。

料理「ソースカツ丼」をテーマに扱い、3つの結果を見比べてみましょう。

## 1. 試すアプリケーション

TypeSafe公式Playgroundで、入力した文章をもとにJevの判定を試します。

> <img src="https://i.gyazo.com/31cab25a7302aebd14eb1de0bac0b7e7.png" width="450" alt="ごはんが入っているか聞いた結果は、はいが98％" />

### 1-1. 事前準備

以下衣の色が異なるカツの画像を3枚使用します。  
それぞれリンクを開き、`シェア`→`ダウンロード`をしてください。

1. [衣の色が薄いカツ](https://gyazo.com/fe2700c38ed5dea0b875e7e97cdfa7b0)
2. [衣がきつね色のカツ](https://gyazo.com/2215573b2d848180f94528dbcea0fd3f)
3. [衣が焦げているカツ](https://gyazo.com/19fd17b1edda0581131d0cacd5ad6b0a)

## 2. ハンズオン：3つの判定を試そう

### 2-1. 「はい」「いいえ」の確率を試そう（Noul）

1. [TypeSafe公式Playground](https://console.typesafe.ai/playground)を開き、ログインします。

> <img src="https://i.gyazo.com/e35d71396a02ec408e25d7ab015ac59e.png" width="450" alt="TypeSafeのGoogleログイン画面" />

2. ログイン後、左側のサイドバーで「Playground」が選択され、以下のような画面が表示されていればOKです。

> <img src="https://i.gyazo.com/24a3c6b0df3427b244f6d21b47c4e2c1.png" width="450" alt="ログイン後のPlaygroundにあるStateとQuestionsの入力欄" />

3. 画面左上の State欄に、以下の文章を入力します。

   ```text
   ごはんの上にソースをつけたカツがのっています。
   ```

> <img src="https://i.gyazo.com/18a7821d20e67550bc8de3d0d3ec1f89.png" width="450" alt="State欄に料理の説明を入力した画面" />

4. 画面左下のQuestionsで`noul`を選びます。

> <img src="https://i.gyazo.com/bf10a6294e9336128298b11d8674f72b.png" width="450" alt="Questionsのnoulカード全体を赤枠で囲んだ画面" />

5. 表示されたひな形の`instructions`の引用符の中に、現在入っているテキストを削除し、以下の文章をコピーして貼り付けます。

```text
この料理にはごはんが入っていますか？
```

6. 入力できたら、右下の`Run`ボタンを押します。

> <img src="https://i.gyazo.com/3ee4b3ed9c7a9c7e52a8c6b1a6efc6e1.png" width="250" alt="赤線で示したinstructionsに質問を入力した画面" />

7. 右側のResponseに「はい（true）」の確率が表示されます。この例では98％です。

> <img src="https://i.gyazo.com/31cab25a7302aebd14eb1de0bac0b7e7.png" width="450" alt="ごはんが入っているか聞いた結果は、はいが98％" />

8. 「いいえ」の確率も試してみましょう。    
質問を`この料理には麺が入っていますか？`に変えて、もう一度`Run`ボタンを押してみてください。  
「いいえ」の可能性が高いと読み取れます。

> <img src="https://i.gyazo.com/780ee3ca02869fa0c750de396071fd54.png" width="450" alt="麺が入っているか聞いた結果は、はいが4％" />

### 2-2. 候補から一つ選んでみよう（Choice）

1. Stateはそのままにして、Questionsの内容をすべて選択して削除します。    
表示されたカードから`choice`を選びます。

> <img src="https://i.gyazo.com/82b6fa06a85362d27781a7e39c188854.png" width="450" alt="Questionsのchoiceカード全体を赤枠で囲んだ画面" />

2. `instructions`に現在入っているテキストを削除し、以下の文章をコピーして貼り付けます。

```text
ごはんの上にのっているのはどれですか？
```

> <img src="https://i.gyazo.com/07aa2866d1a04245a085f4c8da82437b.png" width="250" alt="choiceの選択肢を入力する前の画面" />

3. `criteria`の `option_a`、`option_b`、`option_c` に現在入っているテキストは削除し、順に`カツ`、`魚`、`たまご`と入力します。   
入力できたら、右下の`Run`ボタンを押します。 

> <img src="https://i.gyazo.com/a55c75a31b2cd692ffe45f9e92aabf03.png" width="250" alt="choiceにカツ・魚・たまごを入力した画面" />

4. 右側のResponseで、カツが選ばれたことを確認してみてください。

> <img src="https://i.gyazo.com/bff31f84f5cd02033e9c14b1bc5c96b7.png" width="450" alt="カツに対応するoption_aが100％で選ばれた結果" />


### 2-3. カツの衣の色を評価してみよう（Score）

カツの写真を使い、写真で見える衣の色を、揚がり具合の目安として3段階で評価します。

1. `State` 欄に入っている文字を削除し、`/` を入力します。  
表示されたメニューから、事前準備でダウンロードした「衣の色が薄いカツ」の画像をアップロードします。

> <img src="https://i.gyazo.com/eedd67323e61af60eb2958c3f0227ef8.png" width="450" alt="State欄に衣の色が薄いカツの画像をアップロードした画面" />

2. `Questions` 欄の内容を消し、表示されたカードから `score` を選びます。

> <img src="https://i.gyazo.com/f7122efefdd762038c1239b01a11ff03.png" width="450" alt="Questions欄の右上にあるscoreカードを赤枠で示した画面" />

3.  `instructions` の中を、以下の文章に置き換えます。

   ```text
   写真に写っているカツの衣の色を見て、揚げ色を基準に評価してください。
   ```

> <img src="https://i.gyazo.com/be1f3f58e804804a2c2e86a72593dc75.png" width="450" alt="instructionsに衣の色を評価する質問を入力した画面" />

4. `criteria` に次の3つの基準を上から順に入れ、右下の `Run` ボタンを押します。

   ```text
   衣の色が薄く、揚げ色がまだ浅い
   ```
   
   ```text
   衣がきつね色で、揚げ色がちょうどよい
   ```

   ```text
   衣に黒っぽく焦げた部分が目立つ
   ```

> <img src="https://i.gyazo.com/5e56fa2a2cf16a5e713431e7e31635b2.png" width="450" alt="criteriaに3つの評価基準を入力し、右下にRunボタンが表示された画面" />

5. 右側の `Response` でスコアを確認し、判定が「揚げ色がまだ浅い」という評価になっていればOKです。

> <img src="https://i.gyazo.com/bb55f4ca2505c385bb097ce99342b04b.png" width="450" alt="薄い衣のカツはスコア0.02で、0の評価基準が98％と表示された画面" />

6. `State` の画像を「衣がきつね色のカツ」に差し替え、同じ質問と基準で `Run` を押します。  
右側の `Response` で、1の「衣がきつね色で、揚げ色がちょうどよい」が最も高ければOKです。

> <img src="https://i.gyazo.com/1b1e043abf075f15c3d08c64d9602a8d.png" width="450" alt="きつね色の衣のカツはスコア1.01で、1の評価基準が98％と表示された画面" />

7. `State` の画像を「衣が焦げているカツ」に差し替え、同じ質問と基準で `Run` を押します。  
右側の `Response` で、2の「衣に黒っぽく焦げた部分が目立つ」が最も高ければOKです。

> <img src="https://i.gyazo.com/474b1fd06299e500966fc72e6e428d48.png" width="450" alt="焦げたカツの判定結果。スコアは1.99／2で、基準2が99％" />

## 3. Tips

### 3-1. 判定したいことに合わせて質問の種類を選ぼう

| 種類 | どんなときに使う？ | 返ってくる結果 |
| --- | --- | --- |
| Noul | ある条件に当てはまるかを知りたいとき | 「はい」「いいえ」の確率 |
| Choice | 用意した候補の中から一つ選びたいとき | 選ばれた候補と、各候補の確率 |
| Score | 決めた基準に沿って、程度を評価したいとき | 基準に沿ったスコア |
| box | 画像の中で物の位置を知りたいとき | 対象を囲む四角い枠の座標 |

### 3-2. boxとは？

boxは、画像の中で探したいものの位置を、四角い枠の座標で返す質問タイプです。  
たとえば、ソースカツ丼の画像からカツの位置を探すことができます。

> <img src="https://i.gyazo.com/22c14ce0ba8f399e4c834c91489eb358.png" width="250" alt="Questionsの質問タイプ一覧でboxを赤枠で示した画面" />

1. Questionsの内容をすべて選択して削除し、`box`を選びます。
2. [ソースカツ丼のサンプル画像をダウンロードします](https://gyazo.com/fdf67654ea345a961c5b44fffc2ac3c9)。  
   PlaygroundのState欄で `/` を入力し、表示されたメニューから画像をアップロードします。  
   State欄にソースカツ丼の画像が入ったことを確認します。
3. ひな形の`instructions`の引用符の中に、以下の文章を貼り付けます。

   ```text
   画像の中に写っているカツの部分を囲んでください。
   ```
   
4. `Run`ボタンを押し、右側のResponseで枠の座標を確認します。  
   返された枠の位置を元画像と見比べて、指定した部分を囲んでいるか確認してみましょう。

> <img src="https://i.gyazo.com/ab28c58b133bd1541d83268b5ef4457f.png" width="450" alt="boxでソースカツ丼の画像からカツの位置を検出した結果" />

参考：[ソースカツ丼の判定（Xの投稿）](https://x.com/riyu__li/status/2127276979636638156)


## 4. チャレンジ

### 4-1. 普段の業務を題材に試してみよう

問い合わせメールや請求書など、普段の業務から題材を一つ選びます。  
何を判定したいかを考え、**Noul・Choice・Score・box** の中から好きな種類を一つ選んで試してみましょう。

たとえば、問い合わせメールをどの担当に回すかを Choiceで判定したり、請求書の画像から合計金額の位置を、boxで探すことができます。  
練習にはダミーのメールや請求書を使いましょう。

### 4-2. 複数の質問をまとめて聞いてみよう

一つ目の質問を設定したら、その下にある`Add Question`を押して複数の質問をまとめて聞いてみましょう。  
2-1の `noul` と2-2の `choice` の質問を同じQuestionsに設定し、`Run`ボタンを押し、両方の結果を確認してみてください。

例えば、問い合わせメールが届いたときも、同じメールに「すぐに対応が必要ですか？」と「どの担当に回しますか？」をまとめて聞くことができます。  
二つの結果を使えば、急ぎのものは担当部署にすぐ通知し、それ以外は通常の対応順に回すといった流れも設計できます。

## 5. まとめ

今回は、Jevを使って、条件に当てはまるかの判定、候補の選択、基準に沿った評価、画像の中の位置の特定を体験しました。  

Jevを使うと、必要な判定や評価を素早く受け取り、その結果を次の処理に活用できます。  
問い合わせの振り分けなど、普段の業務でどのような判断に使えそうか考えてみましょう。

---

[目次へ戻る](./readme.md)
