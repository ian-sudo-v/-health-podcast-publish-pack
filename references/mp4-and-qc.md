# 音频母带 · MP4 合成 · 交付前质检（可直接复制）

本文件是 `SKILL.md` 步骤 3 / 步骤 6 / 步骤 7 的可执行版，命令均在 Linux + ffmpeg 环境实测通过，全程零成本。

约定：`$D` 为本期文件夹路径，`$T` 为主题简称（如 `通勤效率`）。

---

## 1. 多段音频拼成整期（干净版母带）

前提：分段由 `audio_to_audio_plus` 生成并下载到 `$D/seg/1.wav … 4.wav`（每段约 500–650 字，单次 prompt 过长会报 `Seed Audio could not use the generation input`）。

先查每段时长，用于写淡出起点：

```bash
cd "$D/seg" && for f in *.wav; do echo -n "$f "; ffprobe -v error -show_entries format=duration -of csv=p=0 "$f"; done
```

再拼接（示例为 4 段；淡出起点 = 该段时长 − 0.03s）：

```bash
ffmpeg -y -v error \
 -i 1.wav -f lavfi -t 0.45 -i anullsrc=r=44100:cl=mono \
 -i 2.wav -f lavfi -t 0.45 -i anullsrc=r=44100:cl=mono \
 -i 3.wav -f lavfi -t 0.45 -i anullsrc=r=44100:cl=mono \
 -i 4.wav \
 -filter_complex "\
[0:a]aresample=44100,aformat=channel_layouts=mono,highpass=f=70,afftdn=nr=12:nf=-55,afade=t=in:d=0.02,afade=t=out:st=125.75:d=0.03[a0];\
[2:a]aresample=44100,aformat=channel_layouts=mono,highpass=f=70,afftdn=nr=12:nf=-55,afade=t=in:d=0.02,afade=t=out:st=131.50:d=0.03[a2];\
[4:a]aresample=44100,aformat=channel_layouts=mono,highpass=f=70,afftdn=nr=12:nf=-55,afade=t=in:d=0.02,afade=t=out:st=99.91:d=0.03[a4];\
[6:a]aresample=44100,aformat=channel_layouts=mono,highpass=f=70,afftdn=nr=12:nf=-55,afade=t=in:d=0.02[a6];\
[a0][1:a][a2][3:a][a4][5:a][a6]concat=n=7:v=0:a=1[c];\
[c]volume=2.5dB,alimiter=limit=0.9:attack=5:release=80:level=0[out]" \
 -map "[out]" -ar 44100 -ac 1 -c:a pcm_s16le raw.wav
```

转成品：

```bash
cp raw.wav "${T}_沉稳男声版.wav"
ffmpeg -y -v error -i raw.wav -ac 1 -ar 44100 -b:a 192k "${T}_沉稳男声版.mp3"
```

### 绝对不要这么做（会出“吱吱啦啦”）

```bash
# ✗ 整期 loudnorm 动态模式 + 128k 单声道，齿音与接缝会发毛刺
ffmpeg -i all.wav -af loudnorm=I=-16:TP=-1.5:LRA=11 -b:a 128k out.mp3
```

替代原则：**逐段降噪 → 段间淡入淡出 → 整期只做一次 `volume` 增益 + `alimiter`**。

---

## 2. 音频质检（每次必做）

```bash
# 2.1 时长、声道、峰值、平均电平
ffprobe -v error -show_entries format=duration -of csv=p=0 "${T}_沉稳男声版.wav"
ffmpeg -hide_banner -i "${T}_沉稳男声版.wav" -af volumedetect -f null /dev/null 2>&1 | grep -E "mean_volume|max_volume"
```

合格线：`max_volume` ≤ -1.0 dB；`mean_volume` 约 -20 ~ -17 dB。

```bash
# 2.2 底噪、削波、孤立尖峰（Python）
python3 - "${T}_沉稳男声版.wav" <<'PY'
import sys, wave, numpy as np
w = wave.open(sys.argv[1]); sr = w.getframerate()
x = np.frombuffer(w.readframes(w.getnframes()), dtype=np.int16).astype(np.float32)/32768
print('dur %.2fs  peak %.3f  rms %.4f  clipped(|x|>0.985) %d'
      % (len(x)/sr, abs(x).max(), np.sqrt((x**2).mean()), (abs(x)>0.985).sum()))
fr = int(sr*0.05); n = len(x)//fr
rms = np.array([np.sqrt((x[i*fr:(i+1)*fr]**2).mean()) for i in range(n)])
db = 20*np.log10(rms+1e-12)
print('帧RMS 5%%=%.1fdB 中位=%.1fdB 95%%=%.1fdB' % tuple(np.percentile(db,[5,50,95])))
d = np.abs(np.diff(x)); print('max step %.3f, steps>0.5 %d' % (d.max(), (d>0.5).sum()))
PY
```

