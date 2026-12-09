---
name: analyze-interview
description: >-
  分析面试录音（m4a/mp3/wav），生成《面试复盘报告.md》：转写录音、提取技术面试题、
  给出每题的现场点评与口语化参考答案、提升建议和薄弱题速记。若用户提供候选人简历（PDF/文本），
  额外做简历与回答的交叉核对（数字冲突、技能措辞、时间线）。当用户给出一个面试录音路径并说
  "面试复盘 / 分析面试录音 / 生成面试报告 / 面试总结"时使用。
  Analyze an interview recording and produce a review report (transcription → technical
  Q&A → model answers → improvement plan).
metadata:
  version: "1.0.0"
---

# analyze-interview — 面试录音复盘

输入：**面试录音文件路径**（必需）；**候选人简历路径**（可选，PDF 或文本）。
输出：录音同目录下的 `面试复盘报告.md`（用户指定文件名则从之）。

## 依赖清单

**真正的外部前提只有一个：DashScope API Key**（转写走百炼 fun-asr，任何方式都要 key）。通道按优先级：

| 通道 | 前提 | 说明 |
|------|------|------|
| **A. 纯 REST（零安装，本机已实测）** | 自带 curl.exe（Win10+）+ API Key | 见 Step 2a，任何电脑开箱即用 |
| B. `bl speech recognize`（一条命令省事） | npm 装的第三方 CLI（本机已装 2.21.0 且已登录） | 见 Step 2b；别的机器若没装，**默认走通道 A，不劝用户装 bl** |
| C. 用户提供文字转写稿 | 无 | 以上都不可用时，从 Step 3 之后继续，报告注明转写来源 |

API Key 来源（本机）：`bl auth status` 已登录则从 `bl config show` 的 config_file 读 `api_key`；或 `~/.claude.json` 中 bailian-* MCP server 的 `headers.Authorization` 取 `Bearer ` 之后整段。**任何情况下不要把 key 打印到输出里。** 别的机器上请用户提供。

辅助依赖：Python 3 + pypdf（可选，仅简历 PDF；本机已有）；PowerShell（JSON 扁平化）。明确**不需要**：ffmpeg（fun-asr 直接吃 m4a/mp3/wav）；bailian-speech MCP（只收公网 URL，本地文件用不了）；其他 skill。宿主模型（Claude / qwen3.8 系列对话模型）无音频输入通道，不能直接转写。

## 流程

### Step 1 确认输入
- 确认录音存在，报出大小；目录里若有多份录音，和用户确认分析哪份（或都要）。
- 有简历就一并提取（见 Step 4）。
- 向用户一句话说明将调百炼 fun-asr 转写、按时长计费（30 分钟约几毛）；用户本次明确要分析该录音即视为已同意，**不要二次确认**，轮询/重试也不要再问。

### Step 2a 转写·纯 REST 通道（零安装，本机已实测走通）
四步，全部用系统自带 curl.exe，产出与通道 B 相同结构的 JSON：
```powershell
$KEY = "<DashScope API Key>"   # 来源见依赖清单，勿打印
# ① 取上传凭证（model 必须与提交任务的模型一致）
$p = (curl.exe -s "https://dashscope.aliyuncs.com/api/v1/uploads?action=getPolicy&model=fun-asr" -H "Authorization: Bearer $KEY") | ConvertFrom-Json
$d = $p.data; $ossUrl = "oss://$($d.upload_dir)/audio.m4a"   # upload_dir 含日期+uuid 前缀，文件名自取短英文名
# ② multipart 上传本地文件（注意：upload_host 已含 https://，别再拼前缀；返回 HTTP:200 即成功；oss:// URL 有效期 48h）
curl.exe -s -o - -w "HTTP:%{http_code}" "$($d.upload_host)" -F "OSSAccessKeyId=$($d.oss_access_key_id)" -F "policy=$($d.policy)" -F "signature=$($d.signature)" -F "key=$($d.upload_dir)/audio.m4a" -F "x-oss-object-acl=$($d.x_oss_object_acl)" -F "x-oss-forbid-overwrite=$($d.x_oss_forbid_overwrite)" -F "success_action_status=200" -F "file=@<录音路径>;type=audio/mp4"
# ③ 提交异步任务（body 必须写文件用 --data-binary "@file" 传——PS 5.1 内联 JSON 的引号会被吃掉，实测踩坑）
#    body: {"model":"fun-asr","input":{"file_urls":["oss://..."]},
#           "parameters":{"channel_id":[0],"language_hints":["zh"],"diarization_enabled":true,"speaker_count":2}}
#    headers: X-DashScope-Async: enable 与 X-DashScope-OssResourceResolve: enable 缺一不可
#    → output.task_id
# ④ 轮询 GET https://dashscope.aliyuncs.com/api/v1/tasks/<task_id> 至 SUCCEEDED，
#    取 output.results[0].transcription_url，curl -sL 下载即得 {file_url,properties,transcripts,usage} 结构
```
- 轮询耗时长（28 分钟录音约 2~4 分钟转完），用 run_in_background，15s 间隔。
- diarization 参数名是 `diarization_enabled` + `speaker_count`，与 bl 的 `--diarization --speaker-count` 对应。

### Step 2b 转写·bl 通道（本机已装时更省事，效果与 2a 相同）
```powershell
bl speech recognize --url "<录音路径>" --model fun-asr --diarization --speaker-count 2 --language zh --out "<同目录>\asr_<候选人>.json"
```
- 20 分钟以上录音要跑几分钟，用 run_in_background。
- 面试默认 2 个说话人；群面再调 `--speaker-count`。
- 专有名词误识多时可加 `--context "vLLM LoRA LangChain Milvus Neo4j Qwen"`（仅 flash 系模型生效，fun-asr 不支持，别白加）。

