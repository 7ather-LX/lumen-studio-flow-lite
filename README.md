# Lumen Studio Flow Lite · 轻量版本地 AI 绘图软件

完全免费、本地运行的 AI 动漫绘图工作台，为**低配笔记本、核显、6GB 显存**的机器准备。
不排队、不审核、不按张收费，图片不出本机。

> 这是轻量版产品页。完整源码与主线版本在 [lumen-studio-flow](https://github.com/7ather-LX/lumen-studio-flow)。

![Lumen Studio Flow Lite](https://raw.githubusercontent.com/7ather-LX/lumen-studio-flow/main/app/icon-lite-512.png)

---

## 一、下载

到 [Releases](https://github.com/7ather-LX/lumen-studio-flow-lite/releases/latest)：

| 文件 | 适合谁 |
|---|---|
| `Lumen-Studio-Flow-Lite-Setup-1.0.0.exe` | 推荐，安装版，桌面自动生成快捷方式 |
| `Lumen-Studio-Flow-Lite-1.0.0.exe` | 免安装单文件版 |

---

## 二、Lite 版的特点

| 项目 | 标准版 | **Lite 版** |
|---|---|---|
| 提示词模型 | 9B（5.2 GB） | **Qwen2.5-Coder-3B（2.0 GB）** |
| 提示词显存 | ~5.3 GB | **~2.1 GB** |
| 提示词速度 | 约 5.6 秒/次 | **约 2–4 秒/次（纯 CPU 也能 2–3 秒）** |
| 默认档位 | 自动（按显存选） | **低显存 512×768** |
| 默认步数 / 张数 | 30 步 / 3 张 | **20 步 / 1 张** |
| 默认高清修复 | 按档位 | **关闭（需要时手动点）** |
| 首次部署体积 | 约 9 GB | **约 6 GB** |
| 数据目录 | `%APPDATA%\Lumen Studio Flow` | `%APPDATA%\Lumen Studio Flow Lite` |
| 界面配色 | 青柠绿 | **琥珀色** |

功能一个不少：角色库、标签面板、AI 写提示词、高清化、隐藏作品、批量操作全都在，只是默认值更保守。

---

## 三、能跑在什么机器上

```text
NVIDIA 4–6 GB 显存   推荐，512×768 十几秒一张
AMD / Intel 核显     自动 CPU 模式，一张几分钟，能出图
内存 8 GB 起         建议 16 GB
硬盘 15 GB           模型 + 作品
系统                 Windows 10 / 11 64 位
```

---

## 四、安装

1. 运行 `Lumen-Studio-Flow-Lite-Setup-1.0.0.exe`，可自选安装路径
2. 装完桌面会出现琥珀色图标，双击进入
3. 第一次启动自动部署引擎与画图模型（约 6 GB，只需一次联网）
4. 想要本地 AI 写提示词，再补一步：

```powershell
powershell -ExecutionPolicy Bypass -File bootstrap_models.ps1 -LlmModel coder-3b
```

---

## 五、和标准版的关系

```text
同一套 ComfyUI 引擎、同一套角色库、同一套提示词与标签系统
Lite 只改默认值 + 换更小的提示词模型 + 换配色与图标
两条产品线数据目录独立，可以同时安装，互不影响
```

---

## 六、实测（同一组提示词任务）

```text
Lite 的 3B 模型   6 例中 5 例通过，平均 4.4 秒（中位 2 秒）
标准版 9B 模型    6 例全过，平均 5.6 秒
结论：3B 够用，胜在体积小、显存低、速度快；极复杂场景略逊于 9B
```

---

## 七、说明

- 免费、无付费版、无激活码、不卖课
- 不收集数据、不上传图片，全部本地运行
- 遇到问题请到 [主仓库 Issues](https://github.com/7ather-LX/lumen-studio-flow/issues) 反馈
