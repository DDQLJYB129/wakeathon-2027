# 雾客松 WAKEATHON 2027 · 参赛作品集｜待到秋来九月八

雾客松 WAKEATHON 2027 参赛作品（团队：**待到秋来九月八**，个人团队，无指导教师）。4 件作品，3 个赛道，全部单文件 HTML、点开即玩。

**在线直接玩：<https://ddqljyb129.github.io/wakeathon-2027/>**

## 作品一览

| 志愿 | 赛道 | 作品 | 在线打开 |
|---|---|---|---|
| 第一志愿 | AI × 文旅 | 《你在几楼》· 重庆折叠带路卡 | [works/01-nizai-jilou.html](https://ddqljyb129.github.io/wakeathon-2027/works/01-nizai-jilou.html) |
| 第二志愿 | AI × 游戏（主推） | 《一指刹车 · 山城醒来》 | [works/02-yizhishache.html](https://ddqljyb129.github.io/wakeathon-2027/works/02-yizhishache.html) |
| 第二志愿 | AI × 游戏（备选） | 《穿楼轻轨 · 重庆李子坝》 | [works/02-chuanlou-qinggui.html](https://ddqljyb129.github.io/wakeathon-2027/works/02-chuanlou-qinggui.html) |
| 第三志愿 | AI × 开放创新 | 《48 小时 · 雾客松组队盘》 | [works/03-48h-zuoduipan.html](https://ddqljyb129.github.io/wakeathon-2027/works/03-48h-zuoduipan.html) |

## 1｜《你在几楼》· 重庆折叠带路卡（AI × 文旅）

> 别的导航告诉你「往哪走」，我们告诉你「你在几楼」——把「上 8 层出门是马路」的重庆，折叠成一张能一步步走的带路卡。

- 5 条折叠路线：R1 洪崖洞→千厮门大桥 / R2 魁星楼·临江门 / R3 李子坝·轻轨穿楼 / R4 两路口→菜园坝·皇冠大扶梯 / R5 十八梯
- 每条 3 步、每步有来源；左侧高度尺、楼层步卡、追问、挑战结果卡
- 30 秒实跑录屏：[assets/nizai-jilou-30s.mp4](assets/nizai-jilou-30s.mp4)（[在线看](https://ddqljyb129.github.io/wakeathon-2027/assets/nizai-jilou-30s.mp4)）
- 页面自带「离线单页 · 不联网」「离线单页：仅预置回答（非 AI 生成）」标签，如实披露；路线信息来自公开资料，页面注明「出行以现场标识与官方交通信息为准」

## 2｜《一指刹车 · 山城醒来》One Finger Brake: Wake Up, Chongqing（AI × 游戏，主推）

> 山城还没醒，八站夜路，每一站只有十秒。按住刹车、松开放行，刹准一站亮一盏灯；八盏亮起，天就亮了。

- WAKE UP WITH AI · 山城夜路八站：较场口 → 李子坝 → 鹅岭 → 菜园坝 → 长江大桥 → 洪崖洞 → 千厮门 → 朝天门
- 玩法：按住刹车、松开放行；每站 10 秒倒计时，把车停进绿色车位。距车位中心 ≤34px 判 perfect，否则 ok；停早 / 冲过头 / 超时均未中
- 单文件、离线可开、零外链；Canvas 2D 全程序化绘制，WebAudio 实时合成音效；触摸 / 鼠标 / 空格 / 回车都能玩
- 自动测试：八站全亮 8/8（PERFECT 5 · MISSED 0 · 26 SEC）；不刹车 / 不操作分支正常
- 备选同赛道作品：[works/02-chuanlou-qinggui.html](works/02-chuanlou-qinggui.html) —《穿楼轻轨 · 重庆李子坝》：绿色窗口内按空格 / 点击让列车刚好穿楼，3 条命，越穿越快

## 3｜《48 小时 · 雾客松组队盘》（AI × 开放创新）

> 参加黑客松最怕 48 小时里「一个人干所有活」。选一选你会什么、想去哪个赛道、队里已有几个人，这页就给你配出 4 人理想小队。

- 输入：① 你会什么（多选 9 项）② 想去的赛道 ③ 队里现在几个人
- 输出：推荐 4 人小队（已覆盖 / 缺口）、缺口招募文案（一键复制）、48 小时节奏、30 秒路演三句话
- 纯前端单页、离线可用、零外链；内建自测 8/8

## 怎么玩

- 在线：打开 <https://ddqljyb129.github.io/wakeathon-2027/>，点任意一张卡片的「打开作品」
- 离线：clone 本仓库后，直接双击 `works/` 下对应的 HTML 文件

## 目录

```
index.html                    作品导航页（GitHub Pages 首页）
works/01-nizai-jilou.html     《你在几楼》· 重庆折叠带路卡
works/02-yizhishache.html     《一指刹车 · 山城醒来》
works/02-chuanlou-qinggui.html《穿楼轻轨 · 重庆李子坝》
works/03-48h-zuoduipan.html   《48 小时 · 雾客松组队盘》
assets/                       截图与 30 秒实跑录屏
```

## AI 使用披露

- 代码、文案起草、自动化测试与截图：AI 助手（Doubao）辅助完成；人工：团队「待到秋来九月八」负责方向取舍、试玩判断与最终提交确认。
- 游戏内不含联网大模型；除《你在几楼》页面标明的「仅预置回答（非 AI 生成）」外，其余作品页内没有 AI 模块，不冒充在线 AI 能力。
- 全部作品：单文件 HTML、零外链、零第三方图片 / 字体 / 音频 / 库。
