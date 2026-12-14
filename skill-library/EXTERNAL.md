# 外部技能清单

2026-12-14 对照当前会话记录。20 个插件共提供 59 项技能。按插件名在宿主中核对安装和启用状态，使用前检查所需的应用连接。版本用于追溯，实际可用性以当前环境为准。

| 插件 | 来源 | 版本 | 数量 | 技能名（调用时加插件名前缀） |
| --- | --- | --- | ---: | --- |
| `app-6982cfb482bc81918416ec35e7cc90e5` | `openai-curated-remote` | `1.4.0` | 1 | `shop` |
| `capture` | `openai-curated-remote` | `0.2.6` | 8 | `capture-demo-video`、`capture-screenshot`、`check-auto-capture`、`cirro-setup`、`create-demo-video`、`offer-pr-demo`、`plan-demo`、`share-demo-video` |
| `cloud-environment` | `openai-curated-remote` | `0.2.6` | 2 | `cloud-desktop`、`cloud-environment-runtime` |
| `codex-security` | `openai-curated-remote` | `0.1.34` | 20 | `assess-patch-risk`、`attack-path-analysis`、`check-skills`、`cloud-findings`、`deep-security-scan`、`define-security-policy`、`finding-discovery`、`fix-finding`、`propose-security-hardening`、`publish-findings`、`resolve-dependency-alert`、`security-diff-scan`、`security-scan`、`threat-model`、`threat-model-visualize`、`track-findings`、`triage-finding`、`validation`、`verify-fix`、`vulnerability-writeup` |
| `computer-history` | `openai-bundled` | `1.0.1002408` | 1 | `computer-history` |
| `defense-factory` | `openai-curated-remote` | `0.1.17` | 1 | `codex-security-cloud` |
| `documents` | `openai-primary-runtime` | `26.1210.11222` | 1 | `documents` |
| `google-drive` | `openai-curated-remote` | `0.1.32` | 5 | `google-docs`、`google-drive`、`google-drive-comments`、`google-sheets`、`google-slides` |
| `health` | `openai-curated-remote` | `0.1.7` | 1 | `health` |
| `pages` | `openai-curated-remote` | `0.1.50` | 5 | `maintain-space`、`manage-schedules`、`organize-space`、`page-comments`、`write-page` |
| `pdf` | `openai-primary-runtime` | `26.1210.11222` | 1 | `pdf` |
| `plugin-management` | `openai-curated-remote` | `0.1.0` | 1 | `plugin-management` |
| `presentations` | `openai-primary-runtime` | `26.1210.11222` | 1 | `Presentations` |
| `sites` | `openai-curated-remote` | `1.2.5` | 2 | `sites`、`sites-remix` |
| `spreadsheets` | `openai-primary-runtime` | `26.1210.11222` | 2 | `excel-live-control`、`spreadsheets` |
| `template-creator` | `openai-primary-runtime` | `26.1210.11222` | 1 | `template-creator` |
| `video-tool` | `openai-curated-remote` | `0.3.5` | 1 | `video-understanding` |
| `visualize` | `openai-curated-remote` | `1.0.131` | 1 | `visualize` |
| `work-pets` | `openai-curated-remote` | `0.1.6` | 3 | `create-pet`、`pets`、`update-pet` |
| `write-like-me` | `openai-curated-remote` | `0.1.1` | 1 | `write-like-me` |

例如，使用 `google-drive:google-docs` 时需要对应插件和已连接的应用。仓库只记录插件来源、版本和技能名，未收录插件包、账号、连接配置或缓存。

## 其他内置项

磁盘中另有 `create-statusline`、`match-settings-to-the-task`、`review-agent`。盘点时会话没有列出这三项，单独登记，不计入已列出的内置技能数。
