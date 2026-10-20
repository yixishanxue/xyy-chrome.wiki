Welcome to the xyy-chrome wiki!
# 欢迎来到 Xyy 定制版 Chrome 的使用文档

如果您还没有下载软件，请前往 [Releases](https://github.com/yixishanxue/xyy-chrome/releases) 页面下载最新的整合包。

## ❓ 常见问题 (FAQ)

### 1. 为什么在 `chrome://` 设置页或扩展商店里，其他扩展的手势失效了，但你的有效？
因为我们的手势是直接在 Windows 底层 DLL 层面拦截鼠标事件的，完全脱离了网页环境的限制，所以能实现全场景顺滑操作。

### 2. 为什么我左滑恢复标签页时，会弹出一个新窗口？
这是 Chrome 浏览器自身的设计机制。当您把当前窗口里关闭的标签页都恢复完后，继续执行恢复操作，Chrome 会自动新建一个窗口，去恢复您上一次甚至昨天关闭的历史记录。这属于正常现象。

### 3. 觉得手势太灵敏/太迟钝怎么办？
请用记事本打开 Chrome 目录下的 `chrome++.ini` 文件，找到 `[tabs]` 段落下的 `gesture_min_distance`，调整数值（越小越灵敏）。

### 4. 我想关掉鼠标手势，或者只保留原版 Chrome++ 的功能？
同样在 `chrome++.ini` 中，将 `gesture_enable=1` 改为 `gesture_enable=0` 即可。

### 5. 软件数据保存在哪里？
本软件为纯绿色便携版，您的书签、密码、缓存等所有数据，都会保存在与 `chrome.exe` 同级的 `Data` 和 `Cache` 文件夹中，方便您随时拷贝到 U 盘携带。

---
*如果您发现了新的 Bug 或有功能建议，欢迎在仓库的 [Issues](https://github.com/yixishanxue/xyy-chrome/issues) 页面提交！*