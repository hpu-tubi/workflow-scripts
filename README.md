# workflow-scripts

日常工作流的小脚本。统一入口是 `hp-ninjia`，其余脚本由它转发。

| 命令 | 作用 |
|---|---|
| `hp-ninjia` | 清理本地 `patch*` / `release*` 分支 |
| `hp-ninjia watch ..` | 监听我的 PR 状态 (转发给 `pr-watch`) |
| `hp-ninjia exp ..` | 查看 Statsig 实验和结果 (转发给 `exp-watch`) |
| `hp-ninjia trackExpProgress ..` | 记录我**进行中**实验的结果进度，对比上次的变化 (转发给 `track-exp-progress`) |
| `hp-ninjia trackExpGraduate ..` | 记录当前 half **毕业**实验的成绩汇总，对照目标看进度 (转发给 `track-exp-graduate`) |

## 安装

`hp-ninjia` 通过软链接放进 PATH，`pr-watch` / `exp-watch` / `track-exp-progress` / `track-exp-graduate` 必须和它在同一目录，不要单独移走：

```bash
sudo ln -s /Users/hpu/puhuan/workflow-scripts/hp-ninjia /usr/local/bin/hp-ninjia
```

依赖: `git`、`jq`、`curl`；`pr-watch` 还需要已登录的 `gh`。

---

## hp-ninjia: 清理分支

在**当前目录所在的仓库**里，删除所有以 `patch` / `release` 开头的本地分支 (含 `release/xx/yy`)。只删本地分支，不动远程分支和 tag；当前所在分支会被跳过。

```bash
hp-ninjia        # 列出匹配分支, 确认后删除
hp-ninjia -y     # 跳过确认直接删除
hp-ninjia -n     # dry-run, 只列出不删除
```

某个分支删除失败时 (例如被其他 worktree 占用) 会继续处理其余分支，最后汇总失败项并以非 0 退出，可用 `git worktree list` 排查。

## hp-ninjia watch: 监听 PR

监听我作为作者的 PR，状态变化时发 macOS 通知：达到 N 个 approval、Request changes、Merged、Closed。首次运行只记录状态，不通知，状态文件在 `~/.cache/pr-watch/state.json`。

```bash
hp-ninjia watch                # 检查一次 (默认仓库 www)
hp-ninjia watch -r owner/www   # 指定仓库, 可重复
hp-ninjia watch -a 2           # approval 阈值, 默认 2
hp-ninjia watch -n             # dry-run, 只打印
```

## hp-ninjia exp: Statsig 实验

默认只看**我自己**、**进行中 (active)** 的实验，并显示每个实验组 vs Control 的 primary 指标结果。

```
● webott_ctv_short_form_v3  [active] Huan Pu · 开始 2026-11-17
  variant_6min vs Control  (25248 / 25119 用户, 数据截至 2026-12-10)
    revenue_unbudgeted  +1.4%   [-0.67%, +3.48%]  p=0.127  不显著
    tvt                 +1.84%  [-0.18%, +3.85%]  p=0.039  不显著 (多组校正后 α=0.025)
```

### 常用命令

```bash
hp-ninjia exp                    # 我进行中的实验和结果
hp-ninjia exp -u Shilpa          # 看同事的 (名字或邮箱, 子串匹配)
hp-ninjia exp -A                 # 看所有人的
hp-ninjia exp -g                 # 我已毕业的实验 (发布组 vs Control)
hp-ninjia exp -g -H 2026H2       # 上一个半年毕业的 (2026-01-01 ~ 2026-06-30)
hp-ninjia exp -g -H all          # 不限半年
hp-ninjia exp -g -k firetv -d 60 # 最近 60 天毕业、名字含 firetv 的
hp-ninjia exp -l                 # 只列清单, 不拉结果 (更快)
```

### 全部选项

| 选项 | 说明 |
|---|---|
| `-u 名字/邮箱` | 看某位同事的，可重复。不加则看我自己的 |
| `-A` | 看所有人的 |
| `-g` | 已毕业的实验：状态 `decision_made` 且有发布组 (`launchedGroupID`)，只显示发布组的结果 |
| `-H 2026H2` | 指定半年，见下方“半年规则”。`-g` 默认当前半年，`-H all` 不限 |
| `-s 状态` | 默认 `active`；可选 `setup` / `active` / `decision_made` / `experiment_stopped` / `abandoned` / `archived`，`all` 不过滤 |
| `-t tag` / `-T 团队` | 按 tag / 团队过滤，可重复 |
| `-k 关键词` | 实验名包含关键词，可重复 |
| `-d 天数` | 最近 N 天内 (`-g` 时按决策时间，否则按最近修改时间) |
| `-n 数量` | 只显示前 N 个 (按时间倒序) |
| `-a` | 同时显示 secondary 指标 |
| `-l` | 只列清单，不拉结果 |
| `-j` | 输出清单的原始 JSON |

