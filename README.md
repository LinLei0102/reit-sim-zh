# REIT 大亨 2.0（REIT SIM 2.0）

> **正式中文名：REIT 大亨**　英文原名保留为 REIT SIM。
> 取「大亨」是因为中文语境里它已经是经营类模拟游戏的通名（地产大亨／铁路大亨），
> 一眼能看出这是"把一门生意做大"的游戏；而 REIT 作为房地产投资信托的通用缩写，
> 中文财经媒体照写不误，换成"信托""地产基金"反而丢掉"上市、可交易、要派息"这层意思。
> 副标题讲清楚玩法：**15 年，经营一家上市地产公司**。

你在 15 年里经营一家上市房地产投资信托（REIT）：低价借钱、买下收益高于利息的楼、给股东派发持续增长的股息，并且别让现金耗尽。每隔一年，董事会都要就你去留投一次票。多结局。

**在线游玩：<https://linlei0102.github.io/reit-sim-zh/>**（GitHub Pages，桌面浏览器最佳）

> 上游原作：<https://github.com/albanacht/reit-game-2> · 线上版 <https://albanacht.github.io/reit-game-2/> · 本仓库基于 commit `b859627`（"Final BUgs"）。
> 本仓库是它的**简体中文汉化版**，玩法、数值、美术与代码结构全部沿用原作，仅增加中文语言层与语言切换入口。汉化细节见 [LOCALIZATION-zh.md](LOCALIZATION-zh.md)。

## 怎么玩

直接用浏览器打开 `index.html`，或把整个目录放到任意静态服务器（GitHub Pages、nginx、`python -m http.server`）上。桌面浏览器体验最好。

主循环只有四步：

1. **借便宜的钱** —— 期限越长利率越高，杠杆越高契约条款越紧。
2. **买能赚钱的楼** —— 楼的资本化率（cap rate）要高于你的借款利率，这个差额就是利润。
3. **派持续增长的股息** —— 股东要的是逐年上涨的股息，付不出来股价就跌。
4. **别断现金** —— 危机来时银行会收紧授信，现金断了就是破产管理。

顶部导航：**地图 / 物业 / 财务 / 董事会 / 交易室 / 员工**。右上角 `▸▸ Year end` 一路推进到年末，遇到需要你决策的事会停下。

## 目录结构

```
index.html            页面骨架 + 启动逻辑（含开始界面、顶栏、设置入口）
css/                  style.css 主界面 · v2.css 2.0 面板 · shell.css 顶栏与视图
js/                   游戏逻辑，按模块拆成 50 余个文件（state → world → 各系统 → ui）
  i18n.js             汉化运行时：__L / __LS 查表、静态文本直译、设置面板
  i18n-zh.js          简体中文语言包（构建产物，6,400+ 条）
assets/               楼宇照片、人物头像、结局插画、城市地图
save/                 残局存档与免安装导入页
tools/                原作自带的自动化脚本；tools/i18n/ 是本次汉化的构建与校验脚本
```

## 本地跑起来

```bash
# 任意静态服务器都行，例如
python -m http.server 8199
# 然后打开 http://127.0.0.1:8199/
```

不要用 `file://` 直接双击 `index.html`：浏览器会以不透明来源处理本地文件，`localStorage` 存档会失效。

## 存档

* 游戏每季度、每次操作后自动存到 `localStorage` 的 `reitsim2.save`。
* 标题页出现「继续上一局」就说明有存档可读。
* `save/endgame-2.0-zh.json` + `save/import.html`：第 14 年的残局存档与导入页，用来直接查看后期内容的汉化。

## 许可与致谢

原作代码与素材版权归 albanacht 所有，本仓库仅在其之上添加中文语言层。上游仓库未附许可文件；再分发前请先与原作者确认。第三方图片素材来源同上游 `assets/`。

---

## 简体中文汉化

### 依据

| 项 | 值 |
|---|---|
| 上游仓库 | <https://github.com/albanacht/reit-game-2> |
| 上游 commit | `b859627ab72874c6bd675387e37a1241bd2fab2e`（"Final BUgs"） |
| 路线 | **路线 B：构建期源码打标** + 运行时语言包（无覆盖层、无角落浮窗） |
| 交付 | `js/i18n.js`（运行时）、`js/i18n-zh.js`（语言包）、`tools/i18n/`（构建脚本）、`save/`（残局存档） |

### 为什么选 B 而不是覆盖层

原作没有任何 i18n 系统，文本以 ES5 字符串拼接 + 少量模板字符串直接写进 `innerHTML`，且大量文本参与业务判断（`if (mood === 'complacent')`、`DIFF[difficulty]`）。运行时 DOM 覆盖层在这里只能覆盖 85% 上下，且带标签的整句会被拆成碎片，中文语序无法控制。所以采用**源码打标**：

