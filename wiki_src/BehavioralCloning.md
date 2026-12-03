[[強化学習]]の[[ImitationLearning]]の問題設定で、単に教師あり学習とみなしてポリシーを学習する、という手法。

[Stanford CS234 Reinforcement Learning I Policy Search 3 I 2024 I Lecture 7 - YouTube](https://www.youtube.com/watch?v=4ngb0IZTg8I&list=PLoROMvodv4rN4wG6Nk6sNpTEbuOSosZdX&index=7) の後半。

![imgs/ImitationLearning/0000.png](imgs/ImitationLearning/0000.png)
![imgs/ImitationLearning/0001.png](imgs/ImitationLearning/0001.png)

## DAGGER: Dataset Aggregation

単純なBehavioral Cloningでは、学習したポリシーが見た事ない状態を生んでしまうのが問題なので、
学習したポリシーが生んだシチュエーションでエキスパートがどう判断するか、
のデータを逐次追加していくというのがDAGGER。
追加した後のデータセット全体で学習し直す。

![imgs/ImitationLearning/0002.png](imgs/ImitationLearning/0002.png)
![imgs/ImitationLearning/0003.png](imgs/ImitationLearning/0003.png)

