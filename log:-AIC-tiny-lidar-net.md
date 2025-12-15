# 方針

以下のようなworkshopを実施

- AWSIMからrosbagを取得
- rosbagをdatasetに変換
- modelを学習
- 一周走行しきることを目指す
- Challenge課題: pitlaneからの発進

## 授業内での課題

### Step1. 環境構築して走らせてみよう

### Step2. pure pursuitで走らせてみよう

`<param name="lookahead_gain" value="0.3"/>`にしないと一周走れない

### Step3. 学習データを作ってみよう

- pure pursuitでrosbag保存
- joyconで走らせる

### Step4. e2e modelを学習させよう

### Step5. e2e modelで一番速く走らせよう

### extra stage: 複数台

## TODO

- TinyLiDARNetだけ実行できるようにする
- branchを作成しておく
  - 「このbranchを使えば、一発で起動できるようにする」
  - launch file内のparamを変更する形で: reference.launch.xmlに追加

## milestones

### ドキュメントの状態

- 0. 今の状態
- 1. 0 + tinylidarnet(in e2e branch)実行方法記載
  - データ変換
    - 教師データ用のlaunch方法
    - 変換script
  - train
    - colab
  - deploy
  - 実行
- 2. 0 -1 + 田中さんsupportのドキュメントを記載: 最終状態

### AIC

- 0. 今の状態
- 1. branch追加
- 2. 田中さんPR merge: 7月までに

## tips

### joyconの使用方法

```sh
ros2 launch teleop_manager teleop_manager.launch.xml
```

```sh
ros2 run joy joy_node
```

使用方法確認

```sh
ros2 topic echo /joy
```

### 初期位置

```sh
    timeout 20s bash -c '
    ros2 topic pub -1 /initialpose geometry_msgs/msg/PoseWithCovarianceStamped "{ 
      header: {
        frame_id: \"map\"
      },
      pose: {
        pose: {
          position: {
            x: 89635.6375755551,
            y: 43127.53702298448,
            z: 0.0
          },
          orientation: {
            x: 0.0,
            y: 0.0,
            z: 0.8991280081318729,
            w: 0.4376857605552308
          }
        }
      }
    }"' >/dev/null
```

### pointcloud to laserscan

```sh
ros2 run pointcloud_to_laserscan pointcloud_to_laserscan_node --ros-args \
    --remap cloud_in:=/sensing/lidar/pointcloud \
    --remap scan:=/sensing/lidar/scan \
```

```sh
ros2 run pointcloud_to_laserscan pointcloud_to_laserscan_node --ros-args \
    --remap cloud_in:=/sensing/lidar/pointcloud \
    --remap scan:=/sensing/lidar/scan \
    -p target_frame:='lidar_link' \
    -p range_min:=0.1 \
    -p range_max:=10.0 \
    -p angle_min:=-1.5708 \
    -p angle_max:=1.5708 \
    -p angle_increment:=0.0087 \
    -p min_height:=-0.5 \
    -p max_height:=0.5 \
    -p use_sim_time:=True
```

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

## ポテンシャル

- TinyLiDARNet
  - pros: 一周走りきれる, CPUのみで推論OK, 学習にGPUは必要だが学習が軽いのでGoogle Colabでもおそらく回せる(試してはいないが、pytorch CPUでも学習できるかも)
    - GPUで挫折する人は結構多い。CPUのみ、となると結構おおっとなる。
    - Colab: 90%の確信度
    - torch.device("cpu")で5-6時間以内に学習が回るか: 60%の確信度
  - cons: sensor inputがない(2D LiDAR)ので、E2Eというのは嘘。実際には自己位置推定から疑似LiDARを作っているだけ。image inputがない。
    - 2つめのconsはpotential: 画像とLiDARを両方入れて学習・推論させてみよう(TinyLiDARImageNet)

- 物足りなさ: 単独走行。overtakeなし。
  - 「TinyLiDARNetでovertakeできる！」というところまで行きたい
  - 元論文には、「他の車がいないデータのみで学習したのに、overtakeもできるようになった」と書いてあった。

- 教師データ取得
  - 1. 人(joystick): 設備や技術のある人じゃないと無理かも
  - 2. 人(キーボード)
  - 3. autoware
  - 意見: autowareをうまく使おう！autoware+人の介入で教師データを作ると良いのでは
  - 案: 
    - autowareより強いところ①: 他チームとのデータを使える部分。
      - submitしたrosbagを誰でも使えるようにできれば、これが活きてくる。
    - autowareより強いところ②: 強化学習でautowareを超えよう(初期ポリシーは模倣学習)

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

```sh
(AIC_DEV) shin-kyoto@ubuntu:/aichallenge$ ros2 topic echo /localization/pose 
header:
  stamp:
    sec: 11
    nanosec: 484999743
  frame_id: map
pose:
  position:
    x: 89634.29984669974
    y: 43126.70727668867
    z: 0.0029158592377512326
  orientation:
    x: 0.0
    y: 0.0
    z: 0.891383140393285
    w: 0.45325058965499987
```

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

# memo

## 古いdocumentで抜粋した部分を以下に退避


- `./run_evaluation.bash`を実行すると、`/aichallenge/output`にrosbagを含んだディレクトリが作成されます。
    - このディレクトリ名は実行日時によって変化します(e.g. `20251117-193703`)。
- このrosbagを用いて、TinyLiDARNetの学習を行います。

- たとえば、`/output/20251117-193703/`の場合は、以下の`rosbag2_autoware.tar.gz`にrosbagが含まれています。

```sh
(AIC_DEV) shin-kyoto@ubuntu:/aichallenge$ ls /output/20251211-163407/rosbag2_autoware/
metadata.yaml  rosbag2_autoware  rosbag2_autoware_0.mcap.zstd
```

- 学習に使うrosbagを展開しておきましょう。

```sh
sudo apt update && sudo apt install -y zstd
```

```sh
zstd -d /output/*/rosbag2_autoware/*.zstd
```
