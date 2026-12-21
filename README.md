# Jason Song (@3ZEROS12)

*Undergraduate developer building lightweight AI agent tooling and applied document-vision pipelines.*

**English** | [简体中文](./README_zh.md) · [**npm (`~jason-zeros`)**](https://www.npmjs.com/~jason-zeros) · [**GitHub (`@3ZEROS12`)**](https://github.com/3ZEROS12) · [**Email**](mailto:jiaxinsong312@gmail.com)

---

## Pi Terminal Suite

Five focused MIT-licensed packages on [npm](https://www.npmjs.com/~jason-zeros) for [Pi Coding Agent](https://github.com/earendil-works/pi-coding-agent) and MCP clients (`TypeScript` · **27,500+ total npm downloads** · **`185/185` automated tests passing**). The four Pi extensions each mount to their own terminal slot (`aboveEditor`, runtime tool/skill orchestration, `belowEditor`, and `status-only` footer) so they run side by side without layout conflicts, and `lingual-mcp` exposes the same mode engine to any MCP client.

```bash
pi install npm:pi-lingual
pi install npm:toolflow
pi install npm:pi-anchor
pi install npm:pi-tui-status-beautifier
npx -y lingual-mcp
```

| Package | Registry & Total Downloads | Architecture & Scope | Verified Tests |
| :--- | :--- | :--- | :--- |
| **[`pi-lingual`](https://github.com/3ZEROS12/pi-lingual)** | [![npm](https://img.shields.io/npm/v/pi-lingual?color=blue&label=npm)](https://www.npmjs.com/package/pi-lingual) [![downloads](https://img.shields.io/npm/dt/pi-lingual?color=22c55e&label=downloads)](https://www.npmjs.com/package/pi-lingual) | **`aboveEditor` Bilingual HUD & Prompt Rewriter**: Turns model wait time into a compact `<= 9`-line `[Spoken]` + `[Written]` + vocab sidecar (`Alt+C`), rewrites drafts into technical English keeping code blocks intact (`Alt+R`), and exposes `/lingual` hub + `lingual_config` agent tool. | `125/125` pass |
| **[`toolflow`](https://github.com/3ZEROS12/toolflow)** | [![npm](https://img.shields.io/npm/v/toolflow?color=blue&label=npm)](https://www.npmjs.com/package/toolflow) [![downloads](https://img.shields.io/npm/dt/toolflow?color=22c55e&label=downloads)](https://www.npmjs.com/package/toolflow) | **Skill & Tool Synergy Orchestrator**: Auto-discovers installed tools, Skills, MCP servers, and connecting pending namespaces, composes staged pipelines (`/toolflow compose`), wakes deferred tools on demand (`/toolflow activate`), and provides agent controls (`status` / `on` / `off` / `activate`). | `16/16` pass |
| **[`pi-tui-status-beautifier`](https://github.com/3ZEROS12/pi-tui-status-beautifier)** | [![npm](https://img.shields.io/npm/v/pi-tui-status-beautifier?color=blue&label=npm)](https://www.npmjs.com/package/pi-tui-status-beautifier) [![downloads](https://img.shields.io/npm/dt/pi-tui-status-beautifier?color=22c55e&label=downloads)](https://www.npmjs.com/package/pi-tui-status-beautifier) | **`status-only` Footer Engine**: Normalizes extension badges into `4` font-safe presets (`claude`, `stream`, `nord`, `glow`), adds an opt-in Pi 1.10+ telemetry footer with Pi 1.7–1.10 parity (`/beautify footer on`), folds idle badges into `(+N idle)` on `<80`-col splits, and avoids sync disk reads on redraws. | `24/24` pass |
| **[`pi-anchor`](https://github.com/3ZEROS12/anchor)** | [![npm](https://img.shields.io/npm/v/pi-anchor?color=blue&label=npm)](https://www.npmjs.com/package/pi-anchor) [![downloads](https://img.shields.io/npm/dt/pi-anchor?color=22c55e&label=downloads)](https://www.npmjs.com/package/pi-anchor) | **`belowEditor` Sticky Notes & Session Bookmarks**: Captures `pin:` notes at `0ms` into workspace-isolated `~/.anchor/state.json` (zero `git status` noise), tracks `[k/n]` checklists, folds via `Alt+A`, and resumes original `.jsonl` sessions via `/anchor back`. | `12/12` pass |
| **[`lingual-mcp`](https://github.com/3ZEROS12/lingual-mcp)** | [![npm](https://img.shields.io/npm/v/lingual-mcp?color=blue&label=npm)](https://www.npmjs.com/package/lingual-mcp) [![downloads](https://img.shields.io/npm/dt/lingual-mcp?color=22c55e&label=downloads)](https://www.npmjs.com/package/lingual-mcp) | **MCP Bridge for `pi-lingual`**: Exposes the same mode engine over stdio as MCP tools (`lingual_transform_spec`, `lingual_bilingual_companion`, `lingual_prompt_template`) and prompts (`spec_prompt`, `conventional_commit`) for Claude Code, Cursor, Windsurf, and other MCP clients; works keyless via compiled prompts or with an OpenAI-compatible endpoint. | `8/8` pass |

---

## TypeScene

**[TypeScene](https://github.com/3ZEROS12/TypeScene)** (`Nuxt 4` · `Vue 3` · `TypeScript` · GPL-3.0) — a typing-based English vocabulary trainer rebuilt from TypeWords, offered as an installable online PWA and a no-setup Windows portable build.

- **Online PWA**: open [3zeros12.github.io/TypeScene](https://3zeros12.github.io/TypeScene/) and install it from the browser for offline use.
- **Windows portable release**: download `TypeScene-win-portable.zip` from [Releases](https://github.com/3ZEROS12/TypeScene/releases) and run `TypeScene.exe` without installing Node.js.
- **FSRS-6 memory curve**: day-stable scheduling with anti-avalanche fuzz, retrieval-probability-prioritized reviews, and a 7-day review planner.
- **Scenario blind-typing**: real-life dialogue scenes with tone branches, literal-translation comparisons, and reusable phrasing patterns.
- **Root breakdown**: high-frequency senses pinned above folded rare meanings, with word-root decomposition and word-family links across dictionaries.
- **ECDICT lookup**: article glosses and click-to-look-up use a lookup index generated from MIT-licensed [ECDICT](https://github.com/skywind3000/ECDICT).

---

## Applied Python & Earlier Prototypes

- **[`digit-recognition-fastapi`](https://github.com/3ZEROS12/digit-recognition-fastapi)** (`Python` · `PyTorch` · `OpenCV` · `FastAPI`)
  Document-vision preprocessing and CNN inference service (`POST /predict`): HSV red-seal suppression, Canny + Hough tilt deskewing, 6-zone grid and Otsu contour segmentation, paired with a trained PyTorch CNN (`models/mnist_cnn_model_best.pth`).

- **Offline Bank Receipt & Asset Table OCR Workbench** *(Private internship repository)* (`Python` · `RapidOCR / ONNX` · `OpenCV` · `PyMuPDF` · `openpyxl`)
  Air-gapped document extraction pipeline built during a summer bank internship; combines affine deskewing, Telea grid-line suppression, and `15`-digit customer ID anchoring to compress `~15`-minute manual paper transcription down to `8–18` seconds per sheet.

- **[`Gabriel`](https://github.com/3ZEROS12/Gabriel)** (`Python` · `SQLite FTS5` · `sqlite-vec` · `39/39 pytest` · *Archived Prototype*)
  Early `1/4`-screen desktop sidecar for watching CLI coding agent transcripts with local hybrid search (BM25 + vector Reciprocal Rank Fusion), before its workflow ideas distilled into `pi-anchor` and `toolflow`.

---

## Notes on Life, Learning & the Future

<details>
<summary><b>Read the personal essay (EN &amp; 中文)</b></summary>
<br>

In person I am reserved, almost quiet, yet inside my own head my thoughts run wild and unrestrained. I like thinking about all sorts of things: technology, the future, where everything is heading. I have been lost before. I believe in the existence of the Lord, and I feel it was only through His guidance that I made it through certain dark stretches of the mind. Yet I am not religious. It is a contradiction, I know, but a deeply fulfilling one. So, if You truly exist, please let me keep living like this, contradictory and full. I will carry out Your *love*.

I love my life. I love playing badminton. To me it is a remarkable sport because it demands intellect and imagination just as much as coordination and a strong body. Running is nothing like that. After spending an entire summer sitting at an office desk working, eating happily, and putting on more than twenty pounds, I finally resolved to start running, and I suppose I have made some modest progress. Then there is cycling. Riding around campus is dull: the same scenery, the same schedule, and a crowd of all kinds of people kept outside my world by my own temperament, stirring very little in me. Riding out in the wild is another thing altogether. It is free, almost reckless. The world is no longer shoving me along; I am the one carrying the wind, carrying the fragrance of everything connected to me, moving endlessly forward. Set the two side by side, and what matters most is that out on the open road I can finally let my guard down and just look around at the world, without bracing for a traffic accident to drop out of nowhere.

I enjoy learning. Learning, I think, might be a sport too. I hate separating it from the rest of my life, though space here is short and most people do not seem to see it that way. Either way you put in time and sweat, just balanced with different weights, and what you get back is different too: perspective, character, the art of dealing with people (why haven't I gotten the hang of this yet?...), and understanding (a cliché, I know, but an essential one). All of these things gather into a quiet happiness. As long as there is enough time, there is very little pain in it; when pain does show up, it is usually a chain reaction set off by the brute force of a ticking clock. I do not need to say much about that kind of experience. I have been through brutal exams, yet I refuse to take them as proof against my belief that learning is a joy, and I will not accept that argument from anyone else either. To me, that was not learning at all. If anything, that kind of torment is closer to what most people think of as grueling physical training. A flower that blooms only after tearing apart the spirit and the flesh is what I call suffering, not joy. It is like a photograph of a child holding a doll among shattered walls after a war. Some people praise the beauty of that image, but I cannot feel it. That is a catastrophe. It reflects love, perhaps, by contrast, but it does not carry love.

Thinking about technology and the future, and writing a bit of code when an idea takes hold, feels like an extension of the same instinct. Good technology, much like real learning, ought to widen human perspective and autonomy rather than wrap people in a faster kind of haste. Watching how quickly tools and models churn today, I sometimes wonder whether we are genuinely reaching further through technology or just being shoved along at a steeper pace. I still do not have a clean answer to that, yet whenever I bump into a small annoyance in daily work, writing a few lines of code to smooth it out brings its own quiet joy. What sits above on this page are simply footprints left along the way; if one or two of these tools happen to save you a few minutes of frustration at your screen so you can close your laptop a little earlier and step outside to catch some fresh air, that is more than enough for me.

---

我现实中内敛，但是思想上很活泼放纵，喜欢想很多东西，技术，未来。我迷茫过，但走过那些心理上的难关之后，觉得能够像现在这样矛盾而充实地活下去，本身就很好。

我爱我的生活。我喜欢打羽毛球，我认为这是一个很优秀的运动，既需要脑力还有想象力，又需要协调性和健壮的身体。跑步就不这样了，在上一整个暑假坐在办公桌前工作，美美吃的时候胖了超过20斤，然后下定决心开始跑步，算是小有成就。然后是骑自行车，校内骑行很枯燥，一样的风景，一样的日程，形形色色但是被我的性格所阻挡在我世界之外的个体也不会让我有多少激荡。野骑就不一样了，自由，放荡，不是世界裹挟着我，我带着风，带着连接着我的事物的芬芳无限地向前。两者对比下来后，最重要的是，终于可以放下心，随意看看四周了，不用担心交通事故的骤降。

我享受学习。学习，我认为可能也是一项运动吧，我不愿意把它跟我的生活相分离，但篇幅所限，而且大家似乎不这样认同。同样付出着时间和汗水，只是有着不同权重平衡下的投入，但收获也不一样啊。眼界，素质，待人接物的能力（为什么我还没有学好呢？...），认知（老生常谈，但是绝对的重要）。种种种种，汇聚而来的幸福感，同时如果时间充足还是没有太过的痛苦，只是时间带来的不可抗力导致的连锁反应。至于这种经历，我不必多说，经历过严苛的考试，但这不是我想要反驳我认为学习是一种享受的理由，也不接受别人如此反驳。我不认为那是一种学习，姑且对我而言，那种痛苦还是更像大家认为的运动一点吧。承受过撕裂精神，还有肉体的苦痛，最终绽放的花，我认为是苦难，而非享受。就如战争过后，断壁残垣下的孩童与玩偶，有人推崇，但我感受不到那种美。那是灾难，投射出爱，但不承载爱。

我平时喜欢琢磨技术和未来，偶尔顺手写一点代码，大概也是这种思考的延伸。我始终觉得，好的技术应该像真正的学习一样，去拓宽人的眼界与自主性，别反过来变成另一种更密集的仓促把人裹挟住。有时候看着现在越来越快的工具迭代，我也会想，人到底是在借着技术走得更远，还是只是在更急的节奏里被动地疲于奔命？这个问题我还没有完全想透，但遇到日常里具体的磕绊时，能写几行代码把它顺手抚平，那种顺畅感本身就足够让人开心了。页面上方留着的几个小物件，就是过去路上踩出的脚印；如果刚好有一两个能替你省下几分钟对着屏幕的焦躁，让你早点合上电脑出去吹吹风，那就再好不过了。

</details>
