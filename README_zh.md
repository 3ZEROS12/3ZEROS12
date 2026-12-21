# Jason Song (@3ZEROS12)

*现实中内敛，思想上活泼。平时做一些轻量 AI Agent 工具链与文档视觉工程小件。*

[English](./README.md) | **简体中文** · [**npm (`~jason-zeros`)**](https://www.npmjs.com/~jason-zeros) · [**GitHub (`@3ZEROS12`)**](https://github.com/3ZEROS12) · [**Email**](mailto:jiaxinsong312@gmail.com)

---

## Pi 终端套件（Pi Terminal Suite）

发布在 [npm](https://www.npmjs.com/~jason-zeros) 上的五个 MIT 开源包，其中四个是面向 [Pi Coding Agent](https://github.com/earendil-works/pi-coding-agent) 的插件，另一个是面向 MCP 客户端的桥接服务（`TypeScript` · **累计超过 27,500 次 npm 下载** · **`185/185` 项自动化测试通过**）。四个 Pi 插件各自挂载在独立的终端交互槽位（`aboveEditor`、运行时工具与 Skill 协同、`belowEditor`、`status-only` 底栏），同时开启也互不打架；`lingual-mcp` 则把同一套模式引擎开放给任意 MCP 客户端。

```bash
pi install npm:pi-lingual
pi install npm:toolflow
pi install npm:pi-anchor
pi install npm:pi-tui-status-beautifier
npx -y lingual-mcp
```

| 插件 | 版本与累计下载量 | 核心设计与覆盖场景 | 测试验证 |
| :--- | :--- | :--- | :--- |
| **[`pi-lingual`](https://github.com/3ZEROS12/pi-lingual)** | [![npm](https://img.shields.io/npm/v/pi-lingual?color=blue&label=npm)](https://www.npmjs.com/package/pi-lingual) [![downloads](https://img.shields.io/npm/dt/pi-lingual?color=22c55e&label=downloads)](https://www.npmjs.com/package/pi-lingual) | **`aboveEditor` 双语伴学视窗与提示词转写**：把等待模型响应的空白时间变成 `<= 9` 行的双语视窗（`[Spoken]` 口语 + `[Written]` 书面 + 核心词汇，`Alt+C`），支持 `Alt+R` 原位转写英文并完整保留代码块，并提供 `/lingual` 控制台与 `lingual_config` Agent 工具。 | `125/125` 通过 |
| **[`toolflow`](https://github.com/3ZEROS12/toolflow)** | [![npm](https://img.shields.io/npm/v/toolflow?color=blue&label=npm)](https://www.npmjs.com/package/toolflow) [![downloads](https://img.shields.io/npm/dt/toolflow?color=22c55e&label=downloads)](https://www.npmjs.com/package/toolflow) | **Skill 与工具协同编排器**：自动盘点当前环境已安装的 Tools、Skills、MCP 服务以及正在连接中的 pending namespaces，按任务编排多阶段调用链（`/toolflow compose`），支持按需唤醒沉睡的 `deferred` 工具（`/toolflow activate`），并开放 Agent 自控工具（`status` / `on` / `off` / `activate`）。 | `16/16` 通过 |
| **[`pi-tui-status-beautifier`](https://github.com/3ZEROS12/pi-tui-status-beautifier)** | [![npm](https://img.shields.io/npm/v/pi-tui-status-beautifier?color=blue&label=npm)](https://www.npmjs.com/package/pi-tui-status-beautifier) [![downloads](https://img.shields.io/npm/dt/pi-tui-status-beautifier?color=22c55e&label=downloads)](https://www.npmjs.com/package/pi-tui-status-beautifier) | **`status-only` 底栏排版引擎**：内置 `4` 套跨终端字体安全的配色预设（`claude`、`stream`、`nord`、`glow`），提供可选的 Pi 1.10+ 双行统计页脚并兼容 Pi 1.7–1.10（`/beautify footer on`），窄分屏（`<80` 列）自动将闲置徽标折叠为 `(+N idle)`，重绘循环零同步磁盘读取。 | `24/24` 通过 |
| **[`pi-anchor`](https://github.com/3ZEROS12/anchor)** | [![npm](https://img.shields.io/npm/v/pi-anchor?color=blue&label=npm)](https://www.npmjs.com/package/pi-anchor) [![downloads](https://img.shields.io/npm/dt/pi-anchor?color=22c55e&label=downloads)](https://www.npmjs.com/package/pi-anchor) | **`belowEditor` 跨会话便签与对话现场定位**：输入 `pin:` 在 `0ms` 写入按工作区隔离的 `~/.anchor/state.json`（不污染 `git status`），支持 `[k/n]` 清单推进与 `Alt+A` 停靠栏折叠，并可通过 `/anchor back` 一键切回原始 `.jsonl` 会话。 | `12/12` 通过 |
| **[`lingual-mcp`](https://github.com/3ZEROS12/lingual-mcp)** | [![npm](https://img.shields.io/npm/v/lingual-mcp?color=blue&label=npm)](https://www.npmjs.com/package/lingual-mcp) [![downloads](https://img.shields.io/npm/dt/lingual-mcp?color=22c55e&label=downloads)](https://www.npmjs.com/package/lingual-mcp) | **`pi-lingual` 的 MCP 桥接服务**：通过 stdio 向 Claude Code、Cursor、Windsurf 等 MCP 客户端暴露同一套模式引擎的工具（`lingual_transform_spec`、`lingual_bilingual_companion`、`lingual_prompt_template`）与提示词（`spec_prompt`、`conventional_commit`）；无密钥时回退为编译后的系统提示词，也可配置 OpenAI 兼容端点。 | `8/8` 通过 |

---

## TypeScene

**[TypeScene](https://github.com/3ZEROS12/TypeScene)**（`Nuxt 4` · `Vue 3` · `TypeScript` · GPL-3.0）——基于 TypeWords 重构的打字学英语工具，提供可安装的在线 PWA 与免环境的 Windows 绿色便携版。

- **在线体验**：打开 [3zeros12.github.io/TypeScene](https://3zeros12.github.io/TypeScene/)，可从浏览器安装为独立应用并离线使用。
- **Windows 便携版**：前往 [Releases](https://github.com/3ZEROS12/TypeScene/releases) 下载 `TypeScene-win-portable.zip`，解压后双击 `TypeScene.exe` 即可使用，无需安装 Node.js。
- **FSRS-6 记忆曲线**：按天稳定调度并加入防雪崩抖动，按提取概率 `R` 优先复习最易遗忘的单词，内置 7 天复习规划页。
- **情景口语盲打**：贴近日常交锋的多幕情景对话，提供多档语气分支、字面直译对照与可泛化的换句公式。
- **词根拆解**：高频释义置顶、冷门义折叠，并在释义下方展示词根拆解与跨词书同族词线索。
- **ECDICT 查词支持**：文章行间生词提示与点击查词使用基于 MIT 许可 [ECDICT](https://github.com/skywind3000/ECDICT) 重新生成的查词索引。

---

## Python 工程实践与早期原型

- **[`digit-recognition-fastapi`](https://github.com/3ZEROS12/digit-recognition-fastapi)** (`Python` · `PyTorch` · `OpenCV` · `FastAPI`)
  面向印章与多位数手写场景的文档视觉预处理与异步识别接口（`POST /predict`）：包含 HSV 红色印章滤除、Canny + Hough 倾斜校正、六宫格区域切分与 Otsu 轮廓字符切分，并接入 PyTorch CNN 权重推理（`models/mnist_cnn_model_best.pth`）。

- **银行内网纸质存单表格 OCR 自动提取工具** *（暑期银行实习私有仓库）* (`Python` · `RapidOCR / ONNX` · `OpenCV` · `PyMuPDF` · `openpyxl`)
  面向无外网隔离环境开发的离线表格识别流水线；通过仿射纠偏、Telea 表格线去除与 `15` 位客户号规则锚定，将原先单张约 `15` 分钟的人工核对录入压缩至 `8–18` 秒。

- **[`Gabriel`](https://github.com/3ZEROS12/Gabriel)** (`Python` · `SQLite FTS5` · `sqlite-vec` · `39/39 pytest 通过` · *早期原型归档*)
  早期用于追踪 CLI 编程智能体长会话的 `1/4` 屏桌面伴侣，内置本地混合检索（BM25 + 向量 RRF 融合）；其中的任务与检索思路后来沉淀进了 `pi-anchor` 与 `toolflow`。

---

## 随笔：生活、学习与未来

<details>
<summary><b>展开阅读个人随笔（中文 &amp; English）</b></summary>
<br>

我现实中内敛，但是思想上很活泼放纵，喜欢想很多东西，技术，未来。我迷茫过，但走过那些心理上的难关之后，觉得能够像现在这样矛盾而充实地活下去，本身就很好。

我爱我的生活。我喜欢打羽毛球，我认为这是一个很优秀的运动，既需要脑力还有想象力，又需要协调性和健壮的身体。跑步就不这样了，在上一整个暑假坐在办公桌前工作，美美吃的时候胖了超过20斤，然后下定决心开始跑步，算是小有成就。然后是骑自行车，校内骑行很枯燥，一样的风景，一样的日程，形形色色但是被我的性格所阻挡在我世界之外的个体也不会让我有多少激荡。野骑就不一样了，自由，放荡，不是世界裹挟着我，我带着风，带着连接着我的事物的芬芳无限地向前。两者对比下来后，最重要的是，终于可以放下心，随意看看四周了，不用担心交通事故的骤降。

我享受学习。学习，我认为可能也是一项运动吧，我不愿意把它跟我的生活相分离，但篇幅所限，而且大家似乎不这样认同。同样付出着时间和汗水，只是有着不同权重平衡下的投入，但收获也不一样啊。眼界，素质，待人接物的能力（为什么我还没有学好呢？...），认知（老生常谈，但是绝对的重要）。种种种种，汇聚而来的幸福感，同时如果时间充足还是没有太过的痛苦，只是时间带来的不可抗力导致的连锁反应。至于这种经历，我不必多说，经历过严苛的考试，但这不是我想要反驳我认为学习是一种享受的理由，也不接受别人如此反驳。我不认为那是一种学习，姑且对我而言，那种痛苦还是更像大家认为的运动一点吧。承受过撕裂精神，还有肉体的苦痛，最终绽放的花，我认为是苦难，而非享受。就如战争过后，断壁残垣下的孩童与玩偶，有人推崇，但我感受不到那种美。那是灾难，投射出爱，但不承载爱。

我平时喜欢琢磨技术和未来，偶尔顺手写一点代码，大概也是这种思考的延伸。我始终觉得，好的技术应该像真正的学习一样，去拓宽人的眼界与自主性，别反过来变成另一种更密集的仓促把人裹挟住。有时候看着现在越来越快的工具迭代，我也会想，人到底是在借着技术走得更远，还是只是在更急的节奏里被动地疲于奔命？这个问题我还没有完全想透，但遇到日常里具体的磕绊时，能写几行代码把它顺手抚平，那种顺畅感本身就足够让人开心了。页面上方留着的几个小物件，就是过去路上踩出的脚印；如果刚好有一两个能替你省下几分钟对着屏幕的焦躁，让你早点合上电脑出去吹吹风，那就再好不过了。

---

In person I am reserved, almost quiet, yet inside my own head my thoughts run wild and unrestrained. I like thinking about all sorts of things: technology, the future, where everything is heading. I have been lost before. I believe in the existence of the Lord, and I feel it was only through His guidance that I made it through certain dark stretches of the mind. Yet I am not religious. It is a contradiction, I know, but a deeply fulfilling one. So, if You truly exist, please let me keep living like this, contradictory and full. I will carry out Your *love*.

I love my life. I love playing badminton. To me it is a remarkable sport because it demands intellect and imagination just as much as coordination and a strong body. Running is nothing like that. After spending an entire summer sitting at an office desk working, eating happily, and putting on more than twenty pounds, I finally resolved to start running, and I suppose I have made some modest progress. Then there is cycling. Riding around campus is dull: the same scenery, the same schedule, and a crowd of all kinds of people kept outside my world by my own temperament, stirring very little in me. Riding out in the wild is another thing altogether. It is free, almost reckless. The world is no longer shoving me along; I am the one carrying the wind, carrying the fragrance of everything connected to me, moving endlessly forward. Set the two side by side, and what matters most is that out on the open road I can finally let my guard down and just look around at the world, without bracing for a traffic accident to drop out of nowhere.

I enjoy learning. Learning, I think, might be a sport too. I hate separating it from the rest of my life, though space here is short and most people do not seem to see it that way. Either way you put in time and sweat, just balanced with different weights, and what you get back is different too: perspective, character, the art of dealing with people (why haven't I gotten the hang of this yet?...), and understanding (a cliché, I know, but an essential one). All of these things gather into a quiet happiness. As long as there is enough time, there is very little pain in it; when pain does show up, it is usually a chain reaction set off by the brute force of a ticking clock. I do not need to say much about that kind of experience. I have been through brutal exams, yet I refuse to take them as proof against my belief that learning is a joy, and I will not accept that argument from anyone else either. To me, that was not learning at all. If anything, that kind of torment is closer to what most people think of as grueling physical training. A flower that blooms only after tearing apart the spirit and the flesh is what I call suffering, not joy. It is like a photograph of a child holding a doll among shattered walls after a war. Some people praise the beauty of that image, but I cannot feel it. That is a catastrophe. It reflects love, perhaps, by contrast, but it does not carry love.

Thinking about technology and the future, and writing a bit of code when an idea takes hold, feels like an extension of the same instinct. Good technology, much like real learning, ought to widen human perspective and autonomy rather than wrap people in a faster kind of haste. Watching how quickly tools and models churn today, I sometimes wonder whether we are genuinely reaching further through technology or just being shoved along at a steeper pace. I still do not have a clean answer to that, yet whenever I bump into a small annoyance in daily work, writing a few lines of code to smooth it out brings its own quiet joy. What sits above on this page are simply footprints left along the way; if one or two of these tools happen to save you a few minutes of frustration at your screen so you can close your laptop a little earlier and step outside to catch some fresh air, that is more than enough for me.

</details>
