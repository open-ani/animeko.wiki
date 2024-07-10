### 问题: 提示未打开

![image](https://github.com/open-ani/ani/assets/12100985/98e37e47-5797-4b92-852c-82db793188fa)

### 解决方案

1. 按 `command + 空格`, 输入 `terminal` 回车.
2. 在打开的页面中, 输入以下命令并回车
   ```
   sudo xattr -d com.apple.quarantine /Applications/Ani.app
   ```
3. 输入你的电脑的锁屏密码并回车
4. 重新打开 Ani