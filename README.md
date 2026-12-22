# health-podcast-publish-pack

健康科普播客「一键发布三件套」流水线 Skill。

## 用途

用户只给一个主题（可附参考音频、封面偏好、平台），按固定顺序产出可直接发布的三个产物：

1. **音频**：单人中文播客，**默认使用内置固定参考音色（A2A，参考音频已内嵌 `assets/male-voice-reference.wav` 并附固定 URL），用户无需每次提供音频**；用户当轮上传音频则用其音频，明确要求纯描述时才走 T2A。交付 WAV + MP3。
2. **四点发布物料 MD**：播客标题、简短总结、正文要点、播客封面提示词（含小红书标题与标签加分项）。
3. **封面图片**：短视频平台 3:4 带字封面（先无字底图，再图生图加字）。

## 触发说法

- “做成一期播客：<主题>，完整版”
- “生成音频、四个点 MD、封面图片，三个产出物”
- “直接发布 / 三件套 / 发布包”

## 执行顺序

1. 选题核查 + 固定结构脚本 + 纯净口播稿
2. 生成音频（默认 A2A 用内置参考音色 URL；用户另给音频则用其音频；明确要求纯描述才 T2A）→ 下载转码 → present_files
3. 按 `references/publish-md-template.md` 写四点 MD
4. 按 `references/cover-playbook.md` 生成 3:4 无字底图 + 带字封面
5. 汇总交付音频 / MD / 封面，必要时打包 zip

## 成本入口约束

只使用豆包 Agent 内置音频工具（`text_to_audio_plus` / `audio_to_audio_plus`），**不走即梦积分 TTS，不接火山引擎付费 API**。内置工具不经过即梦积分账户；是否占用豆包免费额度/会员权益以账号实际提示为准，不承诺“永久免费”。若提示额度不足或需会员，如实反馈并停止，不引导付费。

## 文件清单

- `SKILL.md`：触发条件、内置参考音色、三件套执行顺序、成本约束。
- `assets/male-voice-reference.wav`：内嵌的默认参考音色（29.08 秒，5,151,208 字节，单人男声）。
- `references/publish-md-template.md`：四点发布物料 MD 模板。
- `references/cover-playbook.md`：3:4 无字底图 + 带字封面打法。

## 内置音色 URL

- 主用：`https://aka.doubaocdn.com/s/7Nu04hUlYX`
- 备用：`https://aka.doubaocdn.com/s/8hKGio9SkQ`
- 注意：该 CDN 短链不支持 HEAD（HEAD 返回 404 属正常），须用 GET 实测；返回 `200` 且字节数 `5151208` 即有效。失效时用 `FileBatchUpload` 重传 `assets/male-voice-reference.wav` 换新链。

## 依赖技能

- `health-podcast-male-voice`：声音设定、A2A/T2A、脚本结构、口播净化。
- `doubao-simple-image`：封面文生图与图生图加字、尺寸与交付规范。

## 合规

数据需核实并标注样本量与适用范围；区分组间均值与个体保证、辅助方法与治疗；不承诺永久免费或 100% 同一音色。