合格线：5% 分位 < -60 dB（正常 -70 dB 以下）；削波 0；`max step` 无异常簇（人声本身也会有跳变，重点看是否集中在某几处）。

```bash
# 2.3 拼接点检查（第一个参数是成品 WAV，后面跟各段累计时长附近的时间点）
python3 - "${T}_沉稳男声版.wav" 126.0 257.5 357.5 <<'PY'
import sys, wave, numpy as np
w = wave.open(sys.argv[1]); sr = w.getframerate()
x = np.frombuffer(w.readframes(w.getnframes()), dtype=np.int16).astype(np.float32)/32768
for t in [float(a) for a in sys.argv[2:]]:
    i = int(t*sr); print('join %.2fs 局部峰值 %.3f' % (t, np.abs(x[max(0,i-200):i+200]).max()))
PY
```

接缝处局部峰值应接近 0（说明中间是静音，没有硬切爆点）。

---

## 3. MP4 合成（3:4 带字封面 + 播客音频 · 每期必做）

```bash
ffmpeg -y -v error -loop 1 -framerate 15 -i "${T}_封面_带字_3x4.jpg" \
  -i "${T}_沉稳男声版.wav" \
  -vf "scale=1080:1440:flags=lanczos,format=yuv420p" \
  -c:v libx264 -preset veryfast -crf 24 -g 150 \
  -c:a aac -b:a 192k -ar 44100 -ac 2 \
  -shortest -movflags +faststart "${T}_竖版封面视频.mp4"
ffprobe -v error -show_entries format=duration,size \
  -show_entries stream=codec_type,codec_name,width,height -of default=noprint_wrappers=1 \
  "${T}_竖版封面视频.mp4"
```

验收：h264 + aac、1080×1440、时长与音频差 < 1 秒、体积 < 30 MB。

反例（不要用）：`-crf 20 -preset medium -framerate 25 -tune stillimage` → 静帧视频实测膨胀到 200 MB 级。

---

## 4. 交付前质检（目录 + 链接 + 交付动作）

```bash
# 4.1 目录清单核对
ls -lh "$D"
for f in "${T}_沉稳男声版.mp3" "${T}_沉稳男声版.wav" "发布物料_${T}.md" \
         "${T}_封面_带字_3x4.jpg" "${T}_封面_带字_16x9.jpg" \
         "${T}_竖版封面视频.mp4"; do
  [ -s "$D/$f" ] && echo "OK   $f" || echo "MISS $f"
done

# 4.1b MP4 规格与时长（必检）
ffprobe -v error -show_entries format=duration,size \
  -show_entries stream=codec_type,codec_name,width,height -of default=noprint_wrappers=1 \
  "$D/${T}_竖版封面视频.mp4"

# 4.2 图片真实像素
python3 - "$D" "$T" <<'PY'
import sys, os
from PIL import Image
d, t = sys.argv[1], sys.argv[2]
for n in ('_封面_带字_3x4.jpg', '_封面_带字_16x9.jpg'):
    p = os.path.join(d, t+n); print(n, Image.open(p).size)
PY

# 4.3 交付链接实测（替换为实际 URL）
curl -s -L -o /dev/null -w "%{http_code} %{content_type} %{size_download}\n" "<URL>"
```

合格线：`200` + `image/*` / `video/mp4` / `audio/*`，字节数与本地文件一致。

**交付动作校验（最重要）**
1. 音频（WAV+MP3）与 MD 用 `present_files` 交付，必须返回 `Delivered N items`；两张封面与 MP4 视频用 `<RichMediaCard>` 交付，refs 只能是工具返回的 URL 或绝对存在路径。
2. 不允许只在回复正文里写“封面/视频已生成/已交付”而不调用交付工具 —— 历史上出现过用户追问“封面在哪”的事故。
3. 用户反馈“没收到”时：`FileBatchUpload` 上传取 CDN 短链 → 用 `<RichMediaCard>` 重发，并同时给出本地绝对路径。
4. **MP4 为必交付项**：目录清单中 MP4 缺失或 ffprobe 不合格时，不得进入汇总交付。
