# Codex Review Action

**把 Codex 请进 Pull Request，让它在合并前先挑一遍刺。**

一个可以直接写进 GitHub Actions 的组合 Action：读取当前 PR 的 diff，让 [Codex CLI](https://github.com/openai/codex) 在只读沙箱里检查变更，把结果整理成结构化发现，再以一条评论发回 PR。发现的问题越具体越好；没把握的、纯风格的、PR 之前就有的问题不报。

[作者小站 130220.top](https://130220.top/) · GitHub [@hty130220](https://github.com/hty130220) · 联系 [hty5201111@gmail.com](mailto:hty5201111@gmail.com)

![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square)
![Website](https://img.shields.io/badge/website-130220.top-FF6B4A?style=flat-square)

## 它做什么

- **只审这个 PR**：比较 merge base 与当前检出的 HEAD，只把本次变更加进提示词，并让 Codex 忽略改动之前就存在的问题。
- **只读审查**：固定使用 `codex exec --sandbox read-only --ephemeral`，不允许它改仓库文件；脚本自身也不执行被审查的代码或测试。
- **结构化结果**：通过 `--output-schema` 要求返回 `{summary, findings[]}`，每条包含严重度、标题、文件、行号、说明。
- **发回 PR**：把发现渲染成评论；同一机器人再次运行时更新原评论，而不是刷一堆重复消息。
- **可控的门槛**：默认只评论不拦合并；设置 `fail-on-severity: high` 后，出现高或严重问题会让这一步失败。
- **可调的思考力度**：`reasoning-effort: auto`（默认）给小改动分配 `medium`，大改动、多文件或发生截断时升到 `high`；也可以显式指定 Codex 支持的档位。
- **更聪明的预算**：diff 超长时先跳过锁文件和生成物，再把字符额度公平分给其余文件；能完整放下就不截断，截断标记的预留额度会重新分配，严格不超过预算。提示词会点名被排除、被部分截断、整份省略以及重命名/复制的两侧路径。固定只读回查规则放在可信审查说明里，使用 PR 的实际 merge-base，并通过 `--literal-pathspecs` 查询；重命名同时带新旧路径，已删除或修改前的代码也能从 Git 取回。
- **保守的上限**：限制发现数量、diff 长度和运行时间，避免大 PR 失控。
- **零 Python 依赖**：运行脚本只用标准库，不需要 `pip install`。

## 快速开始

在目标仓库里新建 `.github/workflows/codex-review.yml`：

```yaml
name: Codex Review

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

permissions:
  contents: read
  pull-requests: write
  issues: write

jobs:
  codex-review:
    if: github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    steps:
      - name: Checkout pull request with history
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
          persist-credentials: false

      - name: Codex review
        id: codex
        uses: hty130220/codex-review-action@v1
        with:
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          # model: your-model-name       # 可选；不填用 Codex CLI 默认模型
          # reasoning-effort: auto       # 小改动 medium、复杂改动 high；也可固定 low/medium/high 等
          language: zh-CN
          # focus: security, concurrency, data integrity
          # fail-on-severity: high
```

在仓库的 **Settings → Secrets and variables → Actions** 新建 `OPENAI_API_KEY`。Action 使用 OpenAI API 的密钥，和 ChatGPT 网页订阅是两套计费；目前没有密钥时会在日志里直接报 `OPENAI_API_KEY is empty`，不会偷偷退回别的账号。

想先只测试不写评论，可传 `post-comment: "false"`。想看到结果，查看 `steps.codex.outputs.findings-count`、`highest-severity`、`summary`，或者打开 PR 评论。

## 一次审查长什么样

PR 里会出现一条带隐藏标记的评论，形如：

```markdown
## 🤖 Codex 审查

这次改动补上了路径解析的边界，但有一个可能导致错误文件被读取的问题。

### 发现

#### 🟠 高 · 相对路径可以越过工作目录

**位置:** `src/loader.py:42`

当 `name` 以 `..` 开头时只会拼接路径，没有在解析后检查它仍位于根目录内，攻击者可以用 `../../config` 读到目录外的文件。建议先 `resolve()` 再检查 `is_relative_to(root)`。
```

行号是统一 diff 新文件一侧的行号。模型偶尔可能给出不准确的行号，发现本身也请把它当审查线索而不是最终结论。

## 输入参数

| 输入 | 默认值 | 说明 |
|---|---|---|
| `openai-api-key` | 必填 | 传给 Codex CLI 的 OpenAI API 密钥；放仓库 Secret，不要明文写进 workflow。 |
| `github-token` | `${{ github.token }}` | 用来创建或更新 PR 评论。 |
| `model` | 空 | 传给 `codex exec --model`；空表示沿用 CLI 默认。 |
| `reasoning-effort` | `auto` | `auto` / `none` / `minimal` / `low` / `medium` / `high` / `xhigh` / `max`。`auto` 在原始 diff ≤12000 字符、展示文件 ≤4 个且未被截断或排除时用 `medium`，否则用 `high`。映射为 Codex 的 `model_reasoning_effort` 配置。 |
| `language` | `zh-CN` | 摘要和发现的自然语言，例如 `en`、`zh-CN`。评论的固定标题也随中英文切换。 |
| `focus` | 空 | 可选的审查侧重点，如 `security, concurrency`；最多 500 字。 |
| `max-findings` | `8` | 最多发几条发现，范围 1–20。 |
| `max-diff-chars` | `80000` | 送给模型的 diff 字符预算，范围 4000–300000。小 diff 原样发送；超预算时先排除锁文件/生成物，若剩余源码能完整放下就全部保留；否则在硬上限内公平分配，必要时整份省略部分文件。提示词与 diff 会标明排除、部分截断或整份省略的文件。 |
| `timeout-seconds` | `900` | Codex CLI 进程超时，范围 30–3600 秒。 |
| `fail-on-severity` | `none` | `none` / `low` / `medium` / `high` / `critical`；最高严重度达到门槛时步骤返回失败。 |
| `post-comment` | `true` | 是否把评论发到 PR。设为 false 时只输出结果并在日志里打印。 |
| `update-existing-comment` | `true` | 优先修改同一机器人之前发过的、带标记的评论。 |
| `codex-version` | `0.173.0` | `npm install -g @openai/codex@<version>` 的版本。升级前建议先看 Codex CLI 参数是否变化。 |

## 输出

| 输出 | 说明 |
|---|---|
| `findings-count` | 归一化后的发现数量。 |
| `highest-severity` | 最高等级：`critical` / `high` / `medium` / `low`，没有发现时为 `none`。 |
| `comment-url` | 创建或更新后的评论地址。 |
| `summary` | 模型写的一小段总结，可多行。 |

## 工作流程

1. GitHub 在 `pull_request` 事件触发 workflow；事件 JSON 给出 PR 编号、base SHA、head SHA、标题和正文。
2. Action 通过 npm 安装固定版本的 `@openai/codex`，随后运行 `scripts/codex_review.py`。
3. 脚本先确认 base commit 在本地历史里，再执行 `git diff <base>...HEAD`，拿到统一 diff；建议 `fetch-depth: 0` 就是为此。
4. 如果 diff 超过预算，脚本优先跳过常见锁文件、依赖目录和生成产物（重命名只有新旧两侧都属于低信号时才跳过）；剩余源码放得下就完整保留，否则把额度公平分给其余文件。小文件保持完整，已截断文件留下的标记额度会回收到额度池，极端多文件时整份省略放不下的文件并列出数量。最终 diff 严格不超过预算；提示词在可信的审查规则区给出基于实际 merge-base 的只读回查命令，覆盖重命名/复制、已删除文件和修改前的代码。
5. 脚本按 `reasoning-effort` 与 diff 复杂度决定本次推理力度，把 PR 标题、正文和 diff 标为**不可信数据**，并规定只报本次引入、可验证的具体问题。
6. Codex CLI 以只读沙箱、临时会话、无颜色输出运行；完整提示词经标准输入传入，避免超长 diff 或文件名触碰系统命令行参数上限；最后一条消息写入临时目录的 JSON 文件，并用 JSON Schema 约束结构。
7. 脚本校验并整理结果，按严重度排序，限制数量和长度，转义 HTML 后生成 Markdown。
8. 用 GitHub REST API 找到这个机器人带 `<!-- codex-review-action -->` 标记的旧评论并 PATCH，或者 POST 新评论。最后写入输出；若达到失败门槛则退出 1。

## 安全与边界

- **不要把 `pull_request_target` 当默认触发器。** 这个事件可以拿到写权限和 Secret，但如果随后检出并执行 PR 代码，攻击者就能偷密钥。本项目只按 `pull_request` 设计。
- **来自 fork 的 PR 通常拿不到仓库 Secrets，令牌也是只读。** GitHub 这样保护仓库所有者，本 Action 不会绕过这个限制。对 fork PR 可以设 `post-comment: "false"` 并接受可能在取密钥前就失败；需要评论时由维护者审核后在自己的可信分支上运行。
- **提示词注入仍存在。** diff 或仓库里的注释可以让模型说坏话，所以输入被明确包为不可信数据、输出转义 HTML，Codex 也不能改文件。但这不保证模型不会被误导；评论只作辅助信息，不批准、不合并 PR。
- **密钥隔离。** `OPENAI_API_KEY` 只交给 Codex CLI；调用子进程前移除 `GITHUB_TOKEN`、`GH_TOKEN`、Actions OIDC 令牌、写入输出文件的环境变量及本 Action 的配置变量。GitHub Token 只留在 Python 进程里用于发评论。检出步骤还必须设置 `persist-credentials: false`，避免 Token 被写进 `.git/config`；脚本发现残留的 `extraheader` 时会直接拒绝调用 Codex。
- **不要给不需要的权限。** 示例只申请 `contents: read` 和评论所需的 `pull-requests: write` / `issues: write`。`openai-api-key` 也请用单独、限额的 API key。
- **诊断日志不含密钥。** Codex 的进度输出由子进程捕获；失败时只显示末尾诊断。开启 `CODEX_REVIEW_DEBUG=1` 会打印 Python traceback，但不会打印请求头。

## 本地开发与测试

测试完全离线，用 mock 的 Codex 输出和假的 GitHub transport，不花 API 额度，也不写你的 GitHub：

```bash
python3 -m unittest discover -s tests -v
```

想在本机直接试脚本（需要先装 `@openai/codex`，并准备一个带 PR 变更的 git 仓库）时，可参考这些环境变量：

```bash
export GITHUB_EVENT_NAME=pull_request
export GITHUB_EVENT_PATH=/path/to/event.json
export GITHUB_REPOSITORY=owner/repo
export GITHUB_WORKSPACE=/path/to/repo
export OPENAI_API_KEY=sk-...
export CODEX_REVIEW_POST_COMMENT=false
python3 scripts/codex_review.py
```

普通本地代码审查也可以直接用另一个开源项目 [Codex Relay](https://github.com/hty130220/codex-relay)；本仓库专注 PR 自动化。

## 目录

```text
codex-review-action/
├── .github/workflows/ci.yml   # Python 3.9–3.13 离线单测
├── action.yml                 # GitHub Action 入口
├── scripts/codex_review.py    # 审查、格式化和 GitHub 评论发布
├── tests/test_codex_review.py # 离线单元测试
├── README.md
└── LICENSE
```

## 许可

[MIT](LICENSE) © 2026 hty130220。随便用、改、商用，保留许可和版权声明即可。