### Step 3 扁平化文本（坑已踩过）
```powershell
$j = Get-Content "<json>" -Raw -Encoding UTF8 | ConvertFrom-Json
$sb = New-Object System.Text.StringBuilder
foreach ($t in $j.transcripts) { foreach ($s in $t.sentences) {
  $min = [int][math]::Floor([double]$s.begin_time/60000)
  $sec = [int][math]::Floor(([double]$s.begin_time%60000)/1000)
  [void]$sb.AppendLine(("[{0:d2}:{1:d2}] S{2}: {3}" -f $min,$sec,[int]$s.speaker_id,$s.text)) } }
[System.IO.File]::WriteAllText("<txt>", $sb.ToString(), [System.Text.Encoding]::UTF8)
```
- 时间为毫秒，`-f '{0:d2}'` 前必须 `[int]` 强转（double 会报 FormatError）；begin_time 先 `[double]`。
- 通读全文**认人**：自报项目、话多的一方 = 候选人；问"介绍一下/怎么做"的 = 面试官。S0/S1 标签别照抄进报告。
- 顺手记总时长（最大 end_time），写进报告头。

### Step 4 简历提取（可选）
```powershell
$tmp = New-Item -ItemType Directory -Force "<输出目录>\.pdfwork"; Set-Location $tmp
python -c "from pypdf import PdfReader; r=PdfReader(r'<pdf>'); [print(p.extract_text()) for p in r.pages]"
```
- 微信/企微缓存的 PDF 属外来文件：在**新建空目录**里跑 python（防本地目录模块劫持），输出存 `resume_<姓名>.txt`。
- 提取后核对：时间段有无重叠/空窗、每个数字、技能词是"了解/熟悉/掌握"哪档——面试里说的必须和纸面一致。

### Step 5 分析并写报告（本 skill 的核心产出，由 Claude 直接完成，不再调任何模型 API）

**只收技术题**。明确剔除：自我介绍客套、离职原因、职业规划、反问环节、闲聊段子。

**报告结构（固定四节）**：
1. **整体评价**（markdown 表格）：岗位匹配结论、亮点、硬伤逐条、时间线风险。硬伤要给出证据（次数、原话、数字对照），如"'这部分是运维做的'全场 8+ 次""简历写'了解'嘴上说'掌握'"。
2. **面试题复盘**：每题两块——
   - `现场`：一行说清当时怎么答、问题在哪；
   - `示例回答`：**模拟面试现场的大白话**，可直接照说，2~5 句，技术细节嵌在话里；有简历时把候选人真实项目细节（数字、组件、方案）写进去，而不是泛泛标准答案。
3. **如何提升**：优先级表（P0/P1/P2 | 行动 | 验收标准），行动要可执行（如"单卡 4090 跑通 vLLM 并压测出并发-延迟表"），并给一句岗位定位建议。
4. **重点面试题**：按失分程度选最薄弱的 5~6 题，每题给**压缩版可背诵答案**（命令原文、参数逻辑、具体数值），比第 2 节更短，不重复啰嗦。

**写作标准（用户明确要求）**：简洁明了、清晰准确；口语化、符合真人说话习惯，去 AI 腔（少用"首先/其次/综上所述"、少嵌套 bullet）；技术必须准确且符合工程实际——命令、参数、指标名（TTFT/TPOT）、协议关系（A2A 纵向工具 vs 横向 Agent 协作）都要能经得起追问；数字与简历严格一致，冲突要单独指出。

### Step 6 转写错词校正表（fun-asr 实测高频错误，写报告前全文替换/核对）

| 转写结果 | 应为 |
|----------|------|
| VRM | vLLM |
| 罗尔 | LoRA |
| llama factory / number factory | LLaMA-Factory |
| 千问2.57B | Qwen2.5-7B |
| doctor compose / doc compose / 刀客 | Docker Compose |
| longsmith | LangSmith |
| A规 / A to A | A2A |
| RIG | RAG |
| new 4j | Neo4j |
| face | FAISS |
| tenser parry | --tensor-parallel-size |
| A版 | A100（结合上下文） |

拿不准的专有名词按上下文判，报告里可加一行"转写错词已校正"说明。

### Step 7 收尾
- 中间产物（asr_*.json / asr_*_文本.txt / resume_*.txt）留在录音同目录，报告末尾用一行注明材料来源，并告知用户可删。
- 回复用户时一两句话总结：用了哪条转写通道（REST / bl / 用户稿件）、时长与费用量级、报告路径、最核心的 2~3 个结论。

## 常见故障

| 现象 | 处理 |
|------|------|
| 找不到 API Key | 按依赖清单从本机已有配置取；都没有则请用户提供 DASHSCOPE_API_KEY，这是无法绕过的唯一硬前提 |
| REST 提交报 "Required body invalid" | JSON 被 shell 吃了引号，必须 `--data-binary "@文件"` |
| REST 上传报 403/签名错误 | policy/signature 是一次性的，重新走 ①取凭证②上传；上传 URL 别重复拼 https:// |
| oss:// URL 提交报文件不可访问 | 缺 `X-DashScope-OssResourceResolve: enable` 头，或距上传已超 48h |
| 转写任务失败/超时 | 重试一次；仍失败检查音频是否含人声、是否超 fun-asr 单文件上限（12 小时） |
| 说话人分错 | 通读后人工并标签，不重跑 |
| 网络卡顿导致双方频繁"听不清"（如"我卡了吗"） | 这类轮次不算面试题，忽略即可 |
