# ADBKeyBoard（ADB 中文输入法）

> 专为 Android ADB 自动化设计的虚拟输入法，通过 `adb shell am broadcast` 接收 Base64 / UTF-8 广播向任意焦点输入框稳定输入中文、日韩文、符号与 Emoji，解决 `adb shell input text` 仅支持 ASCII 字符的限制。

- **原项目仓库**：https://github.com/senzhk/ADBKeyBoard
- **开源协议**：GNU GPLv2
- **收录版本**：仓库 `main` 最新 `ADBKeyboard.apk`（GitHub 2.0K+ Stars）
- **分类标签**：`Android 自动化` `ADB 工具` `中文输入`
- **归档日期**：2026-12-06

## 核心特点

1. **绕过 `input text` ASCII 限制**：
   - 原生 `adb shell input text` 遇到中文会静默丢字或变成空白，而 `ADBKeyBoard` 注册为系统标准输入法（`com.android.adbkeyboard/.AdbIME`）接收广播直接向编辑框写入字符。
2. **Base64 无损传输中文与 Emoji**：
   - 支持 `ADB_INPUT_B64`、`ADB_INPUT_TEXT`、`ADB_CLEAR_TEXT` 等广播指令，彻底规避 Windows/Shell 引号及编码转义问题。

## 本地状态与部署提示

- **安装包路径**：`C:\Users\ZHOU\Downloads\ADBKeyboard.apk`
- **本机部署**：
  - 已内置副本至 `C:\EXE\dsh-phone-agent\assets\ADBKeyboard.apk`
  - 已在连接的测试机小米 `MIX_2S`（`e4a5e4f4`）实测就绪并设为启用输入法
- **避坑提醒**：
  - 发送完 `ADB_INPUT_B64` 广播后**切勿立刻切回系统原输入法**，建议保留 `ADBKeyboard` 至少 **30 秒**，防止输入法切换瞬间吞掉末尾字符。
