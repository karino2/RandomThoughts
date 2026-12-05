[[ImitationLearning]]の[[InverseRL]]で、リワードをフィーチャーの線形和の形を仮定したモデル。
[[FeatureMatching]]や[[MaximumEntropyInverseRL]]などで良く用いられる仮定。

![imgs/ImitationLearning/0004.png](imgs/ImitationLearning/0004.png)

## ミューはフィーチャーの出現頻度

$\mu(\pi)$ は動画内ではstate distributionと呼んでいた。$s_0$ から始まって $\pi$ での、割引率も踏まえたstateの分布。
[[FeatureMatching]]にでてくる「FeatureExpectation」も同じものか。

sの期待値というのは、デモンストレーションのデータからは、stateのカウントということになる。

### 逆に考えてwを求める

エキスパートのポリシーが最適であることから、エキスパートのVがそのほかの全てのポリシーのVより大きくなる、と考えられる。
逆にどんなポリシーを持ってきてもエキスパートを上回れないようにwを探す、と考えられる。

![imgs/ImitationLearning/0005.png](imgs/ImitationLearning/0005.png)

ここから、デモンストレーションのstateをカウントしたものと、計算しているポリシーから算出出来る期待値とを使ってwを求めていける。

これをさらに進めて[[FeatureMatching]]となる。

