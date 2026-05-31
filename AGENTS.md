# 火柴人决斗 · Stickman Duel

单文件 HTML5 Canvas 火柴人持剑对战 demo。

## 结构

- `index.html` — 唯一交付件，内联 CSS + JS，零依赖。双击即可运行。
- `README.md` — 操作说明与可调参数。
- `CHANGELOG.md` — 倒序变更记录。

## 技术栈

- 原生 HTML5 + Canvas 2D + Vanilla JS
- 无构建步骤、无依赖、无包管理器

## 关键代码位置（`index.html`）

- 物理 / 战斗常量集中在 `<script>` 顶部（`GRAVITY` / `SWING_*` / `HIT_*` / `KNOCKBACK_*`）
- `class Stickman` — 玩家状态机：移动、跳跃、挥剑动画、受击
- `swordHits(opp)` — 命中判定，取剑尖 + 剑中段两个采样点对 AABB
- `spawnHitFx` / `particles` — 命中粒子
- `loop()` — 主循环（requestAnimationFrame）

## 约定

- 调平衡只动顶部常量，不要散落到逻辑里
- 新增武器/角色时优先扩展 `Stickman.controls`，保持单类
- 任何视觉调整保持火柴人简笔风格（线条 + 圆头），不要引入位图素材
