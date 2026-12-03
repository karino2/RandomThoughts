[[強化学習]]の[[ImitationLearning]]の文脈で、Rを学習する手法。
通常はRがあってstateからaを学習する訳だが、その逆を学習するからInverse。

stateとactionの系列からRを再現する。
暗黙のRがあって、それを元に行動している、と想定して、このRを復元する、という考え。

### Linear Feature Reward

フィーチャーの線形和の形を仮定したモデル。

![imgs/ImitationLearning/0004.png](imgs/ImitationLearning/0004.png)
![imgs/ImitationLearning/0005.png](imgs/ImitationLearning/0005.png)
![imgs/ImitationLearning/0006.png](imgs/ImitationLearning/0006.png)
![imgs/ImitationLearning/0007.png](imgs/ImitationLearning/0007.png)
![imgs/ImitationLearning/0008.png](imgs/ImitationLearning/0008.png)


### Feature Matching（Apprenticeship Learning）

[[FeatureMatching]]

## Maximum Entropy Inverse RL

[[MaximumEntropyInverseRL]]
