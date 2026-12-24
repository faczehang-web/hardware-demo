# 贪吃蛇 Snake

纯前端单文件贪吃蛇小游戏，HTML + CSS + JavaScript，无任何依赖，浏览器直接打开即可玩。

## 在线体验

- 游戏页面：<https://faczehang-web.github.io/hardware-demo/>
- 文件直链：<https://faczehang-web.github.io/hardware-demo/index.html>

> 也可将 `index.html` 下载到本地，用浏览器直接打开运行。

## 功能

- **两种模式**
  - 闯关：每吃一个食物速度 +0.3，越玩越快
  - 自由：速度固定，适合练手感
- **速度档位**：慢速 / 标准 / 高速 / 极速 / 极限，也支持手动微调（1 ~ 20 档）
- **最高分**：本地浏览器存档（localStorage），刷新不丢失
- **音效**：吃食、结束提示音，可一键静音
- **多端操作**：桌面键盘，手机触屏滑动 + 虚拟方向键

## 操作说明

| 操作 | 按键 |
|------|------|
| 移动 | 方向键 / WASD |
| 暂停 / 继续 | 空格 |
| 重新开始 | R |
| 静音 / 取消静音 | M |
| 减速 / 加速 | - / =（+） |
| 手机端 | 滑动屏幕或点虚拟方向键 |

## 技术要点

- 24 × 20 网格，Canvas 渲染，按 devicePixelRatio 适配高清屏
- 方向输入队列（最多缓存 2 步），防止快速掉头误判
- requestAnimationFrame 主循环，按时间步长驱动移动
- Web Audio API 合成提示音，兼容浏览器自动播放限制

## 文件结构

```
hardware-demo/
└── index.html    # 页面、样式、游戏逻辑全部内联在这一个文件里
```

## 运行环境

Chrome / Edge / Safari 等现代浏览器即可，无需安装 Node 或任何构建工具。
