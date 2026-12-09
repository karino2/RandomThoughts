[[多腕バンディット問題]]でペアワイズのpreferenceデータ（どちらが良いか、だけのデータ）を、
暗黙のリワードと結びつけるモデル。

これをactionも含むようにRLに拡張すると[[DeepReinforcementLearningFromHumanPreferences]]になるので[[RLHF]]の基礎になっていると言える。

## BradleyTerryモデル

![imgs/RLHF/0000.png](imgs/RLHF/0000.png)

## Transitiveの証明

![imgs/RLHF/0001.png](imgs/RLHF/0001.png)

## プリファレンスデータからのフィッティング

ペアワイズの、どちらが良いか、だけのデータをプリファレンスデータと呼ぶ。
このプリファレンスデータがある時にBradleyTerryモデルのフィッティングをする手順を見る。

![imgs/RLHF/0004.png](imgs/RLHF/0004.png)
