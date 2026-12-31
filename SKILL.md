---
name: de-ai
version: 1.4.1
display_name: DE-AI 去AI味总入口（de-ai）
display_name_en: DE-AI Router
description_zh: 对任意 Agent 说一句"去AI味"，自动跑完标记、一次重写（文风注入）、双道门禁（slop-gauge 机械量化与 stop-slop 五维评分）的完整流水线，机械分低于 55 或五维低于 35/50 自动打回重改。一行命令安装，内置 MIT 核心包兜底，子技能按 registry.json 自动补齐。
description_en: The de-AI router for any agent — one trigger phrase runs the full pipeline (mark, rewrite with personal style slot, dual QA gate of deterministic slop-gauge scoring and stop-slop five-dimension review), one-line install with bundled MIT core fallback, sub-skills fetched per registry.
description: 去AI味总入口（路由与组合器）。当用户说"给XX文章去AI味 / 去AI痕迹 / 人性化改写 / 这文章太AI了 / 没人味 / 不像人写的 / humanize / de-AI / remove AI flavor"时必须先加载本技能。它判定语言与任务并路由子技能（中文→humanizer-zh-plus，英文→humanizer，UI→taste-skill），文风插槽（DEAI_STYLE_SKILL 环境变量 / 提示词点名 / nuwa-skill 现蒸）注入作者样本，质检为 slop-gauge 机械量化与 stop-slop 双道门禁，子技能缺失按 registry.json 引导安装。 The de-AI router for any agent — one trigger phrase runs the full pipeline (mark, rewrite with personal style slot, QA score), one-line install with bundled core fallback.
---

# de-ai: DE-AI 去AI味总入口

本技能不直接改写文字。它负责子技能自检、路由判定、冲突裁决、流水线编排和输出格式。实际改写规则全部在子技能里。

## 第零步：子技能自检（Bootstrap）

路由前先确认子技能在位。判断"已安装"看技能目录名，**同时检查 canonical 和 aliases**（同一天会上游改名、装机改名都会发生）：

| canonical | 别名也算已装 | 缺失时的降级 |
|---|---|---|
| humanizer-zh | — | 中文 24 类基座（plus 的规则表引用它，不重复收录）；缺则中文侧没有基座，提示安装 |
| humanizer-zh-plus | — | 缺则中文侧只跑 humanizer-zh 基座（少了中文原生套路与场景档） |
| humanizer | — | 英文无主改写，提示安装 |
| stop-slop | — | 无质检门禁，提示安装（写读分离是底线） |
| slop-gauge | — | 可缺：双道门禁退为纯 stop-slop（无数据变化行），提示安装 |
| nuwa-skill | — | 可缺：跳过文风注入，用默认规则 |
| taste-skill | design-taste-frontend | 可缺：UI 任务提示安装或用户自选 |
| de-ai-prompt-enhancer | — | 可缺：跳过源头预防 |
| chatgpt-comparison-detection | — | deferred，暂不安装不路由 |
| human-writing / qu-ai-wei / shuorenhua | — | 可缺：**仅用户点名时**加载（见附录），默认不路由不参与 |

缺失时引导执行本项目安装器（或直接代跑）：

```
Windows 在线:  irm https://raw.githubusercontent.com/Chendestiny/de-ai-skills/main/install.ps1 | iex
Windows 本地:  powershell -ExecutionPolicy Bypass -File .\install.ps1
只看缺什么:    .\install.ps1 -CheckOnly
Unix:          curl -fsSL https://raw.githubusercontent.com/Chendestiny/de-ai-skills/main/install.sh | bash
```

规则：
- `registry.json` 是唯一清单（repo / skill_path / aliases / license / origin），不凭记忆安装。origin=self 的两条（humanizer-zh-plus、slop-gauge）为本账号自研扩展，随主仓节奏更新
- license 为 none 的两个子技能（de-ai-prompt-enhancer、chatgpt-comparison-detection）只允许装时从上游拉取，禁止复制进任何再分发仓库
- status 为 deferred 的条目不安装、不路由，只留占位
- **"在位"以 agent 实际能加载为准，不看目录**：目录里有 SKILL.md 但本会话技能清单里没有它 = frontmatter 不被加载器接受（YAML 解析失败 / name 不是小写 kebab-case / 缺 name 或 description），按缺失处理并提示重装——安装器会把这些情况报成 `[warn]` / `LOAD-RISK`。最常见的坑是描述里写了裸的 `": "`（ASCII 冒号加空格）破坏 YAML，值里的冒号要改用破折号或全角冒号

## 第一步：拿到文章

