# 功耗监测台 (PowerMonitor)

**[English](README.md)** | **[Chinese](README.zh-CN.md)**

> 一款面向 Windows 的原生桌面功耗监测工具：实时显示整机 / CPU / 显卡功耗与今日耗电，长期记录每日与每月用电趋势。内置中英双语界面与 6 套液态玻璃主题。**纯本地运行，无需联网，不依赖浏览器内核（无 WebView2）。**

| 中文界面 · 晴空蓝 | English UI · Midnight（暗夜星河） |
| --- | --- |
| ![中文主界面](screenshots/main-window.png) | ![English Main Window](screenshots/main-window-en.png) |

<p align="center">
  <img src="screenshots/settings-themes.png" alt="6 套主题与语言设置面板" width="460"><br>
  <sub>设置面板：内置 6 套液态玻璃主题与「中文 / English」切换</sub>
</p>

## ✨ 功能特性

- **中英双语界面（Chinese / English）**：v1.2.0 起首次安装默认以英文启动；点主界面右上角 `中` / `EN` 胶囊按钮或「设置 → 语言」即可一键切换。主界面、设置、主题名称、趋势弹窗、托盘菜单与提示同步双语化，语言选择自动记忆，重启后保持。（已手动选择过语言的用户保持原配置不变。）
- **6 套液态玻璃主题**：内置晴空蓝、翡翠薄荷、暮光紫晶、落日琥珀、樱花粉、暗夜星河六套配色；板块玻璃色随背景配色自动派生，主题选择自动保存。
- **实时功耗总览**：整机功耗大字显示，CPU / 显卡功率与占用率、今日峰值与平均功率、占今日峰值比例条。
- **今日耗电统计**：实时累计今日耗电量（Wh / kWh），按 CPU / 显卡 / 平台三路拆分电量与占比，并显示今日开机时长。
- **功率曲线**：近 60 秒 CPU、显卡、平台功率堆叠曲线与总功率走势。
- **用电日历**：按月查看每日耗电量热力格，点击日期查看当天电量、日均与最高单日，支持历史月份切换与用电趋势图。
- **跨重启不丢数据**：日汇总与历史曲线持久化在本地 SQLite 数据库中；程序退出再打开、跨零点统计均不清零、不断档。
- **原生轻量界面**：基于 PySide6 + QPainter 自绘液态玻璃界面，14 px 圆角无边框窗口，原生窗口渲染，断网也能正常使用；隐藏到托盘约 10 秒后自动内存修剪（约 7 MB 工作集），不影响采样精度。
- **托盘常驻与开机自启**：支持最小化或点 X 收进系统托盘后台记录；设置面板提供「开机自启动」开关（普通用户权限，无需管理员、不弹 UAC）。

## 💻 硬件支持与测量通道

| 硬件 | 首选测量通道 | 备用 / 回退通道 |
| --- | --- | --- |
| Intel CPU | RAPL 能耗计数（系统硬件接口） | Windows 11 EMI 能量计量接口（`\Energy Meter(*)\Power`） |
| AMD CPU | Windows 11 EMI（优先匹配 PKG / PACKAGE 实例） | 内嵌 LibreHardwareMonitor 自动后台采集 |
| NVIDIA GPU | NVML / `nvidia-smi`（显卡驱动自带，无需联网） | 占用率与额定功率估算 |
| AMD GPU | 内嵌 LibreHardwareMonitor 自动读取（无需手动安装第三方软件） | 若自行安装官方 `amd-adlx` Python 包则自动尝试 ADLX 通道 |

> **多硬件自动识别**：程序仅在检测到 AMD CPU/GPU 平台时才会后台加载内嵌 LibreHardwareMonitor；Intel + NVIDIA 平台不会加载该组件，保持零额外资源开销。

## 📥 下载与使用

前往 [Releases](../../releases) 页面下载最新版（当前最新：[v1.2.0](https://github.com/114514daoge/PowerMonitor/releases/tag/v1.2.0)，或[直接下载 v1.2.0 压缩包](https://github.com/114514daoge/PowerMonitor/releases/download/v1.2.0/PowerMonitor-v1.2.0-win64.zip)）。

1. **请先将整个压缩包解压到任意目录**（例如 `D:\PowerMonitor`），不要直接在压缩包预览窗口里运行 exe；保持 `icon.ico` 与 `PowerMonitor.exe` 在同一文件夹。
2. 双击 `PowerMonitor.exe` 即可运行（v1.2.0 起发布包内程序名为英文文件名）——**便携版，无需安装**，不会复制文件到其他目录。
   - **首次启动默认显示英文界面**，点击右上角顶栏的 **`中`** 按钮即可切换为中文（或在 `Settings` → `Language` 中选择中文），切换后会自动记住。
   - *v1.1.0 及更早的发布包内主程序文件名为 `功耗监测台.exe` 且首次默认中文。*
3. **关于 SmartScreen 提示**：本软件未购买商业代码签名证书，首次打开时 Windows SmartScreen 可能提示「已保护你的电脑」，点击「更多信息」→「仍要运行」即可。
4. 若杀毒软件进行启发式拦截，属 PyInstaller 单文件程序常见误报，可添加信任或核对发布页提供的 SHA-256 校验值。

## ⚙️ 系统要求

- 64 位 Windows 10 / Windows 11。
- 建议 **Windows 11**：Windows 11 提供 EMI（Energy Meter Interface，能量计量接口）性能计数器，可提高非 RAPL 平台的 CPU 功耗直读兼容性。
- Intel 与 NVIDIA 平台无需安装额外运行库（NVIDIA 驱动需已安装）；AMD 平台的硬件读取组件已内嵌于 exe。

## 📁 数据存储与隐私

- 所有监测数据**仅保存在本机**，不上传、不联网同步任何数据。
- 数据目录：`%LOCALAPPDATA%\PowerMonitor\`
  - `data\history.db`：历史采样与日汇总数据库（SQLite）
  - `config.json`：界面与功率校准配置（语言、主题、平台功耗基线、自动校准开关等）
- **如何彻底卸载**：
  1. 先在设置中关闭「开机自启动」，并右键右下角托盘图标选「退出」（也可在任务管理器「启动应用」中禁用/删除 `PowerMonitor`）。
  2. 删除解压得到的程序文件夹。
  3. 如需清除历史用电记录，再删除 `%LOCALAPPDATA%\PowerMonitor` 文件夹。

## ⚠️ 准确性说明与免责声明

- 「整机功耗」由 **CPU 功率 + 显卡功率 + 平台功耗基线** 组成。CPU 和显卡在多数硬件上为接口直读；**平台功耗**（主板、内存、硬盘、风扇等未直接开放功率接口的部件）采用基线估算值，可在设置中调整。
- 软件读数受硬件厂商接口开放程度、驱动状态与传感器精度影响，适合用于日常功耗趋势观察与耗电统计，**不能替代插座式功率计（功率计量插座）的计量结果**。
- 本软件按「现状」提供，作者不对因使用本软件（包括但不限于测量误差导致的决策）产生的任何直接或间接损失承担责任。

## 📄 许可证

- 本仓库内的文档与说明采用 [MIT License](LICENSE)。
- 发布程序内部包含的第三方开源组件（LibreHardwareMonitorLib、Qt 6 / PySide6、Python 等）各自遵循其原有许可证，详见 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) 与 [LICENSES/](LICENSES/) 目录。
