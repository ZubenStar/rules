# AGENTS.md

`ZubenStar/rules` 的跨 Agent 入口。Claude Code、Codex、Cursor、Grok 等都读这份，不要再维护单独的 `CLAUDE.md` 正文。

本仓库只存个人自用的 **Mihomo / Clash rule-provider 规则集**，配套 `mihomo-panel`（`git@github.com:ZubenStar/mihomo-panel.git`）里的 `ChatGPT平台` / `Claude平台` 等策略组使用。规则不在这里改路由目标组名——组名由面板/客户端决定，本仓库只按**服务类别**维护域名清单。

## 每次改完必须更新文档

**新增 / 删除 / 改名规则集，或改了某个规则集的用途时，必须同轮同步：**

| 改了什么 | 必须更新 |
|----------|----------|
| 类别目录 `rulesets/<cat>/` 变更 | `README.md` 的 Structure 段 |
| 新增 / 删除任意规则集 | `index.yaml`（机器可读目录）追加 / 移除对应条目，且**保持 yaml 可解析** |
| 规则集用途 / 新增可见规则集合 | `README.md` 的 Available Rulesets 表格对应行 |
| 新增接入示例 | `examples/` 加文件，必要时同步 README |
| 所有改动 | `git status` 里核对，别留游离未登记的规则集 |

文档语言：中文或英文均可，与现有文件保持一致（`README.md` / `index.yaml` 目前是英文）。

## 项目

个人 Mihomo / Clash rule-provider 库。每个规则集是一个 `payload:` 清单文件，在客户端 / 面板里注册为 `RULE-SET`，绑到某个策略组。

远端仓库：`git@github.com:ZubenStar/rules.git`（origin 为 GitHub HTTPS）。

## 目录结构

```text
rulesets/
  apple/      Apple 服务与 Apple CDN
  game/       游戏平台 / 启动器 / 游戏专属服务
  streaming/  视频 / 音乐 / 直播流媒体
  ai/         AI 平台（ChatGPT/OpenAI、Claude/Anthropic）
  custom/     暂时没合适归属的个人规则
examples/      接入示例（rule-provider 注册 + rules 引用）
index.yaml    机器可读目录，登记每个 ruleset 的 name/category/behavior/format/path/description
```

## 规则集规范

- 文件名用**小写 kebab-case**：`app-store-download-direct.yaml`、`chatgpt.yaml`。
- 优先 `behavior: classical`（混合 / 可扩展清单）——现在所有规则集都是 classical。
- `format` 统一 `yaml`：文件顶层是 `payload:` 列表。
- 文件头部注释写明：用途、`behavior`/`format`、**权威来源 URL**（若规则是从公开清单抄来的，比如 dler-io AI Suite）、哪些域名是**刻意排除的**、想拆分到其它组时在哪加。
- `category` 必须与 `rulesets/<category>/` 目录名一致。

## 给现有 AI 拆分规则集改动的专项约定（重点）

`rulesets/ai/chatgpt.yaml` 与 `rulesets/ai/claude.yaml` 是从 dler-io AI Suite 拆出来的。维护要遵守：

- **来源权威**：域名只增不减时，优先对照 `https://cdn.jsdelivr.net/gh/dler-io/Rules@main/Clash/Provider/AI%20Suite.yaml` 的 ChatGPT / Claude 两段。**不要凭记忆瞎加未经验证的域名**——之前出现过我把 `oai 域名`/`lms2k.com` 这类自己想出来的加进去的坑。
- **别跟着的边界**：不要把 dler「ChatGPT API & CDN」那批 $DOMAIN 单条目（`js.stripe.com`、`challenges.cloudflare.com`、sentry、workos、azure blob 等）塞进 `chatgpt.yaml`。理由已写在文件头注释里。
- **要拆，把新域名并到对应文件的 `payload:` 里就行**，一份清单各自归队。

## 验证

每次提交前跑：

```bash
python3 -c "
import yaml
for f in ['index.yaml'] + __import__('glob').glob('rulesets/**/*.yaml', recursive=True) + __import__('glob').glob('examples/*.yaml'):
    yaml.safe_load(open(f)); print('OK', f)
"
```

目标：所有 yaml 都能被解析，`index.yaml` 里登记的 `path` 都真实存在。

## 提交约定

- 改动按「一个逻辑单位一个 commit」，比如 `feat(ai): split ChatGPT/Claude rulesets`、`docs(README): add ai category`。
- 分支是 `main`（无 PR 流程，直接提交，除非你自己想开分支）。
- 提交前 `git status` 确认没有游离的未登记文件，`index.yaml` 与 README 与规则集三处一致。