- 用户粘贴了文本 → 直接用
- 用户给了文件路径 → 用 read 读取；二进制/文档用 read_document
- 用户只说"给XXX文章去AI味"但没给内容 → 只问一个问题把文章要来（路径或粘贴），不要自作主张编内容

## 第二步：路由判定

| 任务 | 加载的子技能（用 skill 工具，按顺序） |
|---|---|
| 中文文章/文案/博客/公众号 | 1) `humanizer-zh`（24 类基座）+ `humanizer-zh-plus`（中文原生增量）——plus 只写 25-33 与场景纪律，基座规则不在它体内，两个都得载；plus 缺则只跑 humanizer-zh 2) `stop-slop`（质检）＋ 文风插槽（见下） |
| 英文文章/prose/docs | 1) `humanizer`（主改写） 2) `stop-slop`（质检）；文风同理 |
| 中英混合文章 | 两边主技能都加载（中文侧含基座+plus），按段落语言分段套用 |
| 网页/落地页/UI"去AI味" | `taste-skill`（本地可能叫 design-taste-frontend，同一个） |
| 还没动笔，要生成初稿 | `de-ai-prompt-enhancer` 先过提示词（源头预防） |
| 代码注释/commit message | `humanizer`（其 Embedded mode：只返回最终文本） |

判定依据是文章主要语言，不是用户提问用的语言。**默认永远走这张表**；替代技能只在用户点名时加载（见附录），不要主动把选项抛给用户。路由里不出现"二选一"。

**场景轴（体裁，与语言路由正交）——决定 metrics 档案与写作侧豁免：**

| 体裁 | metrics 档案 | 写作侧调整 |
|---|---|---|
| 文章/博客/汇报（默认） | generic | 无 |
| 小说/网文对话 | novel | 对话引号内破折号与感叹号豁免；对话语气不得清空 |
| 带货/营销文案 | ecommerce | 广告法极限词重罚替换；宣传腔不豁免 |

**文风插槽（作者样本的通用约定，不绑定任何具体技能名）**——按优先级取第一个命中的：

1. 环境变量 `DEAI_STYLE_SKILL` 点名的技能：用户自己蒸馏或自写的个人文风技能，装在任意技能目录
2. 提示词点名"用我的文风 / 按我的风格写"：从已装技能的 description 匹配个人文风类技能
3. 用户给了旧文样本：`nuwa-skill` 现场蒸馏成文风档案
4. 都没有：无样本，走默认规则

统一入口永远是【去AI味】触发词，文风插槽只是可选修饰。

## 第三步：组合流水线

0. **源头（可选，动笔前）**：提示词先过 de-ai-prompt-enhancer；同时要求用户喂真实素材（数字、案例、出处）。空心稿靠后端工序救不回来
1. **标记**：通读原文，按主技能的模式清单逐项标出 AI 痕迹（不急着逐句改）。检测类子技能（如未来就位的 chatgpt-comparison-detection）只做定位参考，不当判据
2. **一次重写**：主技能按处理流程整段重写，围绕段落主旨重述，而不是对标记过的短语逐个打补丁。文风插槽若命中（见第二步），作为"作者样本"注入本次重写——规则与文风同一刀，避免两个改写器串行互相拆台。**改完自查是否被改成了另一种"舞台腔"**：把普通句子改成戏剧化短句、加一堆碎句、硬造抖机灵结尾，都是过度矫形，出现就改回
3. **质检门禁（双道）**：先跑机械量化，读数据变化行（AI词密度/标点/句长CV/总分）。脚本按安装目录的**绝对路径**调用——`~` 在 Windows/PowerShell 下不展开，写成 `~/...` 会让 python 报 "can't open file"：
   - PowerShell：`python "$env:USERPROFILE\.agents\skills\slop-gauge\scripts\slop_gauge.py" --diff 原文.md 改后.md --profile generic`
   - bash/zsh：`python ~/.agents/skills/slop-gauge/scripts/slop_gauge.py --diff 原文.md 改后.md --profile generic`
   - 子技能装在别处（`~/.dsh/skills/...` 或 `-Source` 指定目录）时以实际路径为准；先 `--help` 确认脚本跑得通

   机械得分 <55 或 stop-slop 五维 <35/50 → 打回第 2 步重改。metrics 缺失（无 python 环境等）时降级为纯 stop-slop 门禁并在交付中提示。双方均过 → 交付。检测器（朱雀等）如用户坚持使用，结果只写进"残余风险"，永不进本步

   **机械分高 ≠ 不用改**：三篇已过人工精修的技术稿实测 82/88/91（AI 词 0、破折号 0、三段式 0），说明 slop-gauge 只测硬指标；此时要找的是**内容层的套话**（"说白了""值得学的是""这一刀反而"这类转述腔），它们不入词表，靠主技能模式表人工过一遍。**打分读数里 `exclaim` 含 Markdown 图片语法的 `!`**（`![封面]` 每张图算一个感叹号），不是正文感叹号，别照着扣分去改正文

   **小改动很多时候比大改写更值钱**：一篇已精修、机械分 80+ 的稿子，做**定点小改**（删一处转述腔、拆一个比喻句、把一个夸张评价换成事实）收益最高、风险最低；整段重写反而容易把已经对的句子改坏。判断标准：只改"读起来不像人写的"那几句，其余原样不动，改完逐句对照原文确认事实没动

   **两道门禁的语言边界**：slop-gauge 的词表与标点/结构正则都是中文口径，英文段它测不出来（实测一篇满是 `—`、`industry experts believe`、`not only…but also` 的英文稿拿 98/100）。所以英文或中英混排的英文段落，机械分只做参考，门禁由 stop-slop 单独承担，交付时注明"英文侧仅 LLM 评分"。
   **ecommerce 档的合规点别写进正文**：极限词在"改写后全文"里出现多少次，量表就照数多少次（实测在正文里复述"根治/国家级/纯天然"来指出违规，机械分被压到 40 直接打回）。违规项与替换依据写进"修改点摘要"，正文只留合规写法。
