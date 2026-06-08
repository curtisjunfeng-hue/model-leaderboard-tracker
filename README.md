# AI模型榜单每日监控系统

这个仓库是一个**零服务器**的自动化模型榜单监控系统：

- 每天自动抓取 **LMArena / Text Arena / Overall** Top20
- 每天自动抓取 **Artificial Analysis / Intelligence Index** Top20
- 自动统计：
  - 最新Top20模型
  - 每日排名变化
  - 前五名模型分别在第1/2/3/4/5名停留了多少个快照日
  - 当前连续停留天数
- 自动生成可交互网页：`public/index.html`
- 自动生成可下载数据库：CSV + SQLite
- 不需要自有云服务器：使用 GitHub Actions 定时任务 + GitHub Pages 静态托管

---

## 1. 数据源与抓取策略

### LMArena

优先使用官方 Hugging Face 数据集：

- Dataset: `lmarena-ai/leaderboard-dataset`
- Subset: `text_style_control`
- Split: `latest`
- Filter: `category == overall`
- 字段：`model_name`, `organization`, `license`, `rating`, `rating_lower`, `rating_upper`, `vote_count`, `rank`, `category`, `leaderboard_publish_date`

这比直接爬 `arena.ai` 前端页面更稳，因为官方数据集已经暴露结构化历史与最新数据。

### Artificial Analysis

系统支持两种方式：

1. **推荐：官方API**
   - 保存 `AA_API_KEY` 到 GitHub Actions Secret。
   - 脚本会调用 `https://artificialanalysis.ai/api/v2/data/llms/models`。

2. **备用：公开页面解析**
   - 如果没有 `AA_API_KEY`，会尝试解析 `https://artificialanalysis.ai/leaderboards/models` 的公开页面。
   - 这能让系统开箱即跑，但长期稳定性弱于官方API。

---

## 2. 一次性部署步骤

### Step 1：新建 GitHub 仓库

在 GitHub 新建一个空仓库，例如：

```text
model-leaderboard-tracker
```

### Step 2：上传本仓库全部文件

把这个zip解压后的所有文件上传到仓库根目录。

### Step 3：开启 GitHub Pages

进入：

```text
Settings -> Pages -> Build and deployment -> Source -> GitHub Actions
```

保存。

### Step 4：手动跑第一次任务

进入：

```text
Actions -> Daily AI leaderboard tracker -> Run workflow
```

首次运行后，页面会部署到：

```text
https://<你的GitHub用户名>.github.io/<仓库名>/
```

### Step 5：可选，配置 Artificial Analysis API Key

如果你希望 Artificial Analysis 更稳：

```text
Settings -> Secrets and variables -> Actions -> New repository secret
Name: AA_API_KEY
Value: 你的 Artificial Analysis API key
```

没有这个Key也能先跑，系统会使用公开页面解析作为fallback。

---

## 3. 本地预览

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m src.run_daily
python -m http.server 8000 -d public
```

打开：

```text
http://localhost:8000
```

如果只是想预览页面布局，可以运行：

```bash
python -m src.seed_sample_data
python -m http.server 8000 -d public
```

---

## 4. 生成的数据文件

| 文件 | 用途 |
|---|---|
| `public/data/summary.json` | Dashboard直接读取的轻量摘要 |
| `public/data/top20_latest.csv` | 最新Top20榜单 |
| `public/data/top5_stays.csv` | 前五名排位停留天数统计 |
| `public/data/ranking_timeseries.csv` | 完整历史时间序列 |
| `public/data/leaderboard_history.sqlite` | SQLite数据库，可下载分析 |
| `public/data/snapshots/YYYY-MM-DD/*.json` | 每日原始快照 |

---

## 5. 口径说明

### “停留多少天”如何计算？

这里的“天”是**系统成功抓取并保存快照的日期数**。例如某模型在10个每日快照里有7次位于第1名，则 `days_at_rank_slot = 7`。

由于不同榜单并不一定每天都发布新榜单，系统同时保存：

- `snapshot_date`：我们每天抓取的日期
- `source_publish_date`：源榜单自身标注的发布日期；LMArena官方数据集提供该字段

因此你可以区分：

- “我们观察到它连续多少天处于第几名”
- “榜单源自身最近一次发布时间是什么”

### “排名变化”如何计算？

`rank_delta = previous_rank - current_rank`：

- `+1`：上升1名
- `-2`：下降2名
- `NEW`：第一次进入本系统历史样本

---

## 6. 稳健性设计

- **幂等写入**：同一天重复运行会覆盖当天同名快照，不会重复计数。
- **保留历史**：每日快照保存到 `public/data/snapshots/YYYY-MM-DD/`，不会回写修改历史日期。
- **源级容错**：一个源失败不会阻断另一个源，除非使用 `--strict`。
- **官方优先**：LMArena使用官方HF数据集；Artificial Analysis优先API，页面解析仅fallback。
- **质量报警**：如果最新Top20不足20条、排名不连续、抓取失败，Dashboard会展示提示。
- **可导出**：CSV适合Excel，SQLite适合长期分析。

---

## 7. 常见问题

### 我没有服务器，能不能长期运行？

可以。GitHub Actions 会每天自动执行；GitHub Pages 托管静态网页，不需要你买服务器。

### GitHub Actions 免费吗？

公开仓库通常足够免费使用；私有仓库有免费额度。这个任务每天一次，资源消耗很低。

### 没有 Artificial Analysis API Key 可以吗？

可以先跑。长期严谨监控建议申请免费API Key，因为官方API比页面HTML稳定。

### 能不能增加更多榜单？

可以，在 `src/scrapers/` 添加新抓取器，并把函数加入 `src/run_daily.py` 的 `FETCHERS`。


---

## 8. 严格校验版说明

当前工作流使用更严格的运行方式：

```bash
python -m src.run_daily --strict
python scripts/validate_outputs.py --snapshot-date "$(date -u +%F)"
```

这意味着：

- 任一核心数据源抓取失败，GitHub Actions 会直接失败，不会假装更新成功。
- 生成后会校验 `summary.json`、CSV、SQLite 是否存在且行数达标。
- 首次真实运行建议配置 `AA_API_KEY`，否则 Artificial Analysis 的公开页面解析可能受前端结构或反爬影响而失败。

安全提醒：不要把 GitHub 密码、Personal Access Token 或 API Key 粘贴到聊天窗口。请在 GitHub 的 `Settings -> Secrets and variables -> Actions` 里保存密钥。
