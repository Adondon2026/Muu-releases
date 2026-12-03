<div align="center">

<img src="./assets/muu-demo.gif" alt="一亩 Muu 桌面伴侣动态演示" width="220" />

# 一亩 · Muu

**安安静静陪在桌面角落的 2.5D 专注伴侣与个人耕作手帐**

*原木、白瓷、微风与一亩小田 —— 把每天的专注时光种成看得见的丰收*

[![Latest Release](https://img.shields.io/github/v/release/Adondon2026/Muu-releases?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=4c6f5f)](https://github.com/Adondon2026/Muu-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-5a7d95)](https://github.com/Adondon2026/Muu-releases/releases/latest)
[![Local First](https://img.shields.io/badge/%E6%95%B0%E6%8D%AE%E5%AD%98%E5%82%A8-100%25%20%E6%9C%AC%E5%9C%B0%E7%A6%BB%E7%BA%BF-a67c52)](#%E9%9A%90%E7%A7%81%E4%B8%8E%E6%95%B0%E6%8D%AE)
[![Total Downloads](https://img.shields.io/github/downloads/Adondon2026/Muu-releases/total?label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&color=4c6f5f)](https://github.com/Adondon2026/Muu-releases/releases)
[![Latest Downloads](https://img.shields.io/github/downloads/Adondon2026/Muu-releases/latest/total?label=%E6%9C%80%E6%96%B0%E7%89%88%E4%B8%8B%E8%BD%BD&color=a67c52)](https://github.com/Adondon2026/Muu-releases/releases/latest)

**[立即下载最新版本 (Windows 64 位)](https://github.com/Adondon2026/Muu-releases/releases/latest)**

</div>

---

## 为什么做「一亩」？

市面上的番茄钟大多像催命闹钟，而桌宠又常常吵闹占内存。  
**一亩 Muu** 用 Rust 原生 Win32 渲染桌面伴侣（**平时待机不启动浏览器内核，仅占约 14 MB 私有内存**），只有在你点开主面板时才按需唤醒界面：

- **🌱 把每一次专注种进 2.5D 小农田**：每个任务分类对应一种作物，专注越久作物越繁茂，每日收成实时装进伴侣身旁的竹编小篮。
- **🐰 真实 2.5D 软陶伴侣 & 自定义模型工坊**：随鼠标轻柔转头、自然眨眼、耳朵与尾巴物理弹簧微动；内置 **一亩小白兔 / 橘白小猫 / 案头白瓷盆景 / 栖枝小雀**，也支持导入任意透明底 PNG，可视化标定五官、对称与动效，打造你的专属 2.5D 桌宠。
- **⏳ 克制的作息节律与温柔提示音**：默认 `45 + 15` 护眼节奏（可自定义），离开电脑自动暂停计时、回到屏幕无感续接；内置纯本地合成的 **木琴晨露 / 竹影风铃 / 白瓷轻叩 / 丰收拨弦** 温润提示音，休息遮罩页还会展示你的专属伴侣闭眼打盹与本周收成。
- **📜 素简茶木风「丰收海报」**：一键生成日 / 周 / 月 / 365 天全年耕作高清 PNG 手帐海报，支持「完整手账 / 仅展分类 / 纯粹农田」三档隐私脱敏，安心分享到朋友圈或小红书。
- **💾 顺手附带：本地磁盘空间变化观察**：按日期对比 C 盘/任意目录的增长与减少来源（支持折线趋势与矩形树图下钻），帮你一眼揪出偷偷吃掉硬盘的大文件。

---

## 界面一览

### 1. 2.5D 任务田地 & 桌面伴侣实时陪伴
> 主任务与子任务自由归组，周 / 月 / 年立体农田一览投入轨迹，桌面角落的小兔手里捧着当前任务的作物。

![任务田地与桌面伴侣](./assets/task-field.png)

### 2. 丰收海报（月度手帐 & 365 天全年长卷）
> 一键导出高清 PNG，支持隐藏具体任务名与时长，只留分类与满田绿意。

<p align="center">
  <img src="./assets/poster-month.jpg" alt="月度立体农田丰收海报" width="44%" />
  &nbsp;&nbsp;
  <img src="./assets/poster-year.jpg" alt="全年365天耕作长卷海报" width="52%" />
</p>

### 3. 伴侣模型仓库 & 2.5D 可视化模型工坊
> 4 套内置伴侣随心切换；上传任意透明底 PNG 即可标定眼眶、耳朵、翅膀/小手、尾巴与地面基准面，所见即所得。

<p align="center">
  <img src="./assets/model-library.png" alt="伴侣模型仓库" width="48%" />
  &nbsp;
  <img src="./assets/model-studio.png" alt="2.5D 模型可视化标定工坊" width="48%" />
</p>

### 4. 磁盘变化观察（可选功能）
> 搭配免费的 WizTree 便携版即可秒级记录磁盘快照，对比任意两天的空间增减来源。

![磁盘变化观察与矩形树图](./assets/disk-watch.png)

---

## 快速开始

1. 前往 **[Releases 最新版本页面](https://github.com/Adondon2026/Muu-releases/releases/latest)**，在 **Assets（发布附件）** 中下载 Windows 64 位的 `.exe` 文件。
2. **双击即可运行**，无需安装（Windows 10 / 11 64 位，系统自带 WebView2 即可）。
3. **关于 Windows SmartScreen 提示**：由于个人独立开发软件暂未购买商业代码签名证书，首次运行若 Windows 弹出「已保护你的电脑」，点击 **「更多信息」→「仍要运行」** 即可。
4. **如何升级**：软件支持自动检测新版本；下载新版 `.exe` 直接替换运行即可，**所有任务记录、自定义模型与设置均会自动保留**。
5. **便携模式（可选）**：若希望把数据存放在 U 盘或程序同目录，在 `.exe` 同级目录新建一个空的 `portable.flag` 文件即可切换为完全便携隔离模式。

---

## 隐私与数据

- **100% 本地离线优先**：你的任务记录（SQLite）、活动统计、自定义模型与磁盘历史**全部保存在本地**（默认路径 `%LOCALAPPDATA%\TabbitBall`），可在「设置 → 数据与存储」一键打开文件夹查看或备份。
- **零追踪、零云端上传**：除你主动开启的「启动时检查 GitHub 新版本」和可选的「滴答清单」同步外，软件不会向任何服务器发送数据。

---

## 反馈与建议

- **[一亩来信](https://my.feishu.cn/share/base/form/shrcnGeYNlEJj3nBKxOFyhwFQNd)**：匿名反馈使用中遇到的问题，或分享你的建议。
- **[回音墙](https://qke2u1l2ag.feishu.link/app/app_17k80atqx97)**：查看公开的来信与回复。
- **[GitHub Issues](https://github.com/Adondon2026/Muu-releases/issues)**：也可以在这里报告问题或提建议。
