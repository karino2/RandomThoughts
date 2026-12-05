[[強化学習]]の[[ImitationLearning]]の文脈で、Rを学習する手法。
通常はRがあってstateからaを学習する訳だが、その逆を学習するからInverse。

stateとactionの系列からRを再現する。
暗黙のRがあって、それを元に行動している、と想定して、このRを復元する、という考え。

[Stanford CS234 Reinforcement Learning I Policy Search 3 I 2024 I Lecture 7 - YouTube](https://www.youtube.com/watch?v=4ngb0IZTg8I&list=PLoROMvodv4rN4wG6Nk6sNpTEbuOSosZdX&index=7) の後半から。

## Linear Feature Reward

フィーチャーの線形和の形を仮定したモデル。

![imgs/ImitationLearning/0004.png](imgs/ImitationLearning/0004.png)
![imgs/ImitationLearning/0005.png](imgs/ImitationLearning/0005.png)

$\mu(\pi)$ は動画内ではstate distributionと呼んでいた。$s_0$ から始まって $\pi$ での、割引率も踏まえたstateの分布。
次の[[FeatureMatching]]にでてくる「FeatureExpectation」も同じものか。

### Feature Matching（Apprenticeship Learning）

[[FeatureMatching]]

## Maximum Entropy Inverse RL

[[MaximumEntropyInverseRL]]
