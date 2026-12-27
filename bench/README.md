# MeetKeep benchmarks

[中文](./README.zh-CN.md) · [meetkeep.app/benchmarks](https://meetkeep.app/benchmarks/) · [Raw results](./results.json)

How accurately [MeetKeep](https://meetkeep.app) transcribes meetings, tells speakers apart, recognizes voices, and takes dictation. Everything here is recognized on the Mac.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/transcription-en-dark.svg"/>
  <img src="charts/transcription-en-light.svg" alt="Error rate by scenario, MeetKeep and Whisper large-v3" width="840"/>
</picture>

## Tested versions

<!-- bench:versions -->

| What | Version |
| --- | --- |
| MeetKeep | 0.18.0 (build 36) |
| [Whisper large-v3](https://huggingface.co/openai/whisper-large-v3) | [mlx-community/whisper-large-v3-mlx](https://huggingface.co/mlx-community/whisper-large-v3-mlx), float16, not quantized, run with [mlx-whisper 0.4.3](https://github.com/ml-explore/mlx-examples/tree/main/whisper) |
| Mac | Apple M1 Max, 32 GB, macOS 27.3 |
| Results updated | 2026-12-18 |

<!-- /bench -->

## Meetings, calls, and mixed speech

<!-- bench:meetings -->

| Situation | MeetKeep | Whisper large-v3 | Metric | Sentences | Speed | Dataset |
| --- | --: | --: | :-: | --: | --: | --- |
| Chinese meeting, own mic | **3.41%** | 13.87% | CER | 3,969 | 29× | [AliMeeting Test](https://www.openslr.org/119/) |
| Chinese meeting, room mic | **9.25%** | 31.52% | CER | 2,000 | 32× | [AISHELL-4 Test](https://www.openslr.org/111/) |
| English meeting, own mic | **7.03%** | 13.79% | WER | 2,000 | 33× | [AMI Test (IHM)](https://groups.inf.ed.ac.uk/ami/corpus/) |
| English meeting, room mic | **18.48%** | 27.47% | WER | 2,000 | 34× | [AMI Test (SDM)](https://groups.inf.ed.ac.uk/ami/corpus/) |
| Mixed Chinese and English | **10.97%** | 23.49% | MER | 3,000 | 32× | [ASCEND](https://huggingface.co/datasets/CAiRE/ASCEND) |
| Zoom calls, 40+ English accents | **13.58%** | 20.48% | WER | 291 | 37× | [EdAcc Test](https://groups.inf.ed.ac.uk/edacc/) |

<!-- /bench -->

“Own mic” is like everyone joining a call with a headset. “Room mic” is one microphone on the table picking up everyone. Sentences overlapped by another speaker are left out of the meeting sets, so these figures can't be compared directly with full-set numbers in papers.

ASCEND contains mixed, Chinese-only, and English-only sentences. MeetKeep's error rate on each is under `breakdown` in [results.json](./results.json).

## Read speech

<!-- bench:read -->

| Situation | MeetKeep | Whisper large-v3 | Metric | Sentences | Speed | Dataset |
| --- | --: | --: | :-: | --: | --: | --- |
| Chinese, read aloud | **1.53%** | 6.17% | CER | 7,176 | 34× | [AISHELL-1 Test](https://www.openslr.org/33/) |
| Chinese, names and numbers | **3.18%** | 4.32% | CER | 945 | 37× | [FLEURS zh Test](https://huggingface.co/datasets/google/fleurs) |
| English audiobooks, clean | **1.38%** | 2.19% | WER | 2,620 | 43× | [LibriSpeech test-clean](https://www.openslr.org/12/) |
| English audiobooks, harder | **2.55%** | 4.04% | WER | 2,939 | 39× | [LibriSpeech test-other](https://www.openslr.org/12/) |
| English, names and numbers | **4.28%** | 5.90% | WER | 647 | 50× | [FLEURS en Test](https://huggingface.co/datasets/google/fleurs) |

<!-- /bench -->

These are the complete test sets.

## 30-minute meetings

<!-- bench:long -->

| Situation | MeetKeep | Whisper large-v3 | Metric | Meetings | Speed | Dataset |
| --- | --: | --: | :-: | --: | --: | --- |
| 30-minute Chinese meeting, one room mic | **20.49%** | 45.66% | CER | 1 | 24× | [AliMeeting Eval](https://www.openslr.org/119/) |
| 30-minute English meeting, full mix | **10.54%** | 15.73% | WER | 1 | 62× | [AMI](https://groups.inf.ed.ac.uk/ami/corpus/) |

<!-- /bench -->

The whole recording is processed in one pass, with crosstalk and distant voices left in. There is only one meeting per language, so read these as rough figures.

## Other languages

<!-- bench:languages -->

| Situation | MeetKeep | Whisper large-v3 | Metric | Sentences | Speed | Dataset |
| --- | --: | --: | :-: | --: | --: | --- |
| Japanese | **3.09%** | 4.77% | CER | 321 | 52× | [FLEURS ja Test](https://huggingface.co/datasets/google/fleurs) |
| Korean | **2.10%** | 3.18% | CER | 270 | 53× | [FLEURS ko Test](https://huggingface.co/datasets/google/fleurs) |
| German | **4.62%** | 5.74% | WER | 300 | 46× | [FLEURS de Test](https://huggingface.co/datasets/google/fleurs) |
| French | **5.12%** | 7.70% | WER | 300 | 46× | [FLEURS fr Test](https://huggingface.co/datasets/google/fleurs) |
| Spanish | **2.97%** | 4.17% | WER | 300 | 49× | [FLEURS es Test](https://huggingface.co/datasets/google/fleurs) |
| Italian | **3.06%** | 4.54% | WER | 300 | 55× | [FLEURS it Test](https://huggingface.co/datasets/google/fleurs) |
| Portuguese | **4.23%** | 6.06% | WER | 300 | 50× | [FLEURS pt Test](https://huggingface.co/datasets/google/fleurs) |
| Dutch | **4.80%** | 7.54% | WER | 251 | 45× | [FLEURS nl Test](https://huggingface.co/datasets/google/fleurs) |
| Polish | **4.05%** | 6.63% | WER | 300 | 40× | [FLEURS pl Test](https://huggingface.co/datasets/google/fleurs) |
| Vietnamese | **4.90%** | 9.90% | WER | 300 | 46× | [FLEURS vi Test](https://huggingface.co/datasets/google/fleurs) |

<!-- /bench -->

Greek is supported but not tested here yet.

## Telling speakers apart

<!-- bench:speakers -->

| Meetings | Right person | DER | Dataset |
| --- | --: | --: | --- |
| Chinese, 20 meetings | **99.65%** | 18.40% | [AliMeeting Test (far)](https://www.openslr.org/119/) |
| English, 5 full meetings | **98.16%** | 29.36% | [AMI Test](https://groups.inf.ed.ac.uk/ami/corpus/) |
| Chinese conference room, 20 meetings | **97.56%** | 11.14% | [AISHELL-4 Test](https://www.openslr.org/111/) |

<!-- /bench -->

“Right person” is the share of sentences credited to the right speaker, skipping sentences under 0.6 seconds and those more than half overlapped by others. The number of people was right in all 45 meetings. DER is measured by time and includes people talking at once. MeetKeep labels one person at a time, so the second voice counts as missed throughout, which pushes DER up.

## Voiceprints

<!-- bench:voiceprint -->

| Speakers | Wrong match | Not named automatically | EER | Pairs | Dataset |
| --- | --: | --: | --: | --: | --- |
| Chinese speakers | **0.0309%** | 21.62% | 3.97% | 3,484,292 | [CN-Celeb](https://www.openslr.org/82/) |
| English speakers | **0.0012%** | 3.13% | 0.14% | 172,640 | [VoxCeleb1](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/vox1.html) |

<!-- /bench -->

Each pair compares single 3-second sentences. “Wrong match” is the share of pairs from different people that MeetKeep would name automatically as the same person. When it isn't sure, MeetKeep asks you to confirm instead, so “not named automatically” doesn't mean a wrong name.

## Dictation

Names, links, commands, and numbers written correctly in [VoiceCodeBench](https://huggingface.co/datasets/besimple-ai/voice-code-bench): 300 English recordings of real people, 1,482 items.

<!-- bench:dictation -->

| Product | Written correctly | Runs |
| --- | --: | --- |
| OpenAI GPT Live Transcribe | 91.8% | Cloud |
| ElevenLabs Scribe v2 | 91.6% | Cloud |
| Deepgram Nova-3 | 90.9% | Cloud |
| Cartesia Ink 2 | 90.1% | Cloud |
| **MeetKeep** | **89.6%** | On device |
| Google Chirp 3 | 88.8% | Cloud |
| Whisper large-v3 | 87.6% | Open model |
| Meta Muse Voice Transcribe 1.0 | 87.6% | Cloud |
| Mistral Voxtral Mini Transcribe 2 | 86.9% | Cloud |
| AssemblyAI Universal-3.5 Pro | 86.5% | Cloud |

<!-- /bench -->

The other products' scores are the ones [published by the benchmark's authors](https://huggingface.co/datasets/besimple-ai/voice-code-bench/blob/main/baselines/results.csv), read on December 18, 2026. They cover 23 systems; the table shows the best one per company, down to 86.5%. Whisper large-v3 is listed separately because it is an open model you can run yourself. We ran MeetKeep ourselves. The authors graded with GPT-5.5 and we graded with Claude Opus 5.5; on 60 recordings we graded both ways, the two agreed on 98.9% of items, so a gap of a point or two doesn't settle which is better. All scores are raw recognition without AI polish.

## Method

- **Reference:** the human transcription that comes with each dataset.
- **Scoring:** case, punctuation, and number formats are normalized first. Chinese, Japanese, and Korean are scored by character (CER), other languages by word (WER), and mixed Chinese-English by both together (MER).
- **Whisper large-v3:** run by us on the same Mac with the same audio and the same scoring. The language is set for each test, except mixed speech, where it detects the language itself. Chinese tests get the prompt “以下是普通话的句子。”, and earlier text is not fed back in. Everything else is the default. These are not its published scores.
- **Speed:** audio length divided by recognition time, without speaker separation or notes.
- **Hardware:** Apple M1 Max, 32 GB.
- **No personal dictionary** was used.

## Limits

- This is not an industry ranking. Public leaderboards have lower error rates.
- Public datasets may be in anyone's training data, read speech most of all.
- The recognition models are tuned by us and are not described here. To check the results, run the app on the same sentences.

## Datasets

<!-- bench:datasets -->

| Dataset | What we used | Publisher | License | Paper |
| --- | --- | --- | --- | :-: |
| [**AliMeeting**](https://www.openslr.org/119/)<br/>Mandarin Multi-channel Meeting Speech Corpus (M2MeT) | Test set, headset mics: all 3,969 sentences left after filtering. Test set, room mic: 20 meetings for telling speakers apart. Eval set: one 30-minute meeting (R8008_M8013). | Alibaba Group | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [Paper](https://arxiv.org/abs/2110.07393) |
| [**AISHELL-4**](https://www.openslr.org/111/)<br/>Mandarin Multi-channel Meeting Speech Corpus | Test set, channel 1 of the room array: 2,000 sampled sentences, and all 20 meetings for telling speakers apart. | Beijing Shell Shell Technology | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [Paper](https://arxiv.org/abs/2104.03603) |
| [**AMI**](https://groups.inf.ed.ac.uk/ami/corpus/)<br/>AMI Meeting Corpus | Test set: the same 2,000 sampled sentences on headset mics (IHM) and on one room mic (SDM). One 30-minute meeting (IS1009c), and 5 full meetings for telling speakers apart. | AMI Consortium, University of Edinburgh | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | — |
| [**ASCEND**](https://huggingface.co/datasets/CAiRE/ASCEND)<br/>A Spontaneous Chinese-English Dataset | 3,000 sentences sampled across the whole dataset: 1,800 mixed, 600 Chinese-only, 600 English-only. | CAiRE, HKUST | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [Paper](https://arxiv.org/abs/2112.06223) |
| [**EdAcc**](https://groups.inf.ed.ac.uk/edacc/)<br/>Edinburgh International Accents of English Corpus | Test set: 291 sampled sentences from Zoom calls. | University of Edinburgh | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [Paper](https://arxiv.org/abs/2303.18110) |
| [**AISHELL-1**](https://www.openslr.org/33/)<br/>Open-Source Mandarin Speech Corpus | The complete test set, 7,176 sentences. | Beijing Shell Shell Technology | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | [Paper](https://arxiv.org/abs/1709.05522) |
| [**FLEURS**](https://huggingface.co/datasets/google/fleurs)<br/>Few-shot Learning Evaluation of Universal Representations of Speech | The complete Chinese (945) and English (647) test sets, plus 2,942 sentences in 10 other languages, one recording per sentence. | Google | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Paper](https://arxiv.org/abs/2205.12446) |
| [**LibriSpeech**](https://www.openslr.org/12/)<br/>LibriSpeech ASR corpus | The complete test-clean (2,620) and test-other (2,939) sets. | Vassil Panayotov, Daniel Povey et al. | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Paper](https://www.danielpovey.com/files/2015_icassp_librispeech.pdf) |
| [**CN-Celeb**](https://www.openslr.org/82/)<br/>Chinese Speaker Recognition Corpus | 3,484,292 pairs of single sentences. | CSLT, Tsinghua University | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | [Paper](https://arxiv.org/abs/1911.01799) |
| [**VoxCeleb1**](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/vox1.html)<br/>Large-scale speaker identification dataset | Test set: 172,640 pairs of single sentences. | VGG, University of Oxford | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), metadata | [Paper](https://arxiv.org/abs/1706.08612) |
| [**VoiceCodeBench**](https://huggingface.co/datasets/besimple-ai/voice-code-bench)<br/>Evaluating Exact Structured-Token Recovery in ASR | All 300 recordings, 1,482 names, links, commands, and numbers. | BeSimple AI | [VoiceCodeBench License](https://huggingface.co/datasets/besimple-ai/voice-code-bench/blob/main/LICENSE) | [Paper](https://arxiv.org/abs/2608.28916) |
| [**AASR-Bench**](https://huggingface.co/datasets/Andrew0425/AASR-Bench)<br/>Bilingual benchmark for spoken-language cleanup | All 917 clips: 510 Chinese, 407 English. | Andrew0425 (Hugging Face) | no license stated by the publisher | — |

<!-- /bench -->

VoiceCodeBench audio may not be used for voice cloning.

## Retesting

Large datasets are sampled by fixed rules. [decks/](./decks) lists the sentence ids used for each row. Get the audio from the dataset's own page, linked above. No audio or transcripts are redistributed here.
