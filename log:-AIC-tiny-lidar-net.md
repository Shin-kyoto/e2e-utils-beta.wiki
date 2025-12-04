# 方針

# 設計

# log

## 1204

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