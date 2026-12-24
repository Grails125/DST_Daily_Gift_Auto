DST 每日登录礼物自动领取（Windows + Steam）
================================================

用途
----
每天自动启动《饥荒联机版》，登录 Klei 后向游戏窗口发送一次空格键，等待库存同步。脚本只关闭自己启动的游戏，并对比启动前后的库存，记录新增物品。

特点
----
1. 不使用鼠标坐标、图像识别、AppActivate 或 SendKeys；通过 Win32 PostMessage 直接向 DST 主窗口后台发送 Space 的 WM_KEYDOWN/WM_KEYUP。
2. 如果检测到你已经在玩 DST：直接跳过，不接管、不关闭。
3. 根据 DST 的 client_log.txt 检查 Klei 在线登录成功信号；确认后才会发送空格键。
4. 默认失败最多尝试 3 次，每次间隔 30 分钟。
5. 确认库存新增后才写入 success-YYYY-MM-DD.txt。旧版只记录登录和按键的标记不会阻止新版运行。
6. Windows 从睡眠恢复后可“尽快运行错过的任务”；同时请求允许唤醒计算机运行任务。
7. 每次执行都写日志。

安装
----
1. 解压整个文件夹。
2. 双击 Install.cmd。
3. 输入每天运行时间；直接回车使用默认时间：02:30。
4. 安装后可双击 Run-Now.cmd 测试一次。升级已有安装时也要重新运行 Install.cmd，并填写原来的运行时间。

默认计划时间
------------
02:30（安装时直接回车即可使用；也可以自行输入其他 HH:mm 时间）

稳定安装位置
------------
安装器会把主脚本复制到：
%LOCALAPPDATA%\DSTDailyGift\DST-DailyGift.ps1

所以安装完成后，即使移动下载/解压目录，计划任务也不会失效。

日志
----
%LOCALAPPDATA%\DSTDailyGift\logs\DST-DailyGift-YYYY-MM-DD.log

成功标记
--------
%LOCALAPPDATA%\DSTDailyGift\state\success-YYYY-MM-DD.txt

DST 官方客户端日志
-----------------
%USERPROFILE%\Documents\Klei\DoNotStarveTogether\client_log.txt
实际脚本使用 Windows 的“文档”系统路径，因此文档库被重定向时也能适配。

运行条件
--------
- Steam 已安装。
- Steam 已登录账号，并建议勾选记住登录状态。
- Windows 用户必须处于已登录状态；计划任务仍使用 Interactive 模式来启动 Steam/DST。后台 Space 本身不依赖前台焦点，也不会把按键发送到你正在操作的其他窗口。
- 电脑关机时无法运行。睡眠状态下是否能自动唤醒，还取决于 Windows 电源计划中的“允许使用唤醒定时器”。
- 如果 Steam 正在更新 DST，脚本最长等待 10 分钟看到游戏进程。

如何判断成功
------------
脚本在第一次启动游戏前读取本地库存。每次确认 Klei 登录后，默认等 15 秒再向游戏窗口发送空格键，随后等 20 秒让库存同步。关闭游戏后，脚本按本次 client_log.txt 里的存档路径读取同一账号的 inventory_cache_prod，与首次启动前的库存比较。

只有缓存已更新、物品实例 ID 是新增的，且物品修改时间落在本轮运行期间，脚本才会记录物品类型和时间。当天的成功标记以 InventoryVerified: 开头。即使两件物品同名，也能通过不同的实例 ID 识别。

登录时直接发放的礼盒也会计入新增。库存记录只能证明物品到账，无法区分每日奖励和同时收到的其他物品，也无法确认礼盒已拆开。

如果当天已经领过、奖励尚未刷新，或首次登录前没有可用的库存缓存，脚本可能无法确认新增。这时不会写入新的成功标记，计划任务默认间隔 30 分钟重试，总共最多尝试 3 次。可在日志中查看每次核对的结果。

手动测试
--------
双击 Run-Now.cmd。
它优先运行已安装的脚本，用 -Force 跳过当天标记检查，只尝试一次。重复测试不会让已领过的物品再次计入新增。

卸载
----
双击 Uninstall.cmd。
可以选择先把日志备份到桌面，再删除计划任务和安装目录。

高级参数（可选）
----------------
DST-DailyGift.ps1 支持：
-Force
-MaxAttempts 3
-RetryDelayMinutes 30
-StartupTimeoutSeconds 600
-LoginTimeoutSeconds 360
-MainMenuSettleSeconds 15
-WindowMessageTimeoutSeconds 60
-RewardOpenWaitSeconds 20

例如：
powershell.exe -ExecutionPolicy Bypass -File DST-DailyGift.ps1 -Force -MaxAttempts 1


兼容性说明：PowerShell 脚本已使用 UTF-8 BOM 保存，兼容 Windows PowerShell 5.1 的中文环境。


后台按键说明
------------
此版本不依赖 DST 获得前台焦点。即使焦点在浏览器或其他软件上，脚本也不会向当前前台程序发送 Space。
需要注意：如果未来 DST 改为只接受 Raw Input/DirectInput 而忽略普通窗口键盘消息，后台 PostMessage 方案可能失效；届时日志会显示“消息已投递”，但游戏界面可能没有响应，需要更换输入方式。
