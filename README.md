[![make.fun · best-gardening-game-20261201-2200](https://make.fun/badge/best-gardening-game-20261201-2200.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![rank](https://make.fun/badge/best-gardening-game-20261201-2200/lixin1997-art/little-garden/rank.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![reward](https://make.fun/badge/best-gardening-game-20261201-2200/lixin1997-art/little-garden/reward.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)

# 小小菜园 · Little Garden（精致版）

一款清新田园风的 HTML5 种菜模拟小游戏，单文件、零依赖、离线可玩。带小园丁角色、天气与虫害、村民订单、品质星级、农具升级，中英文双语。

## 玩法

- 点工具 → 点地块，小园丁会走过去执行动作（播种、浇水、施肥、除虫、收获），带动画和台词气泡。
- 作物经历四阶段：种子 → 发芽 → 开花 → 结果，带摆动动画；土壤太干停止生长，浇水及时度影响品质星级（1–3 星，售价 ×1 / ×1.3 / ×1.6）。
- **天气系统**：每天随机晴天 / 雨天 / 虫害（HUD 显示今日天气与明日预报）。雨天土地自动湿润不用浇水；虫害天随机地块长虫子，作物停长、品质下降，用除虫工具（R）处理。
- **村民订单**：梅奶奶、包师傅、豆豆会陆续下单要指定作物，限时 4 天交付，报酬约为市价 1.5 倍再加小费；过期作废。
- **8 种作物**：萝卜、胡萝卜、番茄、白菜（赚满 60 解锁）、南瓜（100 解锁）、草莓（180 解锁，仅春夏可种）、西瓜（250 解锁，仅夏天可种）、玉米（320 解锁）。每种作物有偏爱季节，偏爱季长得更快；白菜耐寒，冬天也长得不错。
- **农具升级**：大水壶（浇水溅湿邻居）、长水管（一次浇一行）、小温室（任何季节都能种、冬天加速）、特效肥（肥效翻倍更持久）。
- 四季轮换（每 5 天一季）：春有花瓣、夏有浮尘、秋有落叶、冬有飘雪；一天之内还有晨光—正午—黄昏—夜幕的光线变化。
- 目标：20 天内累计赚满 600 金币（卖菜 + 订单都算），达成即大丰收庆祝结算；时间到也会结算，可重开一季。最佳成绩（最高赚取、最快达成天数）保存在浏览器本地。

## 操作

- 鼠标 / 触摸：点工具 → 点地块。
- 键盘：1–8 选种子，Q 浇水，E 施肥，R 除虫，S 卖出全部，方向键移动光标，回车/空格操作。
- 右上角按钮：卖出全部、静音开关（♪）、中英文切换（EN / 中）。

## 运行

直接用浏览器打开 `index.html` 即可，无需联网、无需安装。

## 文件

- `index.html` — 游戏本体（内联 CSS/JS，含 WebAudio 合成音效、粒子与季节氛围）
- `screenshot-1.png` — 开始界面（剧情引入 + 小园丁）
- `screenshot-2.png` — 中文版游戏中（多阶段作物、虫害、村民订单、园丁浇水）
- `screenshot-3.png` — 英文版界面
- `screenshot-4.png` — 英文版冬季雨天（雨幕、订单、园丁劳作）
- `test_game.py` — Playwright 自测脚本（24 项断言）
- `shoot.py` — 截图脚本（摆场景 + 压缩到 256KiB 以内）
