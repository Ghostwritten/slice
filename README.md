# SLICE — 节奏切水果 🍉🎵

「水果忍者 × 节奏游戏」：水果的抛物线**顶点精确落在音乐节拍上**，切在 Beat 上才能拿到
PERFECT ×3 与连击加成。纯 HTML + JavaScript + Canvas 单文件实现，零依赖、零外部资源。

## 直接游玩

任意一种方式：

```bash
# 方式一：直接用浏览器打开
open index.html        # macOS
start index.html       # Windows

# 方式二：本地服务器
python3 -m http.server 8000   # 然后访问 http://localhost:8000
```

手机端：将仓库部署到 GitHub Pages / 任意静态托管即可触摸游玩。

## 玩法

- 🎵 顶部圆环收缩到位 = 节拍点；切在节拍上 **PERFECT ×3**，稍偏 GOOD ×2，节拍外 ×1 且断连
- ⚡ 连击 ≥10 进入 FEVER，得分 ×2
- 💣 切到炸弹 −2❤，漏掉水果 −1❤，✨ 金苹果回复 1❤
- 三档难度（Easy 100 BPM / Normal 124 BPM / Hard 140 BPM），游戏中可实时切换，
  BPM 在下一小节边界无缝生效

## 技术要点

- **节奏同步**：所有节奏逻辑以 `AudioContext.currentTime` 为唯一时钟；
  音乐采用前瞻调度器（lookahead scheduler）保证采样级节拍精度
- **音乐**：Web Audio API 程序化生成可循环 EDM（Kick / Clap / Hi-hat / Offbeat Bass / 回声琶音），
  和弦走向 Am–F–C–G
- **物理**：重力随屏幕高度自适应缩放；由目标节拍反解抛射初速，使顶点时刻 = 节拍时刻
- **渲染**：水果/切面贴图程序化预渲染至离屏 Canvas，运行时仅做 `drawImage` 与加色混合粒子
- **移动端**：Pointer Events 多指刀光、`touch-action: none`、DPR 缩放、安全区适配