* 每个展示用字面量被 `__LS("... ")` 包住，模板字符串加上 `__L` 标签（`__L\`Year ${y}\``）。
* 运行时按键查表：命中返回中文，未命中返回英文原文——**永远不会显示 undefined，也永远不改动游戏逻辑**。
* 12,425 个打标点、6,541 条词条（其中 258 条带插值占位符）。

### 打标的安全边界

打标脚本（`tools/i18n/1-tag-strings.mjs`）与安全分析（`2-safety.mjs`）会跳过并保护两类字符串：

1. **逻辑位置**：`===`/`!==` 比较、`switch` 分支、`querySelector/getElementById/classList/split/replace` 等方法的实参、属性名、成员名、`RegExp` 实参。
2. **表的键**：任何与代码中某个属性名重名的字面量（`DIFF['normal']` 这类查表），以及驼峰/路径/CSS 类名/常量形状的字符串。

最终 1,244 条被列入「不可译」白名单（游戏把它当键用的值，例如 `normal`、`growth`、`complacent`），882 条被判定为纯标记或纯符号而原样保留。合入前逐条校验：占位符序列必须一致、HTML 标签集合必须一致、属性名集合必须一致。

### 语言切换

右上角齿轮 **⚙ 设置** → 语言 / Language：

* **简体中文**（默认）
* **English** —— 回到原文对照；切换时先调用 `Save.save()` 落盘，再刷新页面，不丢进度。

入口在设置面板内，不在角落浮动按钮上。语言状态存 `localStorage` 的 `reitsim2.lang`。

### 残局存档（免从头解锁）

`save/import.html` 是免安装的导入页，存档内联，离线双击可用：

1. 先打开一次游戏页面，让浏览器建立本站存储。
2. 同站点打开 `save/import.html` → 点「写入存档」（它会先帮你把现有存档备份到 `reitsim2.save.backup`）。
3. 回游戏刷新 → 标题页出现「继续上一局」。

存档停在**第 14 年 Q2**：已经完整走过一次危机、7 处物业、董事会与在途决策齐全。只写 `reitsim2.save` 一个键，不碰其它存档位。还原旧档：

```js
localStorage.setItem('reitsim2.save', localStorage.getItem('reitsim2.save.backup'))
```

### 跟版（上游更新后）

```bash
git checkout <新 commit> -- .          # 或重新 clone 上游
node tools/i18n/1-tag-strings.mjs <repo>   # 重新打标（幂等性：只对未打标的字面量插入）
node tools/i18n/1b-tag-slash-units.mjs    # 单位片段（" / yr"、" / qtr"）
node tools/i18n/2-safety.mjs              # 重算不可译白名单
node tools/i18n/3-corpus.mjs              # 重新导出待译语料
node tools/i18n/4-merge.mjs               # 合并译文 → js/i18n-zh.js（缺键会列出 id）
```

新键允许先回退英文上线，再按 `4-merge.mjs` 报出的 id 补译。脚本默认读 `work/` 下的中间产物（语料、分片、白名单），目录结构见 `tools/i18n/README.md`。

### 静态资源压缩

仓库里的 178 张图片做过一次瘦身，原始文件留在本地 `backup/assets-original/`（不进仓库）：

| 处理 | 结果 |
|---|---|
| 先跑无损（oxipng / 剥 EXIF / Huffman 重排） | **收益 0%**：上游的 JPEG 已无元数据，PNG 也已优化过 |
| 改用 JPEG 重编码 q72、progressive、mozjpeg | 12.95 MB → **7.96 MB（-38.6%）**，尺寸不变 |
| PNG（7 张董事会立绘） | 重新以 zlib 最高级别编码，**像素逐字节一致**（已用 sharp raw 对比校验），143 KB → 96 KB |
| 目录总计 | `assets/` 13 MB → 8 MB；整站仓库约 26 MB |

这是**有损**的一步（q72），不是"无损压缩"；要更高画质可把 `work/compress.mjs` 的 `Q` 调回 82（-16%）或 90（几乎不省），原图在 `backup/assets-original/` 可直接覆盖回去。

### 已知限制

* **刻意保留英文**：人名（Gary、Kessler、Jenkins…）、公司名、地名 Riverton、代码标识符、`$1.2M` 这类金额与 `Q1–Q4`/`Y3` 期号。
* **受逻辑限制未译的少量标签**：少数同时充当表键的枚举值（如董事会情绪 `Delighted`、会议播放速度 `Normal/Fast/Instant`）在源码中既用于显示又用于判断，强行翻译会让分支失效，因此保留英文。要彻底解决需要把比较改成键比较，属于改动业务逻辑，本次不做。
* **在线排行榜的结局列**：来自远端 JSONBin 的历史数据，渲染时已通过 `__LS` 映射成中文，但新出现的结局名需先补进语言包。
* 原生弹窗（`alert/confirm`）在当前版本未使用，故未覆盖。
