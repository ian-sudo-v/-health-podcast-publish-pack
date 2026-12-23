# Video Podcast Generation（v1.7.1）

**通用视频播客**「一键发布」流水线 **单技能包**，不限主题。用户只给一个主题或成稿（可附参考音频、封面偏好、平台），按固定顺序产出**四件必选产物**：

1. **音频**：单人中文播客，**默认使用内置参考音色库（A2A）：1 条通用默认沉稳男声 + 6 条分类型约 30 秒参考人声（知识/观点/故事/清单/解说/访谈女声），均内嵌 `assets/` 并附固定 URL，按内容类型或用户要求选用，用户无需每次提供音频**；用户当轮上传音频时覆盖，音色库无匹配或明确要求纯描述时才走 T2A。交付 WAV + 192k MP3。
2. **四点发布物料 MD**：播客标题、简短总结、正文要点、播客封面提示词（含小红书标题与标签加分项）。
3. **封面图片（均带标题文字，交付两张）**：3:4 竖版 + 16:9 抖音横版；两版文案逐字一致，构图各自重新生成（不拉伸、不裁切 3:4）。**无字底图只作中间稿，不交付。**
4. **竖版 MP4（每期必做、必交付）**：本地 ffmpeg 把 3:4 带字封面与音频合成 1080×1440 视频，零成本。

适用：知识科普、观点评论、故事叙事、清单盘点、教程干货、好书/影视/产品解说、访谈转述等任意主题。健康、金融、法律、时政、未成年人等敏感主题自动启用对应审慎口径，但健康内容不是本技能的默认定位。

## 触发说法

- “做成一期播客：<主题>，完整版”
- “生成音频、四个点 MD、封面图片、视频，全部产出”
- “直接发布 / 三件套 / 发布包”
- “把竖版封面和播客合成 mp4”

## 执行顺序

1. 判定内容类型 + 按需事实核查 + 通用结构脚本 + 纯净口播稿
2. 生成音频（默认 A2A；单次 prompt 约 600 字上限，按 500–650 字分 3–4 段生成）
3. **音频母带（干净版）**：逐段降噪 + 淡入淡出 + 段间静音 + 整期 `volume`/`alimiter` + 192k MP3
4. 按 `references/publish-md-template.md` 写四点 MD
5. 按 `references/cover-playbook.md` 选风格并各出一张：3:4 底图→带字、16:9 底图→带字；只交付两张带字成图
6. **按 `references/mp4-and-qc.md` 合成竖版 MP4（必做）**
7. **交付前质检**：音频无爆音毛刺、四件产物与目录一致、MP4 可播放且时长匹配、交付工具真实返回成功
8. 汇总交付：音频（WAV+MP3）、MD、两张带字封面、竖版 MP4

## v1.7.1 变更

- **新增分类型内置参考音色库**：在通用默认沉稳男声之外，为知识科普、观点评论、故事叙事、清单盘点、好书/影视/产品解说、访谈转述 6 类播客各内置 1 条约 30 秒干净人声参考（`assets/ref-*.wav`，附固定 CDN URL 与 `assets/README.md`），A2A 可按内容类型或用户指定声线直接选用；`SKILL.md`、`references/a2a-mode.md`、`references/prompt-templates.md` 同步更新选声与兜底规则。
- 四件必选产物、MP4 必做、母带质检与成本约束不变。

## v1.7.0 变更

- **定位泛化**：由「健康科普专用」改为**通用视频播客技能**（任意主题）。脚本结构改为通用四段骨架 + 多内容类型变体；MD 模板与封面风格去除健康/医疗写死设定，改为按主题选风格；合规改为「通用事实核查 + 敏感领域条件分支」。
- 四件必选产物、MP4 必做、音频母带与质检、双比例封面工艺、成本约束等通用能力保持不变。

## 文件清单

