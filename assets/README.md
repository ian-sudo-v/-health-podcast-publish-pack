# 内置参考音色库（assets/）

本目录存放 Video Podcast Generation 技能的内置 A2A 参考人声，均为约 30 秒、干净干声、无背景音乐/音效，PCM 16bit / 44.1kHz / 立体声。A2A（`audio_to_audio_plus`）把对应 URL 放入 `audio_reference_url_list`，`prompt` 中用 `@音频1` 引用。

> 这些音频由平台内置 `text_to_audio_plus` 生成，仅用于音色/说话风格参考；A2A 是参考生成而非声纹克隆，不保证与参考音频完全一致。

## 文件清单

| 文件 | 适用内容类型 | 声线 | 时长 | 字节 | 固定 URL |
|---|---|---|---|---|---|
| `male-voice-reference.wav` | 通用默认（缺省） | 35–45 岁男声，低沉磁性、纪录片旁白感，平稳克制 | 29.08s | 5,151,208 | 主 `https://aka.doubaocdn.com/s/7Nu04hUlYX`；备 `https://aka.doubaocdn.com/s/8hKGio9SkQ` |
| `ref-knowledge-male.wav` | 知识科普 / 干货教程 | 权威清晰、专业冷静的解说男声 | 33.18s | 5,874,720 | `https://aka.doubaocdn.com/s/W20oy0tfoV` |
| `ref-opinion-male.wav` | 观点评论 | 沉稳笃定、有节奏的评论员男声 | 29.94s | 5,302,504 | `https://aka.doubaocdn.com/s/ZaRJU0CKQv` |
| `ref-story-male.wav` | 故事叙事 / 情感 | 温暖沉浸、偏慢的叙述男声 | 35.14s | 6,219,424 | `https://aka.doubaocdn.com/s/48yonfV6XZ` |
| `ref-list-male.wav` | 清单盘点 / 高信息密度 | 年轻清朗、利落的男声 | 24.88s | 4,410,260 | `https://aka.doubaocdn.com/s/uaShB8Cw1s` |
| `ref-review-male.wav` | 好书/影视/产品解说 | 亲切电台感、带微笑感的男声 | 27.70s | 4,908,068 | `https://aka.doubaocdn.com/s/WJBfbUbZf7` |
| `ref-interview-female.wav` | 访谈转述 / 对谈 | 明亮亲和、真诚自然的女声 | 26.24s | 4,651,044 | `https://aka.doubaocdn.com/s/dNjY2GAiv1` |

## 如何选用

1. 内容类型能明确归类 → 选对应 `ref-*.wav`；不确定或用户无偏好 → 用 `male-voice-reference.wav`。
2. 用户当轮上传参考音频 → 用用户音频覆盖本库。
3. 用户明确要的声线在表中无匹配 → 走 T2A 纯描述（见 `../references/prompt-templates.md` 第 4 节）。

## URL 失效怎么办

- CDN 短链不支持 HEAD（HEAD 返回 404 属正常），用 GET 实测：`curl -s -L -o /tmp/a.wav -w "%{http_code} %{size_download}" <URL>`，返回 `200` 且字节数与上表一致即有效。
- 默认男声先换备用 URL；分类型参考失效时可先用同类型其他参考或默认男声顶替。
- 仍失效：用 `FileBatchUpload` 重新上传本目录对应 wav 取新 URL，回填 `SKILL.md` 第 0 节、`../references/a2a-mode.md` 与本文件。
- 包内本地文件跨环境使用时，需先上传取得可访问 URL 再传入 A2A（A2A 不接受本地路径）。

## 重新生成（可选）

如需更换某条样本，用内置 `text_to_audio_plus` 生成约 30 秒干净人声（`prompt` = 声音设定 + 完整朗读文本，明确“无背景音乐、无音效、干声”），下载覆盖同名文件，再用 `FileBatchUpload` 取新 URL 并更新上表与 `SKILL.md`。
