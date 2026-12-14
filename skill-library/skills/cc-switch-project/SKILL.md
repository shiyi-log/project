---
name: cc-switch-project
description: 维护 CC Switch 的 Django 代理桥，定位和修改请求转发、额度保留、渠道选择、流式响应、用量记录及其测试。适用于含 cc_switch/settings.py 和 bridge/views.py 的 Python 仓库，不适用于同名桌面客户端或独立管理台。
---

# CC Switch 代理桥

先对照 `pyproject.toml` 中的 `cc-switch`、`cc_switch/urls.py` 和 `bridge/urls.py` 确定项目。用 `git status --short --branch`、`git rev-parse HEAD` 和相关文件的差异区分工作区、提交和目标版本。复现已发布问题时核对目标提交的实现与配置，保留工作区其他改动。下列路径和行为是定位线索，具体以目标版本为准。

## 从现象追到代码

| 现象 | 优先核对 | 回归测试（相对 `bridge/tests/`） |
| --- | --- | --- |
| 请求走错协议、普通响应异常 | `bridge/views.py` 的 `proxy`、`_protocols_for_path`、`_send`，再看 `bridge/upstream.py` 和 `bridge/http_client.py` | `test_proxy.py`、`test_upstream.py` |
| 额度未更新、账户提前退出 | `bridge/models.py` 的 `Account`、`UsageWindow`，按来源检查 `bridge/quotas.py`、`bridge/official.py`、`bridge/probe.py` | `test_quota.py`、`test_official.py`、`test_probe.py` |
| 主渠道顺序异常、并发卡住、切换慢 | `bridge/quotas.py` 的 `_candidates`、`reserve_next_account`、`release_account` 和 `bridge/metrics.py` 的组内排序 | `test_quota.py`、`test_metrics.py`、`test_proxy.py` |
| 流被截断、首字延迟高、用量或金额不对 | `_success`、`_buffer_stream`、`_peek_stream`、`_finalize_stream` 与 `SSEUsageParser`、`calculate_cost`、`_record` | `test_proxy.py`、`test_official.py`、`test_upstream.py` |
| 本地记录和客户端统计不同 | 分别核对 Django 的 `RequestLog` 与 `bridge/ccswitch.py` 的异步镜像；管理页另查 `bridge/admin.py` | `test_ccswitch.py`、`test_proxy.py` |

## 改动时保留的业务边界

- **协议与输出模式**　区分 `/v1/messages`、`/v1/responses`、`/v1/chat/completions` 的候选协议，再检查请求是否要求流式输出。官方 Codex 渠道只处理流式请求，非流式分支另有排除逻辑。协议、账户层级和额度模式是三个不同字段。
- **额度与排序**　先复核 `relevant_windows()` 选中的窗口及其最大利用率。启用额度约束时，硬线按 `max(0, 1 - reserve_ratio - safety_margin)` 计算，达到即退出；官方软线影响回退顺序。官方窗口缺失与已知用量为零要分别测。用固定时间和可重复的评分输入核对候选组、主渠道让位条件及组内排序。调整评分无法让已被过滤的账户重新入选。
- **并发与重试**　核对每次预占在成功、异常、取消和流结束时只释放一次。保持总尝试次数和时间预算的约束。区分临时模型限制、账户冷却和硬额度，切换轮次时逐项验证。测试至少观察实际选中的渠道、上游调用次数和最终 `inflight`。
- **流与记账**　区分收到响应头、第一段有效内容和完整结束。官方 Codex 流可能标成 JSON，需核对完成事件；其他流看预读后能否连续交付。模拟首段前断流、已输出后断流和正常结束，断言输出顺序、完成状态和用量记录，防止已输出的内容被重放或重复计费。
- **配置变化**　以 `cc_switch/settings.py` 的环境变量映射和模型中已保存的值为准。变更默认值时分别验证新旧记录，核对 `.env.example` 和 README，模型变更另查迁移。

## 隔离验证

设置模块会加载项目根目录的 `.env`，客户端镜像与 Django 还使用不同的数据库。用独立临时源码目录和干净的测试环境。验证提交时可用 `git archive` 导出对应版本，验证未提交改动时把相关当前文件和新增测试同步进去，核对删除项。不要复制真实配置、数据库、用户目录或运行日志。使用临时用户目录、合成数据和已模拟的上游响应。不要启动守护进程或执行会影响实际账户的管理命令。

在临时源码根目录用以下命令复现 CI 检查，按改动选择测试模块。示例要求当前目录可写，且没有真实运行数据。

```bash
export DJANGO_DB_PATH="$PWD/test-bridge.sqlite3"
export BRIDGE_CC_SWITCH_DB_PATH="$PWD/test-mirror.sqlite3"
export BRIDGE_CC_SWITCH_MIRROR=0
uv sync --frozen
uv run --frozen python manage.py check
uv run --frozen pytest -q bridge/tests/test_quota.py bridge/tests/test_proxy.py
```

模型变化时加跑 `uv run --frozen python manage.py makemigrations --check --dry-run`。跨模块或需要全量回归时运行 `uv run --frozen pytest -q`。交付时说明验证版本、关键断言和未实测范围，区分模拟测试与真实渠道结果。仅健康检查通过无法证明流式请求完成或额度记账正确。
