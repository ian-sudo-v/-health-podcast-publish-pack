# A2A 参考音频锁定音色模式

当用户要求“就用试听那个男的声音”“按这段音频的音色做”时，优先使用 `audio_to_audio_plus`，把已生成的试听 WAV 作为参考音频。

## 调用参数

- 工具：`audio_to_audio_plus`（deferred 工具，调用前先 `tool_search` 获取最新 schema）。
- `prompt`：完整音频指令，必须包含 `@音频1` 引用与待朗读全文。
- `audio_reference_url_list`：参考音频 URL 数组，1–3 条；本 Skill 每期默认 1 条（通用默认男声，或按内容类型选中的 `ref-*.wav`）。

## 顺序映射规则

- `@音频1` 对应 `audio_reference_url_list[0]`。
- `@音频2` 对应 `[1]`，`@音频3` 对应 `[2]`。
- 编号按 `@音频N` 在 prompt 中首次出现的顺序分配；URL 顺序去对齐编号，而不是反过来。
- 同一参考音频多次引用时保持同一编号，URL 不重复。
- 不要把 URL、本地路径或文件名写进 prompt；URL 只进 `audio_reference_url_list`。

## 推荐 prompt 形态

```text
男性旁白（参考 @音频1 的音色、语速与说话风格），35 到 45 岁，低沉磁性、纪录片旁白质感，普通话标准，平稳克制、不煽情，安静录音室环境，无背景音乐、无音效、无杂音，完整连贯地朗读以下内容：

{{完整口播稿}}
```

## 参考音频来源

1. **打包 assets（内置音色库，优先）**：`assets/` 目录内的通用默认男声与 6 条分类型参考 WAV，固定 URL 见 `SKILL.md` 第 0 节音色库表与 `assets/README.md`。A2A 只接受可访问 URL：优先用文档登记的 CDN URL；若 URL 失效或在新环境，用 `FileBatchUpload` 上传对应 `assets/<文件名>.wav` 取新链。
2. **用户当轮上传**：直接使用附件返回的可访问 URL（覆盖内置音色）。
3. **历史生成产物**：使用 `present_files`/工具返回的短链或已下载文件；若只有本地路径，需先通过文件上传能力取得公网 URL 再传入。

## 内置音色库选择（每期 1 条）

| 内容类型 / 用户指定 | 参考文件 | 参考 URL |
|---|---|---|
| 缺省 / 通用沉稳男声 | `assets/male-voice-reference.wav` | `https://aka.doubaocdn.com/s/7Nu04hUlYX`（备用 `https://aka.doubaocdn.com/s/8hKGio9SkQ`） |
| 知识科普 / 干货教程（权威清晰） | `assets/ref-knowledge-male.wav` | `https://aka.doubaocdn.com/s/W20oy0tfoV` |
| 观点评论（沉稳笃定） | `assets/ref-opinion-male.wav` | `https://aka.doubaocdn.com/s/ZaRJU0CKQv` |
| 故事叙事 / 情感（温暖沉浸） | `assets/ref-story-male.wav` | `https://aka.doubaocdn.com/s/48yonfV6XZ` |
| 清单盘点 / 高信息密度（年轻清朗） | `assets/ref-list-male.wav` | `https://aka.doubaocdn.com/s/uaShB8Cw1s` |
| 好书/影视/产品解说（亲切电台） | `assets/ref-review-male.wav` | `https://aka.doubaocdn.com/s/WJBfbUbZf7` |
| 访谈转述 / 对谈（明亮女声） | `assets/ref-interview-female.wav` | `https://aka.doubaocdn.com/s/dNjY2GAiv1` |

选择规则：内容类型能明确归类时优先对应类型参考；不确定或无偏好时用通用默认男声；用户上传音频则覆盖全部内置参考。每条均为约 30 秒干净干声、无配乐，适合作为 A2A 音色/风格参考。

## 与 T2A 的选择

| 情况 | 模式 |
|---|---|
| 缺省或指定内置声线（沉稳男声/权威/电台/女声等），有对应参考 URL | A2A（`audio_to_audio_plus`），用音色库对应 `ref-*.wav` |
| 音色库无匹配、用户明确要纯描述生成，或参考 URL 全部失效且重传失败 | T2A（`text_to_audio_plus`） |
| 用户明确指向某段试听/参考音频，要求贴近其音色 | A2A（`audio_to_audio_plus`） |
| 需要固定、可重复、跨平台一致的声线 | 改用火山引擎/即梦固定 `voice_id` 或官方声音复刻，本 Skill 不负责 |

## 限制与合规

- A2A 是参考生成，不是声纹克隆，不保证与参考音频完全一致。
- 仅可使用用户本人、已获授权或平台允许的参考音频；不得克隆未经授权的真人声音。
- 参考音频建议为干净人声、无明显背景音乐和杂音，时长以工具支持范围为准；过长或带配乐会降低参考质量。
- 生成成功后下载到本期 `seg/` 目录留档，最终按 `SKILL.md` 步骤 8 统一交付（成品 WAV + 192k MP3 用 `present_files`）。