- `SKILL.md`：触发条件、内置参考音色库、完整执行顺序、质检要求、成本与合规约束。
- `assets/male-voice-reference.wav`：通用默认参考音色（29.08 秒，5,151,208 字节，单人男声）。
- `assets/ref-*.wav`：6 条分类型约 30 秒参考人声（知识/观点/故事/清单/解说/访谈女声）。
- `assets/README.md`：音色库清单、固定 URL、选用与失效重传说明。
- `references/script-structure.md`：通用脚本骨架、多类型变体、口播净化与事实/敏感领域口径。
- `references/a2a-mode.md`：参考音频锁定音色的调用规则与顺序映射。
- `references/prompt-templates.md`：T2A/A2A 提示词模板、默认男声与可换声线词库、口播净化清单。
- `references/publish-md-template.md`：四点 MD 文档完整模板（封面提示词含 3:4 与 16:9 两套、多风格可选）。
- `references/cover-playbook.md`：3:4 竖版 + 16:9 抖音横版封面打法与风格库。
- `references/mp4-and-qc.md`：音频母带、MP4 合成、交付前质检的可执行命令与验收阈值。

## 内置音色 URL

通用默认男声：主用 `https://aka.doubaocdn.com/s/7Nu04hUlYX`，备用 `https://aka.doubaocdn.com/s/8hKGio9SkQ`。

分类型参考（均约 30 秒，完整清单与字节数见 `assets/README.md`）：

| 类型 | URL |
|---|---|
| 知识科普 / 干货 | `https://aka.doubaocdn.com/s/W20oy0tfoV` |
| 观点评论 | `https://aka.doubaocdn.com/s/ZaRJU0CKQv` |
| 故事叙事 / 情感 | `https://aka.doubaocdn.com/s/48yonfV6XZ` |
| 清单盘点 | `https://aka.doubaocdn.com/s/uaShB8Cw1s` |
| 好书/影视/产品解说 | `https://aka.doubaocdn.com/s/WJBfbUbZf7` |
| 访谈转述 / 女声 | `https://aka.doubaocdn.com/s/dNjY2GAiv1` |

注意：该 CDN 短链不支持 HEAD（HEAD 返回 404 属正常），须用 GET 实测；返回 `200` 且字节数与 `assets/README.md` 一致即有效。失效时用 `FileBatchUpload` 重传对应 `assets/<文件>.wav` 换新链并回填文档。

## 安装与上传 GitHub

- **本地安装（豆包技能）**：把整个 `video-podcast-generation/` 目录复制到用户技能目录 `.user_skills/`（即 `~/.doubao/agent_mode/workspace/.user_skills/`），新会话即可被识别；目录内需保留 `SKILL.md`、`README.md`、`assets/`、`references/`。
- **上传 GitHub**：本目录即为一个完整技能包，可直接作为仓库根目录，或作为仓库下的 `video-podcast-generation/` 子目录上传。网页端可直接拖拽文件夹/zip；命令行：`git init && git add . && git commit -m "video-podcast-generation v1.7.1" && git remote add origin <你的仓库地址> && git push -u origin main`。上传前确认不含 `seg/`、`__pycache__/`、临时音频或 `.tmp-*` 文件。
- **跨环境使用音色**：A2A 只接受可访问 URL；若 CDN 链接失效，按 `assets/README.md` 用 `FileBatchUpload` 重传包内 wav 取新链。

## 依赖技能

- `doubao-simple-image`（平台内置）：封面文生图与图生图加字、尺寸与交付规范。
- 音频生成仅使用平台内置 `text_to_audio_plus` / `audio_to_audio_plus`，无外部音频技能依赖。

## 成本入口约束

只使用豆包 Agent 内置音频工具（`text_to_audio_plus` / `audio_to_audio_plus`）与**本地 ffmpeg**，**不走即梦积分 TTS，不接火山引擎付费 API，不用付费转码/云剪辑**。内置工具不经过即梦积分账户；是否占用豆包免费额度/会员权益以账号实际提示为准，不承诺“永久免费”。若提示额度不足或需会员，如实反馈并停止，不引导付费。

## 合规

通用内容需核实事实与来源、区分事实与观点、不做绝对化承诺；健康/金融/法律/时政/未成年人等敏感主题启用对应审慎口径（健康类不替代诊疗、金融类不承诺收益、法律类不替代正式意见等）；不承诺永久免费或 100% 同一音色。
