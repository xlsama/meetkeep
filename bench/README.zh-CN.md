# MeetKeep 准确率评测

[English](./README.md) · [meetkeep.app/zh/benchmarks](https://meetkeep.app/zh/benchmarks/) · [原始结果](./results.json)

[MeetKeep](https://meetkeep.app/zh/) 转写会议、区分说话人、认声纹和听写的准确率。识别全部在 Mac 本机完成。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/transcription-zh-dark.svg"/>
  <img src="charts/transcription-zh-light.svg" alt="各场景识别错误率，MeetKeep 和 Whisper large-v3" width="840"/>
</picture>

## 测试版本

<!-- bench:versions -->

| 项目 | 版本 |
| --- | --- |
| MeetKeep | 0.18.0 (build 36) |
| [Whisper large-v3](https://huggingface.co/openai/whisper-large-v3) | [mlx-community/whisper-large-v3-mlx](https://huggingface.co/mlx-community/whisper-large-v3-mlx)，float16，没有量化，用 [mlx-whisper 0.4.3](https://github.com/ml-explore/mlx-examples/tree/main/whisper) 运行 |
| Mac | Apple M1 Max, 32 GB，macOS 27.3 |
| 结果更新 | 2026-12-18 |

<!-- /bench -->

## 会议、通话和中英混说

<!-- bench:meetings -->

| 场景 | MeetKeep | Whisper large-v3 | 指标 | 句数 | 识别速度 | 数据集 |
| --- | --: | --: | :-: | --: | --: | --- |
| 中文会议 · 各自的麦克风 | **3.41%** | 13.87% | CER | 3,969 | 29 倍速 | [AliMeeting Test](https://www.openslr.org/119/) |
| 中文会议 · 会议室远场 | **9.25%** | 31.52% | CER | 2,000 | 32 倍速 | [AISHELL-4 Test](https://www.openslr.org/111/) |
| 英文会议 · 各自的麦克风 | **7.03%** | 13.79% | WER | 2,000 | 33 倍速 | [AMI Test (IHM)](https://groups.inf.ed.ac.uk/ami/corpus/) |
| 英文会议 · 会议室远场 | **18.48%** | 27.47% | WER | 2,000 | 34 倍速 | [AMI Test (SDM)](https://groups.inf.ed.ac.uk/ami/corpus/) |
| 中英混说 | **10.97%** | 23.49% | MER | 3,000 | 32 倍速 | [ASCEND](https://huggingface.co/datasets/CAiRE/ASCEND) |
| Zoom 通话 · 40 多种英文口音 | **13.58%** | 20.48% | WER | 291 | 37 倍速 | [EdAcc Test](https://groups.inf.ed.ac.uk/edacc/) |

<!-- /bench -->

「各自的麦克风」相当于每个人戴耳机开线上会，「会议室远场」是桌上放一个麦克风录一屋子人。会议卷剔除了和别人重叠的句子，不能和论文里的全量数字直接比。

ASCEND 里混说、纯中文和纯英文的句子都有，MeetKeep 的分项错误率在 [results.json](./results.json) 的 `breakdown` 里。

## 朗读

<!-- bench:read -->

| 场景 | MeetKeep | Whisper large-v3 | 指标 | 句数 | 识别速度 | 数据集 |
| --- | --: | --: | :-: | --: | --: | --- |
| 中文朗读 | **1.53%** | 6.17% | CER | 7,176 | 34 倍速 | [AISHELL-1 Test](https://www.openslr.org/33/) |
| 中文朗读 · 人名数字多 | **3.18%** | 4.32% | CER | 945 | 37 倍速 | [FLEURS zh Test](https://huggingface.co/datasets/google/fleurs) |
| 英文有声书 · 清晰 | **1.38%** | 2.19% | WER | 2,620 | 43 倍速 | [LibriSpeech test-clean](https://www.openslr.org/12/) |
| 英文有声书 · 较难 | **2.55%** | 4.04% | WER | 2,939 | 39 倍速 | [LibriSpeech test-other](https://www.openslr.org/12/) |
| 英文朗读 · 人名数字多 | **4.28%** | 5.90% | WER | 647 | 50 倍速 | [FLEURS en Test](https://huggingface.co/datasets/google/fleurs) |

<!-- /bench -->

这组跑的是完整测试集。

## 30 分钟长会

<!-- bench:long -->

| 场景 | MeetKeep | Whisper large-v3 | 指标 | 场数 | 识别速度 | 数据集 |
| --- | --: | --: | :-: | --: | --: | --- |
| 30 分钟中文会议 · 会议室单麦 | **20.49%** | 45.66% | CER | 1 | 24 倍速 | [AliMeeting Eval](https://www.openslr.org/119/) |
| 30 分钟英文会议 · 整场混音 | **10.54%** | 15.73% | WER | 1 | 62 倍速 | [AMI](https://groups.inf.ed.ac.uk/ami/corpus/) |

<!-- /bench -->

整段录音一次跑完，保留了抢话和远处的人声。中英文各只有一场，只能看量级。

## 其他语言

<!-- bench:languages -->

| 场景 | MeetKeep | Whisper large-v3 | 指标 | 句数 | 识别速度 | 数据集 |
| --- | --: | --: | :-: | --: | --: | --- |
| 日语 | **3.09%** | 4.77% | CER | 321 | 52 倍速 | [FLEURS ja Test](https://huggingface.co/datasets/google/fleurs) |
| 韩语 | **2.10%** | 3.18% | CER | 270 | 53 倍速 | [FLEURS ko Test](https://huggingface.co/datasets/google/fleurs) |
| 德语 | **4.62%** | 5.74% | WER | 300 | 46 倍速 | [FLEURS de Test](https://huggingface.co/datasets/google/fleurs) |
| 法语 | **5.12%** | 7.70% | WER | 300 | 46 倍速 | [FLEURS fr Test](https://huggingface.co/datasets/google/fleurs) |
| 西班牙语 | **2.97%** | 4.17% | WER | 300 | 49 倍速 | [FLEURS es Test](https://huggingface.co/datasets/google/fleurs) |
| 意大利语 | **3.06%** | 4.54% | WER | 300 | 55 倍速 | [FLEURS it Test](https://huggingface.co/datasets/google/fleurs) |
| 葡萄牙语 | **4.23%** | 6.06% | WER | 300 | 50 倍速 | [FLEURS pt Test](https://huggingface.co/datasets/google/fleurs) |
| 荷兰语 | **4.80%** | 7.54% | WER | 251 | 45 倍速 | [FLEURS nl Test](https://huggingface.co/datasets/google/fleurs) |
| 波兰语 | **4.05%** | 6.63% | WER | 300 | 40 倍速 | [FLEURS pl Test](https://huggingface.co/datasets/google/fleurs) |
| 越南语 | **4.90%** | 9.90% | WER | 300 | 46 倍速 | [FLEURS vi Test](https://huggingface.co/datasets/google/fleurs) |

<!-- /bench -->

希腊语也支持，但这里还没有测。

## 区分说话人

<!-- bench:speakers -->

| 会议 | 归对人 | DER | 数据集 |
| --- | --: | --: | --- |
| 中文 · 20 场 | **99.65%** | 18.40% | [AliMeeting Test (far)](https://www.openslr.org/119/) |
| 英文 · 5 场完整会议 | **98.16%** | 29.36% | [AMI Test](https://groups.inf.ed.ac.uk/ami/corpus/) |
| 中文会议室 · 20 场 | **97.56%** | 11.14% | [AISHELL-4 Test](https://www.openslr.org/111/) |

<!-- /bench -->

「归对人」是归到正确说话人的句子比例，不计短于 0.6 秒和一半以上与别人重叠的句子。45 场会议的人数全部数对。DER 按时长算，多人同时说话也计入。MeetKeep 一个时刻只标一个人，同时说话的第二个人整段算漏掉，所以 DER 偏高。

## 声纹

<!-- bench:voiceprint -->

| 说话人 | 认错人 | 没有自动写名 | EER | 比对次数 | 数据集 |
| --- | --: | --: | --: | --: | --- |
| 中文说话人 | **0.0309%** | 21.62% | 3.97% | 3,484,292 | [CN-Celeb](https://www.openslr.org/82/) |
| 英文说话人 | **0.0012%** | 3.13% | 0.14% | 172,640 | [VoxCeleb1](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/vox1.html) |

<!-- /bench -->

每次比对用两个 3 秒的单句。「认错人」是两个不同的人被自动写成同一人的比例。把握不够时 MeetKeep 会请你确认，所以「没有自动写名」不等于认错。

## 听写

[VoiceCodeBench](https://huggingface.co/datasets/besimple-ai/voice-code-bench) 里人名、网址、命令和数字写对的比例：300 段英文真人录音，1,482 处。

<!-- bench:dictation -->

| 产品 | 写对 | 识别在哪 |
| --- | --: | --- |
| OpenAI GPT Live Transcribe | 91.8% | 云端 |
| ElevenLabs Scribe v2 | 91.6% | 云端 |
| Deepgram Nova-3 | 90.9% | 云端 |
| Cartesia Ink 2 | 90.1% | 云端 |
| **MeetKeep** | **89.6%** | 本机 |
| Google Chirp 3 | 88.8% | 云端 |
| Whisper large-v3 | 87.6% | 开源模型 |
| Meta Muse Voice Transcribe 1.0 | 87.6% | 云端 |
| Mistral Voxtral Mini Transcribe 2 | 86.9% | 云端 |
| AssemblyAI Universal-3.5 Pro | 86.5% | 云端 |

<!-- /bench -->

其他产品的成绩来自[该评测作者公布的结果](https://huggingface.co/datasets/besimple-ai/voice-code-bench/blob/main/baselines/results.csv)（2026-12-18 查阅），共 23 个系统，表里每家公司取最好的一个，列到 86.5% 为止。Whisper large-v3 是可以自己运行的开源模型，单独列出。MeetKeep 是我们自己跑的。作者用 GPT-5.5 判分，我们用 Claude Opus 5.5，同样的 60 段两边判定有 98.9% 一致，所以差一两个百分点不说明高下。都是没有 AI 润色的识别原文。

## 测试方法

- **参考文本**：数据集自带的人工转写。
- **打分**：先统一大小写、标点和数字写法。中文、日语、韩语按字算（CER），其他语言按词算（WER），中英混说两者合算（MER）。
- **Whisper large-v3**：我们在同一台 Mac 上用同一批音频、同一套打分跑出。各项测试都指定了语种，只有中英混说让它自己判断。中文测试加了提示语「以下是普通话的句子。」，不把前文带进下一段，其余用默认设置。这不是它公布的成绩。
- **识别速度**：音频时长除以识别用时，不含区分说话人和生成纪要。
- **硬件**：Apple M1 Max，32 GB。
- **没有使用个人词典**。

## 局限

- 这不是全行业排名，公开榜上有更低的成绩。
- 公开数据集可能出现在任何一方的训练数据里，朗读集尤其如此。
- 识别模型由我们自己调优，这里不介绍细节。想验证结果，可以用 App 跑同一批句子。

## 数据集

<!-- bench:datasets -->

| 数据集 | 用了哪些 | 发布方 | 许可 | 论文 |
| --- | --- | --- | --- | :-: |
| [**AliMeeting**](https://www.openslr.org/119/)<br/>Mandarin Multi-channel Meeting Speech Corpus (M2MeT) | Test 集头戴麦克风：过滤后的全部 3,969 句；Test 集远场：20 场会议，用于区分说话人；Eval 集：1 场 30 分钟会议（R8008_M8013）。 | Alibaba Group | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [论文](https://arxiv.org/abs/2110.07393) |
| [**AISHELL-4**](https://www.openslr.org/111/)<br/>Mandarin Multi-channel Meeting Speech Corpus | Test 集会议室阵列第 1 通道：抽样 2,000 句；全部 20 场会议用于区分说话人。 | Beijing Shell Shell Technology | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [论文](https://arxiv.org/abs/2104.03603) |
| [**AMI**](https://groups.inf.ed.ac.uk/ami/corpus/)<br/>AMI Meeting Corpus | Test 集：同样的 2,000 句抽样，分别用头戴麦克风（IHM）和会议室单个麦克风（SDM）的录音；1 场 30 分钟会议（IS1009c）；5 场完整会议用于区分说话人。 | AMI Consortium, University of Edinburgh | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | — |
| [**ASCEND**](https://huggingface.co/datasets/CAiRE/ASCEND)<br/>A Spontaneous Chinese-English Dataset | 从整个数据集抽样 3,000 句：中英混说 1,800 句，纯中文 600 句，纯英文 600 句。 | CAiRE, HKUST | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [论文](https://arxiv.org/abs/2112.06223) |
| [**EdAcc**](https://groups.inf.ed.ac.uk/edacc/)<br/>Edinburgh International Accents of English Corpus | Test 集：Zoom 通话里抽样的 291 句。 | University of Edinburgh | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [论文](https://arxiv.org/abs/2303.18110) |
| [**AISHELL-1**](https://www.openslr.org/33/)<br/>Open-Source Mandarin Speech Corpus | 完整 Test 集，7,176 句。 | Beijing Shell Shell Technology | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | [论文](https://arxiv.org/abs/1709.05522) |
| [**FLEURS**](https://huggingface.co/datasets/google/fleurs)<br/>Few-shot Learning Evaluation of Universal Representations of Speech | 完整的中文（945 句）和英文（647 句）Test 集，另加 10 种语言共 2,942 句，每个句子取一遍录音。 | Google | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [论文](https://arxiv.org/abs/2205.12446) |
| [**LibriSpeech**](https://www.openslr.org/12/)<br/>LibriSpeech ASR corpus | 完整的 test-clean（2,620 句）和 test-other（2,939 句）。 | Vassil Panayotov, Daniel Povey et al. | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [论文](https://www.danielpovey.com/files/2015_icassp_librispeech.pdf) |
| [**CN-Celeb**](https://www.openslr.org/82/)<br/>Chinese Speaker Recognition Corpus | 3,484,292 次单句两两比对。 | CSLT, Tsinghua University | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [论文](https://arxiv.org/abs/1911.01799) |
| [**VoxCeleb1**](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/vox1.html)<br/>Large-scale speaker identification dataset | Test 集：172,640 次单句两两比对。 | VGG, University of Oxford | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)，元数据 | [论文](https://arxiv.org/abs/1706.08612) |
| [**VoiceCodeBench**](https://huggingface.co/datasets/besimple-ai/voice-code-bench)<br/>Evaluating Exact Structured-Token Recovery in ASR | 全部 300 段录音，1,482 处人名、网址、命令和数字。 | BeSimple AI | [VoiceCodeBench License](https://huggingface.co/datasets/besimple-ai/voice-code-bench/blob/main/LICENSE) | [论文](https://arxiv.org/abs/2608.28916) |
| [**AASR-Bench**](https://huggingface.co/datasets/Andrew0425/AASR-Bench)<br/>Bilingual benchmark for spoken-language cleanup | 全部 917 条：中文 510 条，英文 407 条。 | Andrew0425 (Hugging Face) | 发布方没有注明许可 | — |

<!-- /bench -->

VoiceCodeBench 的音频不得用于声音克隆。

## 复测

大的数据集按固定规则抽样，每一行用到的句子编号在 [decks/](./decks) 里。音频请到数据集自己的页面下载，链接见上表。这里不转发音频和转写稿。
