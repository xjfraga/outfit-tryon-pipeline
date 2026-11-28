# GitHub 同类开源项目对照与选型参考

> 结论先行：目前找到的是**模型和部分 ComfyUI 推理链**（含个别把试穿与动画串起来的个人工作流，如 CatVTON + Wan 的 `try_on_and_animate`，属概念验证、作者自承动画阶段会破坏身份保持）；**尚未找到覆盖交互确认、身份质检与归档的通用 Agent Skill**——这正是本流水线的位置。
>
> 本流水线的价值在**流程编排、锁脸约束、质检与降级方案**；底层引擎可按下表替换成任一开源模型或商业平台。star 数与许可为检索时快照，落地前以各仓库主页为准。
>
> 核对日期：2026-11-25。

## 一、图像虚拟试穿（VTON）

负责「人物 + 服装图 → 上身图」这一环，可替换本流程步骤 4 的图生图引擎。

| 项目 | 仓库 | 定位 / 特点 | 许可（注意商用） | 备注 |
|---|---|---|---|---|
| IDM-VTON | [`yisol/IDM-VTON`](https://github.com/yisol/IDM-VTON) | ECCV 2024，野外场景真实试穿，纹理细节较好；约 5.2k★ | CC BY-NC-SA 4.0（非商用） | 社区 ComfyUI 节点；显存需求偏高 |
| CatVTON | [`zhengchong/CatVTON`](https://github.com/Zheng-Chong/CatVTON) | ICLR 2025，人物与服装图并排送入单网络，轻量（约 8GB 显存可跑）；约 1.9k★ | CC BY-NC-SA 4.0（非商用） | 官方 ComfyUI 工作流；CatV2TON 增加视频试穿 |
| OOTDiffusion | 见 awesome 清单收录 | AAAI 2025，双 UNet 思路，基于 SD1.5；约 6.6k★ | 非商用 | 偏上装，下装支持有限 |
| Leffa | [`franciszzj/Leffa`](https://github.com/franciszzj/Leffa) | CVPR 2025，专用人-衣试穿，logo / 细纹理对齐，支持姿态迁移；MIT 代码 | 代码 MIT，权重商用前核对 HF 卡片 | 本地推理栈成熟 |
| OutfitAnyone in the Wild | `selfitcamera/Outfit-Anyone-in-the-Wild` | 街拍场景试穿，平衡人脸 ID 保留与服装细节 | 以仓库为准 | 复杂背景 / 姿态 |
| Visual-Persona | `cvlab-kaist/Visual-Persona` | CVPR 2025 全身定制基础模型，保脸 / 服装 / 体型 / 配饰，含文本引导试穿 | 以仓库为准 | 还支持姿态引导、多场景同身份 |
| CtrlVTON | `nxnai/CtrlVTON` | 分割掩码做像素级可控换装，支持多衣组合 / 局部换衣 | 以仓库为准 | 适合精细控制衣服位置与叠穿 |
| RefTon | `360CVGroup/RefTon` | FLUX 系 person-to-person 试穿，无需人体解析 / 扭曲掩码 | 以仓库为准 | 可借助多件上身参考图对齐面料 |
| FASHN VTON 1.5 | [`fashn-AI/fashn-vton-1.5`](https://github.com/fashn-AI/fashn-vton-1.5) | 无掩码像素空间试穿，偏电商场景，含开发者 API；约 8GB 显存可跑 | **Apache-2.0（可商用）**——开源试穿模型里少数能商用的 | 服装、鞋、眼镜多品类 |
| DreamFit | 见论文 / 项目收录 | 字节 + 清华，轻量 LoRA 服装编码器，提示词 + 特征融合提升一致性 | 以仓库为准 | 支持姿势控制与多件服装组合 |

## 二、视频试穿 / 动作迁移

负责「人物 + 服装 + 参考舞蹈视频 → 试穿舞蹈视频」这一环，可替换本流程步骤 8 的 R2V 引擎。

| 项目 | 仓库 / 出处 | 定位 / 特点 | 备注 |
|---|---|---|---|---|
| Dress&Dance | 项目页 `immortalco.github.io/DressAndDance` | 单张用户图 + 服装图 + 参考动作视频 → 5 秒 24fps 试穿舞蹈视频，保留包 / 鞋，运动与服装保真；与本流程「穿新衣跳舞」最贴近 | 论文 / 演示站，代码与权重发布情况以主页为准 |
| Wan2.2-Animate-14B | `Wan-Video/Wan2.2` | 动作捕捉（Animation：参考视频动作表情驱动静态图）与角色替换（Replacement：换掉参考视频主角）两种模式，开源权重 | 复刻舞蹈 / 表演动作可优先评估 |
| SwiftTry | `VinAIResearch/swift-try` | 视频虚拟试穿，时序注意力提升帧间一致性，ShiftCaching 降算力 | 长视频分段一致性参考 |
| MagicDance / MagicPose | `Boese0601/MagicDance` | 姿态与表情迁移，扩散模型保身份；可作为 SD 插件 | 偏姿态骨架驱动 |
| CatV2TON | [`zheng-chong/catv2ton`](https://github.com/zheng-chong/catv2ton) | CatVTON 作者新作（CVPR 2025 Workshop）：单个 DiT 模型同时做图片 + 视频试穿，时序拼接输入；长视频用重叠片段推理 + AdaCN 归一化保帧间一致性 | 非商用（随 CatVTON 生态）；本流程「路线 B（视频试穿）」的首选候选 |
| MagicTryOn | [`vivoCameraResearch/Magic-TryOn`](https://github.com/vivoCameraResearch/Magic-TryOn) | vivo 出品，基于大型视频扩散 Transformer 的视频试穿框架；约 622★ | 非商用；路线 B 候选 |
| ViViD | [`alibaba-yuanjing-aigclab/ViViD`](https://github.com/alibaba-yuanjing-aigclab/ViViD) | 阿里出品的视频虚拟试穿扩散模型；约 570★ | 以仓库为准；路线 B 候选 |

## 三、整合工作流与框架（和本流水线形态最接近）

| 项目 | 仓库 | 定位 / 特点 | 对本流程的借鉴 |
|---|---|---|---|
| Fashion Try On and Animate | [`ArifAhmed1995/try_on_and_animate`](https://github.com/ArifAhmed1995/try_on_and_animate) | 个人 ComfyUI 工作流：CatVTON 换装 → Wan 2.1 Control 姿态驱动动画，Florence2 + SAM 自动识别抠服装；驱动视频可用 Wan T2V 生成。作者自述为概念验证、不可直接产品化，并明确指出动画阶段会破坏换装阶段的身份保持 | ① 服装自动提取前处理（已吸收进 SKILL.md 步骤 2）；② 反面教材：两段串联无质检关卡 = 本流程身份锚点铁律要解决的问题 |
| OpenTryOn | [`tryonlabs/opentryon`](https://github.com/tryonlabs/opentryon) | 适配器框架：几十个试穿模型（本地 Leffa / CatVTON / FASHN 等）与视频模型（Wan / Kling 等）统一成 CLI + MCP 接口，模型可插拔、参数分层 | 引擎槽位化思路：本流程每步只定义「能力槽位 + 候选 + 降级顺序」，换引擎不换流程（见 README「工具能力映射」） |

## 四、汇总清单（想继续挖先看这里）

- [`minar09/awesome-virtual-try-on`](https://github.com/minar09/awesome-virtual-try-on) — VTON 论文、代码、数据集、工作流精选清单，含图像 / 视频 / 3D 分类。
- [`Zheng-Chong/Awesome-Try-On-Models`](https://github.com/Zheng-Chong/Awesome-Try-On-Models) — 2023 年后试穿模型资源汇总，覆盖图像、视频、3D。
- GitHub Topic 检索：`virtual-try-on`、`virtual-tryon`、`try-on`、`animate`、`pose-transfer`。

## 五、选型注意

1. **许可先看商用条款**：IDM-VTON、CatVTON、OOTDiffusion、MagicTryOn 等多为 CC BY-NC-SA 4.0 等非商用许可；做电商 / 商用前必须单独核对权重许可，或换 FASHN VTON 1.5（Apache-2.0）这类可商用模型。
2. **锁脸能力是短板**：多数 VTON 模型强在服装贴合，弱在面部 ID 保持；落地时建议叠加专用身份保持方案（InstantID / IP-Adapter / 面部参考编码器），与本流程「原始基准照锚定锁脸」思路一致。
3. **本地显存门槛**：CatVTON 约 8GB 可跑；IDM-VTON 等建议 16GB 以上；视频动作迁移模型显存需求更高，先看仓库 README 的 VRAM 说明。
4. **人物内容合规优先**：任何开源模型落地到人物换装内容，都要遵守本流程 pitfalls.md 的着装完整、正向描述、肖像授权与边界要求。
5. **不要直接搬运参考视频成片**：开源模型只用于动作 / 姿势参考，成片人物与服装为原创，避免版权问题。
6. **有真人视频先想路线 B**：手里有本人实拍视频时，视频试穿（CatV2TON / MagicTryOn / ViViD）直接给真人换装，脸来自原视频，比「静态图再动画」稳；见 SKILL.md 步骤 8.3 的启用条件。
7. **长视频分段衔接**：走本地路线做较长视频时，参考 CatV2TON 的重叠片段推理——相邻片段留重叠帧做衔接引导，比硬切分段的跳变小。

## 六、工具能力速查（选锁脸路线先看这张）

工具能接收几张图、能不能吃参考视频，直接决定身份锚点怎么执行（多参考直传原图 / 单输入用定稿图 + 原图质检）。「待核对」项落地前以仓库 README 为准；云端平台（即梦 / 可灵等）的输入能力以平台界面为准。

| 工具 | 输入 | 支持参考视频 | 输出 | 显存（约） | 代码 / 权重许可 |
|---|---|---|---|---|---|
| CatVTON | 人物图 + 服装图（掩码可自动生成） | 否 | 试穿图 | ~8GB | CC BY-NC-SA 4.0（非商用） |
| CatV2TON | 人物图或人物视频 + 服装图 | 是（人物视频即输入） | 试穿图 / 试穿视频 | 待核对 | 非商用 |
| Leffa | 人物图 + 服装图 | 否 | 试穿图 | 待核对 | 代码 MIT；权重商用前核对 HF 卡片 |
| FASHN VTON 1.5 | 人物图 + 服装图（支持平铺服装输入） | 否 | 试穿图 | ~8GB | Apache-2.0（可商用） |
| IDM-VTON | 人物图 + 服装图 | 否 | 试穿图 | 建议 16GB 以上 | CC BY-NC-SA 4.0（非商用） |
| MagicTryOn | 人物视频 + 服装图 | 是 | 试穿视频 | 待核对 | 非商用 |
| Wan2.2-Animate | 静态图 + 参考视频（动作驱动 / 角色替换） | 是 | 动作视频 | 较高，待核对 | 以仓库为准 |

注：FASHN VTON 1.5 是否更适合本流程的锁脸目标，需用实际素材试跑确认后再定候选优先级，不凭 README 下结论。
