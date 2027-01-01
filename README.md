<div align="center">
  <img src="assets/banner.png" alt="NEON ARENA Banner" width="100%" />

  # NEON ARENA · 霓虹竞技场

  **一个用 Three.js 写的 3D 第一人称射击网页游戏**

  `v1.6.0 触屏强化版` · 纯前端 · 无需安装 · 打开就能玩

  [![Made with Three.js](https://img.shields.io/badge/Three.js-r147-black?logo=three.js)](https://threejs.org/)
  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

  <a href="https://ljy201688.github.io/neon-arena/"><img src="https://img.shields.io/badge/%E2%96%B6%20%E7%AB%8B%E5%8D%B3%E5%9C%A8%E7%BA%BF%E8%AF%95%E7%8E%A9-GitHub%20Pages-00f0ff?style=for-the-badge&labelColor=0a0a12" alt="在线试玩" /></a>
</div>

---

## 🎮 在线试玩（一键开玩）

👉 **https://ljy201688.github.io/neon-arena/** —— 点开就能玩，电脑和手机浏览器都行，不用下载。

<p>
  <img src="assets/qr.png" alt="扫码在线试玩" width="170" align="right" />
  <b>扫码也可以 👉</b> 用手机扫右边的二维码，直接进在线版。<br/>
  想下载源码自己改？点仓库上的 <code>Code → Download ZIP</code>，或 <code>git clone</code>。
</p>

<br clear="right"/>

---

## 🎮 这是什么？

**《霓虹竞技场》** 是一个跑在浏览器里的 3D 第一人称射击（FPS）小游戏。整个游戏逻辑写在一个 `index.html` 里，用 [Three.js](https://threejs.org/)（r147）渲染，打开网页就能玩，支持**键盘鼠标**和**触屏**。

## ✨ 主要特性

- 🔫 **19 种武器**：手枪 / 冲锋枪 / 霰弹枪 / 步枪 / 机枪 / 狙击枪 / 能量武器 / 火箭筒 8 大类，外加 1 把彩蛋枪
- 🛒 **兑换商城**：用打怪攒的分数换更强的新枪
- 🔥 **连击系统**：连续击杀叠加伤害加成（最高 +50%）
- 👹 **BOSS 战**：每 5 波出现一只巨型 BOSS
- ⚡ **霓虹大招**：能量攒满后按 `E` 释放
- 📱 **触屏虚拟按键**：左下虚拟摇杆移动，右下 开火 / 跳跃 / 大招 / 切枪 / 暂停 按键，默认横屏（竖屏会提示转屏），卡顿自动降画质
- 🛠 **低配模式**：按 `P` 一键关特效，老电脑也流畅

## ⌨️ 操作方式

| 按键 | 作用 |
|---|---|
| `W` `A` `S` `D` | 移动 |
| 鼠标 | 瞄准 |
| 鼠标左键 | 射击 |
| `空格` | 跳跃 |
| `E` | 霓虹大招（能量满时） |
| `B` | 打开 / 关闭兑换商城 |
| `Q` / `R` | 切换武器 |
| `P` | 低配模式 |
| `M` | 静音 |
| `ESC` | 暂停 |

### 📱 手机 / 平板触屏操作

| 控件 | 位置 | 作用 |
|---|---|---|
| 虚拟摇杆 | 左下角 | 拖动摇杆移动（上下左右跟手） |
| 开火按钮 ◎ | 右下角 | 按住连发（自动武器）/ 点一下打一发（单发武器） |
| 跳跃按钮 ⤒ | 右下按键组 | 跳一下 |
| 大招按钮 ⚡ | 右下按键组 | 能量满时按钮会发紫光并跳动，点一下放霓虹大招 |
| 切枪按钮 🔁 | 右下按键组 | 切换到下一把武器 |
| 暂停按钮 ⏸ | 右下按键组 | 暂停游戏 |

> 手机请**横屏**游玩：竖屏时会显示「请横屏游玩」遮罩；点「开始游戏」时若浏览器支持，会自动全屏并锁定横屏。
> 右侧空白区域仍然可以拖动转视角（按住也会开火，兼容旧习惯）。

## 🚀 怎么运行

1. 下载本仓库（`Code` → `Download ZIP`，或 `git clone`）
2. 双击打开 **`index.html`**（推荐 Chrome / Edge 最新版）
3. 点「开始游戏」就开打了

> 需要和 `index.html` 同目录保留 `js/three.min.js`，缺了它游戏跑不起来。
> 如果浏览器提示「不允许跨域」之类的，可以用本地服务器：`python -m http.server`，然后访问 `http://localhost:8000`。

## 📁 目录结构

```
neon-arena/
├── index.html        # 游戏本体（HTML + CSS + JS 全部在这一个文件里）
├── js/
│   └── three.min.js  # Three.js r147（MIT 协议，第三方库）
├── assets/
│   ├── banner.png    # 宣传头图
│   └── qr.png        # 在线试玩二维码
├── LICENSE           # MIT
└── README.md
```

## 🔫 武器一览

| 类别 | 武器 |
|---|---|
| 手枪 | 手枪、格洛克18、沙漠之鹰 |
| 冲锋枪 | 冲锋枪、MP5、MP7、PP-19 野牛 |
| 霰弹枪 | 霰弹枪 |
| 步枪 | 突击步枪、AK-47 |
| 机枪 | 机枪、M249、M250 |
| 狙击枪 | 狙击枪、巴雷特 M82 |
| 能量武器 | 等离子枪、电磁炮 |
| 火箭筒 | 火箭筒 |
| 彩蛋 | 🎁 LJY 生日特别版（兑换码解锁） |

## 🗓 更新记录

| 版本 | 内容 |
|---|---|
| **v1.6.0** | 触屏强化版：虚拟摇杆、开火 / 跳跃 / 大招 / 切枪 / 暂停按键、默认横屏、按住右半屏开火、卡顿自动降画质 |
| v1.5.0 | 生日特别版（武器 / 彩蛋） |
| v1.4.4 | — |
| v1.4.3 | — |
| 早期 | 初版：核心射击玩法、波次、商城、连击、大招、BOSS |

## 🤝 致谢

- [Three.js](https://threejs.org/) — MIT License，3D 渲染引擎
- 所有玩过、提过建议、陪我测试过的朋友

## 📄 许可

本项目采用 **MIT License**，详见 [LICENSE](LICENSE)。

> 简单说：你可以随便用、随便改、随便分享，甚至商用 —— **但请保留我的名字（LiuJY）和这份许可声明**。
