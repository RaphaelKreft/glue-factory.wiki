The network is trained on different losses solely on the outputs of the learned parts of the network.
As we are using supervision and try to mimic other methods, we use direct losses (l1/l2 distances)

1. **Keypoint and Junction Scoremap**: only supervise on scoremap groundtruth. Influence on the line detection is not considered.
2. **Keypoint Descriptors**: Extract Strongest 100 Keypoints and sample 100pts randomly, for them compute descriptors with ALIKED for groundtruth and compare with output of our model.
3. **Line Angle Field**: loss with groundtruth from deeplsd
4. **Line Distance Field**: loss with groundtruth from deeplsd

Loss function: sum of all 4 parts with different weights.