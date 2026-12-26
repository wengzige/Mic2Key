# Mic2Key 配置指南

**简体中文** · [English](AGENTS.en.md)

目标是用麦克风按键切换语音输入，保留原有键盘操作，不绑定回车。以下命令只适用于实测的 macOS 设备。其他设备先查实际信号。

## 1. 确认快捷键和设备

1. 在空白文档里用键盘测试。按一下开始，松手后说话，再按一下结束。若不能正常输入，先检查输入法的免按设置。实测配置中，豆包用右 Option 切换语音输入，Fn 仍用于按住说话。
2. 运行 `hidutil list`，核对接收器名称、厂商和产品编号。让用户短按目标键三次，间隔约两秒。用限时的 HID 事件监测确认按键来源、按下和释放，检查单击是否重复触发。只观察目标事件，不记录普通打字或音频。
3. 对比键盘上的同名键。若电脑只收到音频，或无法区分麦克风和键盘，停止改键。两只同型号接收器可能同时匹配下方规则，需要先区分设备实例。

| 实测项目 | DJI Mic Mini 2，手机版 USB-C 接收器 |
| --- | --- |
| 设备名 | Wireless Mic Rx |
| VID / PID | `0x2CA3` / `0x4011`（十进制 `11427` / `16401`） |
| 短按发射器连接键 | Consumer Volume Increment，`0xC000000E9` |
| 目标键 | Keyboard Right Alt（右 Option），`0x7000000E6` |

## 2. 只改接收器的按键

先在同一个终端里定义设备筛选条件，读取并保存原有映射。检查是否已有其他工具在改这个键。

```bash
receiver='{"VendorID":11427,"ProductID":16401}'
hidutil property --matching "$receiver" --get UserKeyMapping
```

**写入会替换整个映射数组。** 下例仅适用于已确认匹配到目标设备、原映射为空且右 Option 已设为免按快捷键的情况。有其他映射时，先合并并处理冲突。没有输出时先核对设备，不能据此假定映射为空。

临时测试前先安排超时恢复，并告知用户如何手动停止。下面是写入和回读命令，本身不带计时器。

```bash
hidutil property --matching "$receiver" --set '{
  "UserKeyMapping":[
    {"HIDKeyboardModifierMappingSrc":0xC000000E9,
     "HIDKeyboardModifierMappingDst":0x7000000E6}
  ]
}'
hidutil property --matching "$receiver" --get UserKeyMapping
```

核对回读结果中的设备、源键和目标键。用麦克风连续测试五轮开始和结束，再试键盘音量键、Fn、右 Option、鼠标和普通打字。

**手动恢复**时先停掉本次新增的自动映射任务，再回读。仅当原映射为空、当前仍只有上面这条规则时，才执行以下命令。否则只撤销本次改动，保留其他规则。

```bash
hidutil property --matching "$receiver" --set '{"UserKeyMapping":[]}'
hidutil property --matching "$receiver" --get UserKeyMapping
```

## 3. 按现象排查

| 现象 | 先做什么 |
| --- | --- |
| 按键没反应 | 对比实体快捷键，检查重插后设备是否仍匹配、映射是否还在 |
| 语音窗口一闪就消失 | 检查是否误绑到按住说话、左右 Option 是否选对、一次按键是否触发多次 |
| 有声波但没字 | 固定麦克风和短句，改用键盘触发。两边都失败时，让用户回放一句无敏感内容的录音，检查音量和首尾，再单独测试网络 |
| 转写预览有字，文档没字 | 换空白编辑器，检查输入焦点、输入法切换和应用权限 |
| 闲置后第一句失败 | 记录闲置时间和第二句表现，分别尝试重选麦克风、重建网络连接 |

### 只有快速按键偶尔漏触发

实测轻敲右 Option 平均约 72 毫秒，接收器信号平均不到 1 毫秒。这是一次按下到松开的时长，与两次点击的间隔无关。

只有直接映射不稳定、键盘触发正常时，才考虑用空闲的 F18 中转，再模拟右 Option 短按。临时程序成功发出过 8 次按键，尚不能证明延长按键能提高识别率。没有观察到重复事件就不要加防抖。

中转程序需要常驻，可能需要额外授权。先确认热键未被占用，注册成功后再改映射。取消、异常或断开时释放程序按下的键。若鼠标点击或输入焦点异常，立即停止并恢复。

<a id="network"></a>

### 云端识别与 Clash Verge 分流

实测中，关闭代理后豆包的识别状况一度明显改善。要判断代理是否影响识别，先确认输入法使用的麦克风。经用户同意后，保持麦克风、快捷键和短句不变，按「原网络路径 → 直连 → 原网络路径」各试五次，比较出字次数和延迟。

如果直连有帮助且用户同意使用本地网络出口，用 `ps -axo pid,comm | grep -i doubao` 核对进程名。在 Clash Verge 规则模式下，编辑当前订阅的前置规则，保留已有条目。

```yaml
prepend:
  - PROCESS-NAME,DoubaoIme,DIRECT
```

重新发起语音输入，在连接页核对进程、命中规则和出口。仅看到 DIRECT 不能确认命中了这条规则。恢复时只移除新增条目。

## 4. 登录和重连

用户试用确认后，再配置用户级 LaunchAgent。可用 `RunAtLoad` 处理登录，用 `LaunchEvents` 配合 `com.apple.iokit.matching` 监听目标设备接入。程序需处理 XPC 事件，等 HID 服务就绪后再写入，有限重试并回读。直接映射完成后即可退出。

分别测试拔插和重新登录，说明哪些场景尚未验证。交付时列出新增文件、权限、后台任务和卸载命令，清理本次临时文件。

参考 [Apple 键位映射](https://developer.apple.com/library/archive/technotes/tn2450/)、[XPC 事件处理](https://developer.apple.com/documentation/xpc/xpc_set_event_stream_handler%28_%3A_%3A_%3A%29) 和 [Clash Verge 自定义规则](https://www.clashverge.dev/guide/rules.html)。
