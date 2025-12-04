# 方針

# 設計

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