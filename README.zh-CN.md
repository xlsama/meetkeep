<p align="center">
  <img src="screenshots/logo.png" alt="MeetKeep" width="96" height="96"/>
</p>

<h1 align="center">MeetKeep</h1>

<p align="center">
  <strong>开完会，就真的开完了。</strong><br/>
  Apple Silicon Mac 上的本地 AI 会议纪要工具。识别会议、本机转写、区分发言人并整理成清晰纪要——录音全程留在你的 Mac 上，从不上传。
</p>

<p align="center">
  <a href="https://meetkeep.app/zh/"><strong>meetkeep.app</strong></a>
  ·
  <a href="https://meetkeep.app/zh/pricing/">定价</a>
  ·
  <a href="https://meetkeep.app/zh/use-cases/">用法</a>
  ·
  <a href="https://meetkeep.app/zh/benchmarks/">准确率评测</a>
  ·
  <a href="https://meetkeep.app/zh/compare/">产品对比</a>
  ·
  <a href="https://meetkeep.app/zh/changelog/">更新日志</a>
  ·
  <a href="https://github.com/xlsama/meetkeep/issues">Issues</a>
  ·
  <a href="./README.md">English</a>
</p>

---

<img src="screenshots/zh-hero.webp" alt="MeetKeep 会议详情：左侧逐字转写，右侧 AI 纪要" width="100%"/>

## 功能

* **识别会议，一点就录** — 你一进会 MeetKeep 就提示，点一下开录；散会约 10 秒后自动停止并开始转写，全程没有机器人进会。
* **本机离线转写** — 在 Apple Silicon 上本地运行，支持中文、英文、中英混说，以及日、韩、越南、德、法、西、意、葡、荷、波兰、希腊语，字级时间戳直接对齐音频。
* **能直接用的纪要** — 整理出结论、负责人、截止时间和未决事项。点任意一行就能直接回听原声，也能生成一页可视化摘要，直接发进群聊或周报。
* **跨会议认人** — 自动区分每位发言人，面对面单麦录音同样支持；录过一次声纹，之后的会议就能自动标出名字。
* **按需录制，支持导入** — 支持仅麦克风、麦克风 + 会议应用、麦克风 + 系统音频三种录制方式，也可以直接导入已有音视频文件。
* **全局语音听写** — 在任意输入框按住右 `⌘` 说话、松开出字。自动锁定你的声音屏蔽旁人干扰，复用会议里积累的人名和专业词汇，可选开启 AI 润色去掉口语词。
* **接入 AI Agent** — 内置 `meetkeep` 命令行与 Agent Skill，一键安装给 Claude Code、Codex，让 Agent 直接检索你的历史会议。
* **检索与导出** — 跨会议全文搜索，支持导出 Markdown、TXT 或音频。
* **原生 macOS 应用** — 用 Swift 与 AppKit 原生编写，专为 Apple Silicon 优化。

## 支持的会议软件

<table>
  <tr>
    <td align="center" width="128"><img src="screenshots/platforms/zoom.svg" width="28" height="28" alt="Zoom"/><br/><small>Zoom</small></td>
    <td align="center" width="128"><img src="screenshots/platforms/teams.svg" width="28" height="28" alt="Microsoft Teams"/><br/><small>Microsoft&nbsp;Teams</small></td>
    <td align="center" width="128"><img src="screenshots/platforms/meet.svg" width="28" height="28" alt="Google Meet"/><br/><small>Google&nbsp;Meet</small></td>
    <td align="center" width="128"><img src="screenshots/platforms/slack.svg" width="28" height="28" alt="Slack Huddles"/><br/><small>Slack&nbsp;Huddles</small></td>
    <td align="center" width="128"><img src="screenshots/platforms/tencent.svg" width="28" height="28" alt="腾讯会议"/><br/><small>腾讯会议</small></td>
    <td align="center" width="128"><img src="screenshots/platforms/feishu.svg" width="28" height="28" alt="飞书"/><br/><small>飞书</small></td>
    <td align="center" width="128"><img src="screenshots/platforms/dingtalk.svg" width="28" height="28" alt="钉钉"/><br/><small>钉钉</small></td>
  </tr>