4. **交付**：按下面格式输出

## 冲突裁决（子技能规则打架时按此顺序）

1. **事实红线最高**：不得新增或丢失任何事实、数字、日期、引文、出处。缺细节就问用户或用更简单的句子，不许编
2. **作者样本优先**：文风插槽命中的个人风格技能（环境变量点名 / 提示词点名 / nuwa 现蒸）、或用户直接提供的过往文章样本，其习惯（句长、用词、连词、破折号频率、口语动词、感叹号取舍）覆盖 stop-slop 的绝对禁令
3. **无样本时**：英文默认清除 em/en dash；中文清除破折号滥用
4. **stop-slop 只做质检**：其 Core Rules 与主技能冲突时，以主技能为准；Quick Checks 和评分表永远执行
5. **个性注入看场合**：博客/随笔/观点文注入个性；技术文档/法律/参考类保持中性
6. **替代改写技能不并行**：human-writing / qu-ai-wei / shuorenhua 是换路线时的整体替代（一次只用一个），不得与 humanizer-zh-plus 串行叠加
7. **直接引语原样照抄**：引号/书名号内的原文、专有名词与正在被讨论的短语一字不动，任何模式匹配都不进引语内部

## 附录：点名替代技能（默认不启用）

默认路径永远走第二步主路由。下列三个只在**用户点名**（"用 qu-ai-wei 改" / "用说人话" / "用 human-writing 写"）时加载，作为该次改写的整体替代，**一次只用一个，不与人主刀串行**。默认不主动推荐、不在路由里二选一展示。

| 技能 | 用户点名时的用法 |
|---|---|
| `qu-ai-wei` | 结构级重组，带优先级树（不发明事实 > 真人停手 > 语体降级保护 > 过度消毒反制）；用户嫌主刀只改字词、要动结构时 |
| `shuorenhua` | 场景×强度分级（chat/status/docs/public-writing），技术文档更保守；用户要更克制、不越界的改法时 |
| `human-writing` | 创作向活人感写作（先清点材料再写），不是改稿主刀；用户要"从头写"而非改稿时 |

## 输出格式

**输出模式（按用户话术选，默认"给全文"）**：

| 用户说 | 交付什么 |
|---|---|
| 默认 / "直接改好给我" | 重写后全文（改文件时改动清单 + 落盘路径）+ 本表其余项 |
| "给我看改了什么" / 只要差异 | 只给改动对照（前→后），不重贴全文 |
| "只看问题别改" / "审一下" | 只标问题与原因，不动文件、不产出改写稿 |

1. **重写后全文**（改文件时为改动清单 + 落盘路径）
2. **修改点摘要**：按模式归类，一行一条（如：删"此外"×3（AI高频词）；三段式改两项×2）
3. **评分与数据**：stop-slop 五维各 /10 + 总分 /50；metrics 数据变化行（破折号 a→b、句长CV a→b、AI词密度 a→b、机械总分 a→b；metrics 不可用时注明"仅 LLM 评分"）
4. **残余风险（可选）**：无法核实的事实、需要用户补充的信息

## 不该触发本技能的情况

- 用户让你"写一篇文章"（全新创作）且没提"去AI味"也没提"用我的文风"：可借鉴子技能原则，但那是写作任务，不走本流水线；带了任一关键词，就走第 0 步源头流水线（提示词预防 + 文风插槽 + 素材前置）
- 输入是代码/配置：只有注释和 commit message 适用，且只用 `humanizer`
