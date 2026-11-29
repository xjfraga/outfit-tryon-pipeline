# outfit-tryon-pipeline — AI Outfit Try-On & Dance Video Pipeline (Agent Skill)

![demo](demo.png)

> **Send one portrait photo → get a locked-identity try-on image. Send a clothing photo → get a clean product shot. Pick a trending beat → get a finished outfit dance video.**
> Identity is anchored on the *original photo* at every single step — never on a generated image. That one rule is why the faces don't drift.

An agent skill (plain Markdown, agent-agnostic) that walks any AI agent through a guided, confirm-each-step workflow:

- **Portrait in** → photoreal 3-view character sheet (front / side / back + expression close-ups) as a pose aid
- **Clothing photo in** → clean e-commerce flat-lay product shot, then a face-locked try-on render
- **Video** → the agent finds trending Douyin beat-sync references (last 30 days, top-liked), you pick one, it generates the outfit video from the approved try-on still
- **Hard rule**: face, head, hairstyle and body features are preserved natively — only clothes and scene change. No makeup filters, no skin smoothing, no age shifting
- **Quality gates**: every output is compared side-by-side against the *original photo* before it can be used downstream; video frames are checked against the original photo too, not just the first frame

Works with Codex, Claude, DeepSeek-class agents, WorkBuddy — anything that can read Markdown instructions and call image/video tools. Full documentation in Chinese below.

---

> An agent skill that turns one portrait photo + clothing photos into locked-identity try-on images and beat-synced outfit videos, with the original photo as the only identity anchor at every step.

给 Agent 用的引导式 Skill：**用户只管发图和看图确认，提示词、流程、质检全由 Agent 按本流水线执行。**

- **发一张人物照片** → 生成真人写实三视图角色卡（正面 / 侧面 / 背面全身 + 表情头像，仅作姿态辅助稿）；
- **发一张衣服照片** → 先提取成干净的电商平铺白底商品图，确认款式无误后给角色锁脸换装；
- **想出片** → Agent 按写死的口径（抖音、近 30 天、点赞靠前）找热门卡点视频给用户挑，再以定稿上身图为首帧生成换装卡点视频。

**人群不限**：本人、家人或其他模特均可。核心红线：**全程原生保留人物面部、头部、发型、体态特征，只换衣服与场景**——不加妆、不磨皮、不改年龄感。

本 Skill 不绑定任何特定 Agent 或平台：流程、约束、提示词模板与质检标准对 Codex、DeepSeek 类、WorkBuddy 及任何能读 Markdown 指令的 Agent 通用；底层生图 / 视频引擎按各端可用能力替换（见「工具路线」）。

## 身份锚点铁律（本流水线的灵魂）

> **原始基准照是唯一的身份源，任何生成图都不得替代它充当身份参考；质检对照物也永远是原始基准照。**

- 工具支持多参考 / 身份参考时：**每一步都直接传入原始基准照**，生成图（角色卡、上身初版）只作过程稿，不作身份输入；
- 工具只接受单张首帧 / 底图时：用**已经用户确认、且与基准照并排比对通过**的上身定稿图作输入，定稿图一比对走形立即作废回退；
- 视频成片质检抽帧必须与**原始基准照**并排比对，而不是只对首帧——首帧本身错了，只对首帧会整批放行错脸。

为什么这么死守：实测中以 AI 生成的换装图为种子出的跳舞视频，脸与本人完全不符、整批否决；改用真实照片全程锚定后一次通过。漂移会被逐级放大，没有原图质检兜底，风险不可控。

## 工作流（一步一确认）

开工前先分流：按交付目标（单张试穿图 / 商品图集 / 换装视频 / 批量套图）只走需要的步骤，不默认全套。批量任务先建项目清单（manifest），一套服装一行。

| 步骤 | 做什么 | 产物 |
|---|---|---|
| 1 | 收集人物照片（正面近景 + 全身，多角度更好） | 人物基准照 |
| 2 | 收集服装图片 / 链接；模特图、先用 Florence2 + SAM 类能力自动抠出单品 | 服装参考 |
| 3 | 生成角色卡（可选，可跳过） | 三视图 + 表情头像（辅助稿） |
| 4 | 生成服装平铺白底图，**用户确认商品图** | 电商平铺图 |
| 5 | 生成上身试穿图：图一基准照供脸、图二服装图供衣，提示词逐图声明职责 | 锁脸上身图 |
| 6 | 背景定稿 / 局部修图（去误加的配饰等） | 定稿图 |
| 7 | 抠像（按需，专用抠像工具） | 透明底 PNG |
| 8 | 换装卡点视频：先问参考来源（用户给 / Agent 搜抖音热门），**先报参数、用户确认才生成**；成片抽帧对原图质检 | 卡点视频 |

每一步出图先交用户确认，通过再进下一步；任何一步脸部走形，回退基准照重做，不交付变脸稿。直出不了就降级：产出可直接复制的完整提示词 + 外部平台分步指南（见 `references/jimeng-guide.md`），不反复重试烧额度。

## 输入要求

- **人物基准照**：同一人，至少 1 张正面清晰近景 + 1 张全身照；面部清晰、五官可辨。
- **服装参考**：只取款式、颜色、搭配、配饰，**不取脸**；别人的穿搭照要标注为穿搭参考，不能当人物基准。
- **服装图清晰度门槛**：以关键细节（领型、口袋、印花、配饰、面料纹理）是否可辨为准。**宽度低于 800px 是强预警信号**（商品长图被聊天软件压缩成缩略图很常见）——细节不可辨、整图马赛克才判定不可用，请补单张商品原图或链接。实测参考：107px 宽的商品长图细节全糊，完全不可用。

