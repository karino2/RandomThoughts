[[強化学習]]の[[ImitationLearning]]の[[InverseRL]]の一種。
エキスパートのtrajectoryが確率的なものとして解釈する、[[FeatureMatching]]の発展版。

- [Stanford CS234 Reinforcement Learning I Offline RL 1 I 2024 I Lecture 8 - YouTube](https://www.youtube.com/watch?v=IEbuJtjqtMU&list=PLoROMvodv4rN4wG6Nk6sNpTEbuOSosZdX&index=8)
  - [Lecture 21 Maximum Entropy Inverse RL, Adversarial imitation learning - YouTube](https://www.youtube.com/watch?v=oYQupraTcVc&list=PLpIxOj-HnDsNfvOwRKLsUobmnF2J1l5oV&index=23) CMUの強化学習のコースで、同じ計算をやっている。板書の添字がこちらの方が分かりやすい。
- [Maximum Entropy Inverse Reinforcement Learning - AAAI08-227.pdf](https://cdn.aaai.org/AAAI/2008/AAAI08-227.pdf)
- [arxiv: 1603.00448 Guided Cost Learning: Deep Inverse Optimal Control via Policy Optimization](https://arxiv.org/abs/1603.00448) 

## モチベーション

[[FeatureMatching]]では複数の解が存在してどれを選ぶかに曖昧性があった。
そこでその解の中から、エントロピーを最大化する分布が答えである、
とする、Maximum Entropy原理を採択して解を一意に定める、
というのがMaximum Entropy IRLの基本的なアイデア。

## InverseRLでのMaximum Entropy

![imgs/MaximumEntropyIRL/0000.png](imgs/MaximumEntropyIRL/0000.png)

ようするにエキスパートのトラジェクトリーから計算するリワードと一致する分布の中で、エントロピーが最大になるものを求める、という問題にしている。

## 関数形の導出

「エキスパートのトラジェクトリーから計算するリワードと一致する」という条件をconstraintsとして、エントロピーを最大化するような分布をラグランジュの未定定数法を用いて求める。

![imgs/MaximumEntropyIRL/0001.png](imgs/MaximumEntropyIRL/0001.png)

分布はリワードのexpという関数形が定まる。

## 最尤推定でのパラメータの学習

![imgs/MaximumEntropyIRL/0002.png](imgs/MaximumEntropyIRL/0002.png)
![imgs/MaximumEntropyIRL/0003.png](imgs/MaximumEntropyIRL/0003.png)

トラジェクトリーのデータからパラメータを学習する為に、更新式に使うgradを求めている。
ここで式Aはトラジェクトリーでの和になっている。

### トラジェクトリーからstateへの変換

![imgs/MaximumEntropyIRL/0004.png](imgs/MaximumEntropyIRL/0004.png)

この辺はCMUの方の動画も参考になる。

### stateの分布の算出

![imgs/MaximumEntropyIRL/0005.png](imgs/MaximumEntropyIRL/0005.png)

### 更新式にまとめて解釈

![imgs/MaximumEntropyIRL/0006.png](imgs/MaximumEntropyIRL/0006.png)

ということで、デモンストレーションのデータとポリシーから得られる値の差分で学習が出来る。
これはフィーチャーマッチの一般化になっている。

フィーチャーを手作業で作るのではなくニューラルネットに差し替えたい、という自然な流れにも対応出来る。

## 全てを統合: MaximumEntropy IRL

![imgs/MaximumEntropyIRL/0006.png](imgs/MaximumEntropyIRL/0007.png)