### 半年规则 (H1 / H2)

按半年标记成绩，**7–12 月属于下一年的 H1，1–6 月属于当年的 H2**：

| 半年 | 区间 |
|---|---|
| 2027H1 | 2026-07-01 ~ 2026-12-31 |
| 2026H2 | 2026-01-01 ~ 2026-06-30 |

`-g` 不带 `-H` 也不带 `-d` 时，默认只看**当前半年**内毕业（按决策时间）的实验；输出开头会标明区间，如 `区间: 2027H1 2026-07-01 ~ 2026-12-31`。`-H` 不加 `-g` 时，按最近修改时间过滤。

### 汇总

拉结果后，末尾会按指标汇总各实验的**预估全站影响**（Statsig 的 `projectedRelativeToplineImpact`，即该实验全量上线后对整个站点该指标的预估相对变化）：

```
═ 汇总  (预估对全站指标的影响 projectedRelativeToplineImpact 之和)
指标                实验数  合计     调整后 Σ×(1-p)  仅显著 (p<α)
tvt                 9       +0.428%  +0.42%          +0.37% (3 个)
  · tvt 最大单项: webott_major_improve_pause_animation_edge_cases_v0 +0.28%
```

- **单位**：`projectedRelativeToplineImpact` 本身已是百分比单位（API 返回 0.294 就是 +0.294%），脚本直接显示，不再乘 100。
- **合计**：所有实验直接相加，不论是否显著。口径和 `databrick-cursor-helper/get_statsig_experiments.js` 一致。
- **调整后**：每个实验乘以 `(1 - pValue)` 再相加，降低不显著实验的权重。
- **仅显著**：只加 `p < α` 的实验。
- **最大单项**：贡献绝对值最大的实验，用来判断合计是否被个别实验撑起来。
- 汇总是各实验预估值的简单相加，没有考虑实验之间重叠 / 互相影响，更适合做半年成绩的粗略总览，不是精确的叠加收益。
- 毕业实验每个只取发布组。非 `-g` 模式下，只统计只有 1 个实验组的实验，多组实验会注明未计入的数量，避免重复累加。
- `-l`（只列清单）不拉结果，所以没有汇总。

### 怎么识别"我"

按顺序：环境变量 `EXP_WATCH_ME="名字,邮箱"` → `git config --global` 的 `user.email` 和 `user.name`。

### 配置 (API Key)

不会复制 key，按顺序读取：

1. 环境变量 `STATSIG_CONSOLE_API_KEY` (可选 `STATSIG_API_VERSION` / `STATSIG_BASE_URL` / `STATSIG_TEAM_ID`)
2. 配置文件 `$STATSIG_CONFIG`，默认 `~/puhuan/databrick-cursor-helper/statsig.yaml`，读取其中 `statsig.console_api_key` / `api_version` / `base_url` / `team_id`

### 结果怎么读

- **显著**：`pValue < adjustedAlpha` (多组实验已校正，没有则用 0.05)。绿色 = 朝期望方向显著，红色 = 反方向显著。
- **p < 0.05 但没过校正线**：标注"不显著 (多组校正后 α=…)"。
- **置信区间含 0 的显著结果**：标注"谨慎"，常见于刚开始、样本量小的实验。
- **对照组均值为 0**：显示"对照组为 0, 不可比"，避免出现 `+1e+20%`。
- 显著性只按 p 值判断，没有用 Statsig 页面的序贯检验，个别实验可能与页面不完全一致。

### 已知限制

- 每次运行都会分页拉取完整的实验列表，列清单也要 20–30 秒；全量拉结果约 40 秒。用 `-u` / `-k` / `-n` 缩小范围会快一些。
- 结果请求并行度为 6，避免触发 Statsig Console API 限流。

## hp-ninjia trackExpProgress: 进行中实验的结果进度

查询我**进行中 (active)** 的实验，显示每个实验组 vs Control 的 primary 指标，并和**上一次记录**对比变化，然后追加一条快照。适合每天跑一次，看实验结果走势和有没有出现值得关注的变化。