## 工具路线

流程只认「能力」，不认具体工具名，各端按可用引擎实现对应槽位。

**集成工作流（云端 / 平台能力）**：多参考图生图（角色卡、锁脸上身、背景替换）、局部重绘（去配饰）、专用抠像、图生视频 I2V、无参考时用参考视频动作迁移 R2V。各能力槽位的常见实现：

| 通用能力 | 用途 | 常见实现（任选其一） |
|---|---|---|
| 文生图（T2I） | 服装平铺白底图 | Stable Diffusion / FLUX / 即梦 / Midjourney |
| 多参考图生图 / 图生图 | 角色卡、锁脸上身、背景替换 | FLUX Kontext、IP-Adapter / InstantID、CatVTON / Leffa / IDM-VTON、ComfyUI 图生图 |
| 局部修图（Inpainting） | 去除误加的配饰 / 图案 | SD Inpaint、FLUX Fill、各类局部重绘 |
| 抠像 | 透明底人物素材 | RMBG / BiRefNet / RemBG |
| 图生视频（I2V） | 无参考视频时出片 | 可灵 / 即梦 / Runway / Wan2.2 / Seedance |
| 参考视频动作迁移（R2V） | 复刻参考视频动作 | Wan2.2-Animate、Dress&Dance、MagicDance |

**路线 B（开源视频试穿，有本人真实视频时优先评估）**：真实视频 + 服装参考 → 直接给视频里的人换装，脸和动作都来自真实视频，从根上绕开「静态图再动画」的走样链。

| 模型 | 用途 | 许可 |
|---|---|---|
| CatVTON / CatV2TON | 图像试穿 / 图 + 视频试穿（约 8GB 显存可跑） | CC BY-NC-SA 4.0，**非商用** |
| MagicTryOn | 视频试穿（大型视频扩散 Transformer） | **非商用** |
| ViViD | 视频虚拟试穿 | 以仓库为准 |
| FASHN VTON 1.5 | 无掩码像素空间试穿，偏电商（约 8GB 显存） | **Apache-2.0，可商用** |

许可细节、显存门槛与更多候选（IDM-VTON、Leffa、Wan2.2-Animate 等）见 `references/open-source-map.md` 的对照表与工具能力速查表。路线 B 启用前先小样试一条、对原始基准照质检通过后再正式用。

## 与同类方案的区别

GitHub 上已有把 CatVTON 与 Wan 串起来的试穿视频工作流，但多为概念验证，且作者自承动画阶段会破坏试穿阶段保持住的身份。本流水线的差异不在底层模型（引擎可替换），而在**流程纪律**：

1. **身份锚定原图、每一步都锚**：原始照片是唯一身份源，多参考工具每步直传原图，质检也只认原图——不是"第一步锁住后面就不管了"；
2. **逐件清单（per-garment manifest）**：批量任务每套服装登记参考图、工具与参数、提示词版本、审核状态、失败原因、成品路径，中断后读清单续做，不靠记忆；
3. **先报价、确认了才动手**：视频生成前先展示模型、时长、比例、条数等参数（涉及付费额度时先报数），经用户明确同意才生成；每个关键节点一步一确认，不一次铺完全套；
4. **输入门槛与回退机制**：服装图分辨率 / 细节门槛、走形即回退基准照、直出失败降级为提示词 + 操作指南，都是同类开源工作流普遍没有的。

## 如何使用

- **Codex / 类代码 Agent**：`SKILL.md` 带 YAML frontmatter（`name` / `description`），把本目录整体放进 skills 目录即可被自动发现；或单文件模式直接附 `SKILL.md` 全文，需要模板时再引用 `references/`。
- **对话型 Agent**：把 `SKILL.md` 作为系统 / 项目指令，`references/` 作为可检索上下文一并提供。这类 Agent 不自带生图工具时，流程会自动走降级路线，产出提示词 + 操作步骤。
- 开新任务先读 `SKILL.md`，按步骤取用 `references/prompts.md` 的模板（占位符 `<...>` 按实际任务替换）。

## 文件索引

- `SKILL.md` — 主流程、交互原则、身份锚点铁律、硬约束与合规边界，**开工先读**。
- `references/prompts.md` — Agent 内部提示词模板（角色卡 / 平铺 / 上身 / 背景 / 去配饰 / 视频）。
- `references/pitfalls.md` — 工具限制、一致性要点、合规描述与拒绝处理、成片质检。
- `references/open-source-map.md` — 开源模型 / 项目对照、选型注意、工具能力速查表。
- `references/manifest-template.md` — 批量任务项目清单模板。
- `references/jimeng-guide.md` — 直出不可用时的外部平台自助方案（即梦为示例，可替换）。
- `优化说明.md` — 本 Skill 三轮迭代的设计记录（身份锚点铁律是怎么来的）。
- `CHANGELOG.md` — 版本变更记录。

## 合规边界

使用本人照片，或已获得肖像权人授权；涉及未成年人须由监护人同意。着装完整得体、正向描述；不生成暴露、不当、成人化内容。参考视频仅用于动作学习，不直接搬运他人成片商用。

## License

MIT © koxka
