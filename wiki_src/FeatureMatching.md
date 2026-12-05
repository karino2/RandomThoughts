[[強化学習]]の[[ImitationLearning]]の一種の[[InverseRL]]の一種。

- [Stanford CS234 Reinforcement Learning I Policy Search 3 I 2024 I Lecture 7 - YouTube](https://www.youtube.com/watch?v=4ngb0IZTg8I&list=PLoROMvodv4rN4wG6Nk6sNpTEbuOSosZdX&index=8)
- [ICML Apprenticeship Learning via Inverse Reinforcement Learning.pdf](https://icml.cc/Conferences/2004/proceedings/papers/335.pdf) 元論文
- Holderの不等式はこちら＞[ヘルダーの不等式とその証明 - 数学の景色](https://mathlandscape.com/holder/)

良くこの論文はApprenticeship Learningとしても参照される手法だが、Apprenticeship LearningはImitation Learningの事らしい。

## 概要

- Imitation Learningの問題設定（データ）
- 暗黙のRに従って行動するという前提（InverseRL）
- Linear Feature Reward

という仮定の元にRを再現する事と、そのRを使って良いポリシーを学習する事をあわせて考えると、
R自体の再現が完全でなくてもポリシーが十分に良いと保障出来るようなアルゴリズムが構築出来る。

## アルゴリズム

![imgs/ImitationLearning/0006.png](imgs/ImitationLearning/0006.png)
![imgs/ImitationLearning/0007.png](imgs/ImitationLearning/0007.png)

## Feature Expectation

アルゴリズムで出てきた以下の式をFeature Expectionと呼ぶ。

![imgs/ImitationLearning/0008.png](imgs/ImitationLearning/0008.png)

Feature MatchingはFeature Expectationを一致させるようにウェイトのwを選び、そのRに対してRLでポリシーを学習する手法、と言える。

## 解釈

$\mu$ さえ一致させれば、リワードも一致することが保証されるのが最初に述べていること。

[[InserseRL]]のLinear Feature Rewardでエキスパートが全ての他の分布を上回るようにwを決めれば良い、という話になっていた。

このことから、

1. $\mu$を近づける
2. 近づけた $\mu$  のRを計算
3. Rを使って強化学習