```
● webott_firetv_hls_high_chrome_version_build_v0  · 第 6 天
  Test vs Control  (152727 / 152387 用户, 数据截至 2026-12-14)  较上次 +62727 用户
    tvt                +0.42%  [-0.39%, +1.22%]  p=0.312  不显著  Δ+0.32% · p -0.588
    revenue_unbudgeted ...                                  ⚠ 不再显著

═ 较上次的变化
  · 🆕 转为显著: <实验> / <组> / <指标>
  · ⚠ 不再显著: ...
  · 已离开进行中 (结束/毕业): <实验>  → hp-ninjia exp -s all -k <实验>
  · 新开始: <实验>
```

```bash
hp-ninjia trackExpProgress              # 查询、对比上次、并记录
hp-ninjia trackExpProgress -k firetv    # 只看名字含关键词的 (注意: 只会对这些实验记录)
hp-ninjia trackExpProgress -n           # 只查看, 不写记录
hp-ninjia trackExpProgress -l           # 查看历史记录
```

- 每个实验显示运行天数、两组用户数及较上次的增量；每个指标显示变化百分比、置信区间、p 值，以及较上次的 Δ（变化百分比的差、p 值的差）。
- 显著性按 `pValue < adjustedAlpha` 判断，绿色 = 朝期望方向显著，红色 = 反方向显著。
- 变化汇总会列出：**新转为显著**、**不再显著**、**已离开进行中**（结束或毕业，需要去看结论）、**新开始**。
- 记录追加到 `~/.local/share/hp-ninjia/progress.jsonl`（目录可用 `TRACK_DIR` 改），每次一行，包含每个实验、实验组、指标的结果。上一次记录用来做对比，所以相邻两次的间隔决定了"较上次"的含义。
- 刚开始、还没有数据的实验指标显示为 `-`，不参与对比。

## hp-ninjia trackExpGraduate: 半年毕业成绩与目标进度

汇总**我当前半年 (half) 毕业实验**的预估全站影响 (`projectedRelativeToplineImpact`，百分比单位)，对照每个半年的目标显示进度，并记录一条快照。数据来自 `hp-ninjia exp -g`，半年规则见上文。

```
📈 2027H1 毕业实验进度  (2026-07-01 ~ 2026-12-31) · 我的毕业实验 9 个

  tvt                  +0.428% / 0.5%  [█████████████████░░░] 85.6%  还差 0.072%
                       参考: 调整后 +0.420% · 仅显著 +0.370% · 9/9 个实验有数据
  revenue_unbudgeted   +0.433% / 0.5%  [█████████████████░░░] 86.6%  还差 0.067%
  win rate             18.75%  (9 毕业 / 48 创建)

较上次记录 (2026-12-10 18:00): tvt +0.05% · revenue_unbudgeted +0% · 新增毕业实验 1 个
```

```bash
hp-ninjia trackExpGraduate              # 查询当前半年, 显示进度并记录
hp-ninjia trackExpGraduate -H 2026H2    # 指定半年
hp-ninjia trackExpGraduate -t 0.5 -r 0.5  # 目标 (%), 默认 tvt 0.5 / revenue_unbudgeted 0.5
hp-ninjia trackExpGraduate -n           # 只看进度, 不写记录
hp-ninjia trackExpGraduate -l           # 查看历史记录 (可加 -H)
```

- **win rate** = 本 half 毕业实验数 ÷ 本 half 创建的实验总数。毕业按决策时间、创建按创建时间 (`createdTime`) 落在本 half 内统计，创建的实验不分状态（进行中、放弃、归档等都算）。输出里会列出创建实验的状态分布；两个数不一定是同一批实验（比如上个 half 创建、本 half 才毕业的也算毕业）。win rate 暂无目标值，会记录并和上次对比。
- **进度**按"合计"计算 (各毕业实验直接相加，不论是否显著，与 `exp` 汇总口径一致)；"调整后"和"仅显著"只做参考。达到目标显示 `✅ 已达成`。
- **目标默认值**可用环境变量 `TRACK_GOAL_TVT` / `TRACK_GOAL_REVENUE` 修改。
- **记录**追加到 `~/.local/share/hp-ninjia/graduate.jsonl`（目录可用 `TRACK_DIR` 改），每次一行，包含时间、半年、目标、各指标合计 / 调整后 / 仅显著，以及每个毕业实验的贡献。下次运行会对比上一条同半年的记录，显示变化和新增毕业实验数。
- 每次运行都会查询 Statsig，大约 40 秒。
