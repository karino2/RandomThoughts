[[強化学習]]の[[ImitationLearning]]の一種の[[InverseRL]]の一種。

- [Stanford CS234 Reinforcement Learning I Policy Search 3 I 2024 I Lecture 7 - YouTube](https://www.youtube.com/watch?v=4ngb0IZTg8I&list=PLoROMvodv4rN4wG6Nk6sNpTEbuOSosZdX&index=8)
- [ICML Apprenticeship Learning via Inverse Reinforcement Learning.pdf](https://icml.cc/Conferences/2004/proceedings/papers/335.pdf) 元論文
- Holderの不等式はこちら＞[ヘルダーの不等式とその証明 - 数学の景色](https://mathlandscape.com/holder/)

良くこの論文はApprenticeship Learningとしても参照される手法だが、Apprenticeship LearningはImitation Learningの事らしい。

## 概要

- Imitation Learningの問題設定（データ）
- 暗黙のRに従って行動するという前提（InverseRL）
- [[LinearFeatureReward]]

という仮定の元にRを再現する事と、そのRを使って良いポリシーを学習する事をあわせて考えると、
R自体の再現が完全でなくてもポリシーが十分に良いと保障出来るようなアルゴリズムが構築出来る。

## アルゴリズム

![imgs/ImitationLearning/0006.png](imgs/ImitationLearning/0006.png)
![imgs/ImitationLearning/0007.png](imgs/ImitationLearning/0007.png)

## Feature Expectation

アルゴリズムで出てきた以下の式をFeature Expectionと呼ぶ。

![imgs/ImitationLearning/0008.png](imgs/ImitationLearning/0008.png)

これは[[LinearFeatureReward]]でも出てきた $\mu$ で、デモンストレーションのデータではフィーチャーのカウント。
算出しているポリシーからはstate（に対応するフィーチャー）の期待値となる。

Feature MatchingはFeature Expectationを一致させるようにウェイトのwを選び、そのRに対してRLでポリシーを学習する手法、と言える。

Feature Expectationを一致させる、というのは、デモンストレーションからカウントしたstateと期待値を一致させていく、ということになる。

### フィーチャーマッチングの例

[Lecture 21 Maximum Entropy Inverse RL, Adversarial imitation learning - YouTube](https://www.youtube.com/watch?v=oYQupraTcVc&list=PLpIxOj-HnDsNfvOwRKLsUobmnF2J1l5oV&index=23) この動画で、例示されている文章は分かりやすい。

実際の人間のドライバーの運転と同じ目的地にたどり着くために、
ドライバーが道を130km走って橋を10個越えたら、
ポリシーから期待される結果も130km走って橋を10個越える、という風になるようにする、というような例が6:28のあたりで述べられている。

フィーチャーというのがstateからそうしたカウント出来る具体的な何かで、それをカウントしてそのカウントがマッチするようなポリシーを学習する、というのがフィーチャーマッチングという話のようだ。

## 解釈

「エキスパートと同じポリシーを学習した、と言う為の十分条件は何か？」という問いに対して、
「そのポリシーが生成するトラジェクトリーを一致させれば良い、
さらに言えばトラジェクトリーを、割引率も入れて求めたstateの期待値（分布）が一致していれば良い」
というのが一つの答えだと分かった、
というのがFeature Matching。

[[LinearFeatureReward]]を考えるなら、sに応じたリワードが得られるのだから、
トラジェクトリーの中のsの個数の内訳と（割引率を考慮して）同じ個数の内訳になれば同じリワードになるのは、まぁ当たり前と言えば当たり前ではある。

という訳で、フィーチャーがマッチするようにポリシーを学習していく。
その方法としては、

1. ポリシーからフィーチャーの期待値を出して、エキスパートとの差分が最大になるwを探す（[[LinearFeatureReward]]参照）
2. そのwからRを求めて、そのRからポリシーを学習する

を繰り返す、というもの。

フィーチャー、つまりトラジェクトリーがマッチするように学習していき、トラジェクトリーがマッチすればポリシーは十分に良いものだ、というのがFeature Matching。

## 課題

- 同じポリシーを返すリワード関数は無数に存在し、そのうちのどれが良いかは分からない
- フィーチャーカウントが一致するポリシーも無数に存在し、そのうちどれが良いかは分からない

こうした曖昧さに対してのアプローチの一つに[[MaximumEntropyInverseRL]]がある。

ちなみにGenerative adversarial imitation learningというアプローチもあるらしい。Gail（ゲイル）と動画内では呼んでいた。