</table>

进会自动识别，点一下开录；其他会议软件、浏览器通话或线下面对面讨论，也可以用系统音频加麦克风照常录制和整理。

## 准确率评测

用公开数据集和人工转写稿，在一台 Mac（Apple M1 Max，32 GB）上测。错误率越低越好，成绩差的也列出来。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bench/charts/transcription-zh-dark.svg"/>
  <img src="bench/charts/transcription-zh-light.svg" alt="各场景识别错误率，MeetKeep 和 Whisper large-v3" width="840"/>
</picture>

<!-- bench:summary -->

| 项目 | 结果 | 测试数据 |
| --- | --- | --- |
| 中文会议 | 字错率 **3.4%**（各自的麦克风），9.3%（会议室远场） | [AliMeeting](https://www.openslr.org/119/)、[AISHELL-4](https://www.openslr.org/111/) |
| 英文会议 | 词错率 **7.0%**（各自的麦克风），18.5%（会议室远场） | [AMI](https://groups.inf.ed.ac.uk/ami/corpus/) |
| 中英混说 | 混合错误率 **11.0%** | [ASCEND](https://huggingface.co/datasets/CAiRE/ASCEND) |
| 区分说话人 | **98.6%** 的句子归对了人 | [AliMeeting](https://www.openslr.org/119/)、[AISHELL-4](https://www.openslr.org/111/)、[AMI](https://groups.inf.ed.ac.uk/ami/corpus/)：45 场会议，16,720 句 |
| 声纹认人 | 不同的人被认成同一人：中文 **0.0309%**，英文 0.0012% | [CN-Celeb](https://www.openslr.org/82/)、[VoxCeleb1](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/vox1.html) |
| 听写 | 人名、网址、命令、数字写对 **89.6%** | [VoiceCodeBench](https://huggingface.co/datasets/besimple-ai/voice-code-bench) |

<!-- /bench -->

Whisper large-v3 是我们用同一批音频、同一套打分自己跑的。这不是全行业排名，公开榜上有更低的成绩。

完整表格、测试方法和抽样清单：[bench/](./bench/README.zh-CN.md) · [meetkeep.app/zh/benchmarks](https://meetkeep.app/zh/benchmarks/)

## 隐私

录音、转写与说话人识别全在本机完成，音频从不上传，也没有机器人进会。除以下五种情况外，MeetKeep 不会发起网络请求：

1. **许可证管理** — 激活、续期与解绑
2. **检查更新** — 查询是否有新版本
3. **下载语音模型** — 从我们自己的服务器下载，按时区选美国或亚太
4. **匿名使用统计** — 只记录功能使用与成功/失败次数，不含录音、转写或文件名，可在「设置 › 隐私与数据」随时关闭
5. **你自己接的 AI 服务** — 可选。接入后，生成纪要和润色听写时，文字从这台 Mac 直接发给你选的服务商，不经过我们的服务器

查看[完整隐私政策](https://meetkeep.app/zh/privacy/)。

## 下载与定价

* **[下载 Mac 版](https://meetkeep.app/zh/)** — 需要 macOS 15+ 与 Apple Silicon。
* **7 天免费试用**，免注册不绑卡；之后 **[$59 一次买断](https://meetkeep.app/zh/pricing/)**，可用于 2 台 Mac，终身免费更新，无订阅费。AI 纪要用你自己的 API Key，App 里一键打开服务商的创建页。

## 问题反馈

本仓库用于 [Bug 反馈与提问](https://github.com/xlsama/meetkeep/issues)。

提 Bug 时，附带以下信息能更快定位问题：

* MeetKeep 版本（设置 › 通用）与 macOS 版本
* 复现步骤、预期结果与实际表现
* 诊断包（设置 › 隐私与数据 › 导出诊断包…）
* 涉及转写或纪要时，请说明会议语言与大致时长

---

不想一边开会一边手忙脚乱记笔记，也不想把会议和录音上传到云端？[免费试用 MeetKeep 7 天](https://meetkeep.app/zh/)，免注册不绑卡——用着顺手再一次买断，没有订阅费。
