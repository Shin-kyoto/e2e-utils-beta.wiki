# 方針

以下のようなworkshopを実施

- AWSIMからrosbagを取得
- rosbagをdatasetに変換
- modelを学習
- 一周走行しきることを目指す
- Challenge課題: pitlaneからの発進

## 課題

- control出力の可視化

<details>
<summary>`autoware_auto_control_msgs/msg/AckermannControlCommand`の可視化</summary>

```sh
❯ ros2 topic info -v /ackermann_cmd
Type: autoware_auto_control_msgs/msg/AckermannControlCommand

Publisher count: 1

Node name: tiny_lidar_net_node
Node namespace: /
Topic type: autoware_auto_control_msgs/msg/AckermannControlCommand
Endpoint type: PUBLISHER
GID: 01.10.93.ed.8d.09.6b.1d.19.d4.c2.07.00.00.16.03.00.00.00.00.00.00.00.00
QoS profile:
  Reliability: RELIABLE
  History (Depth): KEEP_LAST (1)
  Durability: VOLATILE
  Lifespan: Infinite
  Deadline: Infinite
  Liveliness: AUTOMATIC
  Liveliness lease duration: Infinite
```

</details>

- どうやってタイムの勝負を行う？
  - dashboardが使えない中、どうする？

# 設計

## 元実装の状態

- ROS Node: https://github.com/Arata-Stu/aichallenge-2025-AT/tree/develop/aichallenge/workspace/src/aichallenge_submit/additinal_modules/control/e2e_controller
- train code: https://github.com/Arata-Stu/aichallenge-2025-AT/tree/develop/aichallenge/python_ws/supervised_learning

## 最終状態

- e2e-utils-beta/src
  - [vad_aic_launch](https://github.com/Shin-kyoto/e2e-utils-beta/tree/main/src/vad_aic_launch)
  - [vlm_planner](https://github.com/Shin-kyoto/e2e-utils-beta/tree/main/src/vlm_planner)
  - autoware_tiny_lidar_net

- e2e-utils-beta/model_zoo
  - tiny_lidar_net
    - core
    - data_conversion
    - model_deployment
    - train.py

# 手順

```sh
~/ghq/github.com/Arata-Stu/aichallenge-2025-AT tmp/feat/tiny-lidar-net*
❯ ./docker_run.sh dev gpu
```

```sh
(AIC_DEV) shin-kyoto@ubuntu:/aichallenge$ ./build_autoware.bash
```

## bagからのデータセット生成

```sh
tar -xvf rosbag2_autoware.tar.gz
```


```sh
python3 python_ws/supervised_learning/extract_data_from_bag.py --bags_dir /output/20251117-212414/rosbag2_autoware --outdir /output/20251117-212414/rosbag2_autoware
```

## 学習

```sh
python3 python_ws/supervised_learning/train.py 
```

`.pth`から`.npy`に変換

```sh
python3 python_ws/supervised_learning/convert_weight.py --ckpt /aichallenge/ckpts/train/2025-11-19/00-56-53/best_model.pth
```

## 推論

```sh
(AIC_DEV) shin-kyoto@ubuntu:/aichallenge$ ./run_evaluation.bash 
```

# log

## 1204

### 課題: 右の壁にぶつかってしまう

- GNSSの位置とlocalization(EKF)の位置がずれている

<details>
<summary>課題詳細</summary>

- GNSSは正しそうだが、localization(EKF)はずれていってしまう

<img width="2465" height="800" alt="Screenshot from 2025-12-04 12-26-55" src="https://github.com/user-attachments/assets/2e601f99-9ee1-4489-b5db-b94a77648139" />

- 壁にぶつかった後も、GNSSはずっととどまったままだが、IMUはドリフトしていく

<img width="2465" height="800" alt="Screenshot from 2025-12-04 12-46-19" src="https://github.com/user-attachments/assets/ca4891e4-197d-4ffc-b25b-24e46f38bc8f" />

<img width="2465" height="800" alt="Screenshot from 2025-12-04 12-46-31" src="https://github.com/user-attachments/assets/70440605-4515-47cd-9e27-717ab6c61402" />

<img width="2465" height="800" alt="Screenshot from 2025-12-04 12-47-04" src="https://github.com/user-attachments/assets/e3bfaff1-b674-4338-b1a2-5f84894c8b19" />


</details>

### AWSIM初期位置

<details>
<summary>pitlaneにsponeする場合の初期位置</summary>


```Sh
set_initial_pose() {
    echo "Setting initial pose..."
    timeout 20s bash -c '
    ros2 topic pub -1 /initialpose geometry_msgs/msg/PoseWithCovarianceStamped "{ 
      header: {
        frame_id: \"map\"
      },
      pose: {
        pose: {
          position: {
            x: 89666.01577151686,
            y: 43124.3307874416,
            z: 0.0
          },
          orientation: {
            x: 0.0,
            y: 0.0,
            z: -0.9683930510846941,
            w: 0.24942914547196962
          }
        }
      }
    }"' >/dev/null
```
</details>

<details>
<summary>コース上にsponeする場合の初期位置</summary>

https://github.com/AutomotiveAIChallenge/aichallenge-2025/blob/b14ef3262eed9537adb667d8519f1c217943bdf5/aichallenge/publish.bash#L31

```sh
# Function to set initial pose
# Assignment 1 set correct initial pose
#            x: 89633.29,
#            y: 43127.57,
#            z: 0.8778,
#            w: 0.4788
set_initial_pose() {
    echo "Setting initial pose..."
    ros2 topic pub -1 /initialpose geometry_msgs/msg/PoseWithCovarianceStamped "{ 
      header: {
        frame_id: 'map'
      },
      pose: {
        pose: {
          position: {
            x: 89634.00,
            y: 43129.00,
            z: 0.0
          },
          orientation: {
            x: 0.0,
            y: 0.0,
            z: 0.8000,
            w: 0.4000
          }
        }
      }
    }" >/dev/null
```

</details>