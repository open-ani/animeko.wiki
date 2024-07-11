### 未打开 “Ani”

<img width="252" alt="image" src="https://github.com/open-ani/ani/assets/32693466/29b3a7dc-9d4a-4822-b278-427822a4e038">

#### 解决方案

##### 方案1


1. 按 `command + 空格` 并输入 `terminal` 后回车
2. 在打开的页面中，输入以下命令并回车
   ```shell
   sudo xattr -d com.apple.quarantine /Applications/Ani.app
   ```
3. 输入设备锁屏密码并回车
4. 重新打开 `Ani`

##### 方案2

1. 打开 `系统设置`
1. 左侧栏找到 `隐私与安全` 项
1. 安全性设置点击 `仍要打开`
1. 输入设备锁屏密码

<img width="700" alt="image" src="https://github.com/open-ani/ani/assets/32693466/482d207e-d769-45e8-80b8-36988a4284c4">
<img width="250" alt="image" src="https://github.com/open-ani/ani/assets/32693466/ab6efacb-84a1-4f80-a1e5-9ce95666dc4b">
