# xiaozhiai-mariohuahua

小智 AI 语音助手（XiaoZhi ESP32）个人定制补丁与修改备份仓库（马里奥花花 / 局域网版）。

本项目仅包含对官方小智固件（`bread-compact-wifi` 变体）定制修改的核心文件，不包含官方底层的其他文件。

---

## 🌟 定制特性与功能

1. **离线唤醒词识别（MultiNet6）**：
   - 默认唤醒词：`你好花花`（`ni hao hua hua`）。
   - 优化了识别置信度阈值至 25%，提高识别灵敏度与稳定性。

2. **面包板三按键控制交互**：
   - **左按键（GPIO 39）**：单击音量 -10%，长按一键静音（带提示音）。
   - **右按键（GPIO 40）**：单击音量 +10%，长按最大音量（带提示音）。
   - **中间主控键（GPIO 47）/ 板载 BOOT 键（GPIO 0）**：
     - 开机阶段：单击进入 Wi-Fi 配网模式；
     - 正常运行中：单击进入对话聆听状态（清脆“咚”开场提示音），自然说话无需长按不放；再次单击打断说话 / 退出对话（清脆“咚”收尾提示音）。

3. **无屏幕稳定性修复**：
   - 修复了在无物理屏幕挂载时 LVGL 字体内存分配造成的系统无限重启崩溃。

---

## 📂 文件结构与说明

```text
├── README.md
├── firmware/
│   └── merged-binary.bin                    # 已编译好的整合固件（ESP32-S3，可直接烧录）
├── server/
│   └── config.yaml                          # 配套服务端配置文件（含“闲聊花花”人设提示词，已脱敏 API Key）
├── main/
│   ├── application.cc                       # 对话开始/结束按键提示音支持
│   ├── assets.cc                            # 修复无屏幕设备初始化崩溃
│   ├── Kconfig.projbuild                    # 唤醒词及组件编译配置
│   ├── audio/
│   │   └── wake_words/
│   │       └── custom_wake_word.cc          # 唤醒词解析与阈值过滤
│   └── boards/
│       └── bread-compact-wifi/
│           ├── compact_wifi_board.cc        # 面包板引脚与主控/音量按键逻辑
│           └── config.json                  # 变体配置（唤醒词与阈值）
└── scripts/
    ├── build_default_assets.py              # 资源打包脚本
    └── tests/
        └── test_build_default_assets.py     # 资源测试脚本
```

---

## 🛠️ 使用方法

### 方式一：直接烧录成品固件（免编译，推荐）

直接下载本仓库中的 [`firmware/merged-binary.bin`](firmware/merged-binary.bin)，使用 `esptool` 从地址 `0x0` 烧录到 ESP32-S3（将 `COM3` 替换为你的实际串口号）：

```bash
python -m esptool --chip esp32s3 -p COM3 -b 460800 write-flash 0x0 firmware/merged-binary.bin
```

烧录后开机连入 `Xiaozhi-XXXX` 配网热点，浏览器访问 `192.168.4.1`，输入 Wi-Fi 并在「高级设置」中填入局域网服务端的 OTA 地址（例如 `http://192.168.x.x:8003/xiaozhi/ota/`）即可。

### 方式二：自行编译源码

将本仓库内的源码文件直接覆盖到官方 [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) 对应的目录中，然后执行编译即可：

```bash
python3 scripts/build.py bread-compact-wifi
```

