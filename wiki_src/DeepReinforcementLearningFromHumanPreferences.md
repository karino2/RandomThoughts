[[強化学習]]の[[RLHF]]の[[論文]]。[[原論文から解き明かす生成AI]]の4章でも取り上げている。

[arxiv: 1706.03741 Deep reinforcement learning from human preferences](https://arxiv.org/abs/1706.03741)

トラジェクトリーの一部を取り出して人間にどちらが良いか評価させる。
変な棒にバク転を学習させるデモ動画。面白いな。 [Learning from human preferences - OpenAI](https://openai.com/index/learning-from-human-preferences/)

## 実際のリワードのネットワーク

lossから実際に計算するにはリワードの関数形が必要だよなぁ、
と調べたいたら、AppendixのA.1, A.2にこの辺の記述がある。

### A.1 Simulated Robotics Tasksでのリワード関数

2レイヤーで64 hidden unitsのニューラルネット で非線形は leaky ReLU で入れたとの事。
どうも入力が良く分からないが、タイムステップがだいたい15から60だ、と言っているのでトルクのfloat値とかをFully connected perceptronにつなげる感じなのかな？

### A.2 Atariでのリワード関数

入力が84x84の画像を4フレーム分集めたもの。

リワードは4レイヤーCNNで7x7, 5x5, 3x3, 3x3で、その後にサイズ64のFully connected layerだとか。ずいぶんしょぼいな。

## 細々とした話

### 人間の入力のエラーの見積もり

10%でランダムに選ぶ、という前提を入れるらしい。（2.2.3より）

### 尋ねる対象の選び方(2.2.4)

リワードpredictorはアンサンブルで持っていて、
長さkのトラジェクトリーをたくさんサンプルしてpredictorにかけた結果の間のばらつきが大きい部分を尋ねるらしい。（2.2.4）