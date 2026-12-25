# quant-report-hub

## 用随仓数据生成第一份报告

在仓库根目录按 [Install](#install) 安装，使用锁定的 quant-lab 版本。
选择一个尚不存在的报告目录，依次生成并从原始输入复算。

```bash
python -m quant_report_hub.portfolio_attribution --input examples/portfolio_attribution.json --out reports/portfolio
python -m quant_report_hub.portfolio_attribution --input examples/portfolio_attribution.json --out reports/portfolio --verify
```

打开 `reports/portfolio/report.html`，用 `components.csv` 核对贡献明细。
[口径说明](docs/PORTFOLIO_ATTRIBUTION.md)解释如何保留未归因的净值差额。股票或期货价差绘图需要另外准备相应回测输出。

**Studio** 的四 ETF 周频研究模板 `etf-weekly-research` 使用 `QUANT_ETF_RECIPE` 指定的冻结配方，
通过 quant-pipeline 读取研究报告。此处的跨账户归因示例可独立运行，需单独提供输入。

多资产组合层新增[账户收益、现金/FX与风险归因桥接](docs/PORTFOLIO_ATTRIBUTION.md)：
原生现金与 M5 产物复用现有核验；其他资产以明确证据层级适配，NAV 差分保留为残差，
不同账户的外部资金与内部划转分别处理，并可读取事前协方差做 Euler 风险贡献。

研究可信度升级：接口、使用示例、验收及限制见 [11–20 使用说明](docs/RESEARCH_EVIDENCE.md)。

`0.5.0`在既有绘图与精确归因能力上增加只读研究看板、自动刷新、异常与账户摘要以及日报导出。它只读取经固定版本`quant-lab`
完整验证的`standard/v2`Parquet运行产物；检测到v2存在但hash、schema或血缘损坏时立即失败，绝不回退到v1。

Unified visualization hub consolidated from [`spread-backtest-viz`](https://github.com/PureSaber/spread-backtest-viz). The legacy repository contains only a deprecated compatibility shim pinned to this repository's validated commit and was archived read-only on 2026-09-05; new integrations must use `quant-report-hub` directly.

## Install

```bash
cd quant-report-hub
python -m venv .venv
.venv\Scripts\activate
python -m pip install --requirement requirements.lock
python -m pip check
python -m pip install --no-deps --no-build-isolation --editable .
python -m pip check
```

## 依赖与契约治理

`pyproject.toml`的`[tool.quant-workspace]`声明本仓库属于`reporting`层：消费
`standard/v2@2.0.0`和`puresaber.run-manifest@2.0.0`，并生产
`quant-report-hub.attribution-report@2.0`（独立报告目录中的`manifest.json`、
`attribution.csv`和`reconciliation.csv`）。`standard/v2`及其run manifest先由
`quant-lab`校验hash、schema和血缘，报告代码随后才读取Parquet；因此输入契约损坏不会降级为v1。

运行、开发和 editable 构建共用 [requirements.lock](requirements.lock)。
[pyproject.toml](pyproject.toml) 声明内部依赖，安装时按锁文件指定的提交加载 quant-lab。
CI 在 Python 3.10、3.11 和 3.12 上按锁安装依赖，再以 `--no-deps --no-build-isolation`
安装 editable 项目，前后各执行一次 `pip check`。

重建锁文件时，使用独立构建工具环境的uv按Python3.10生成通用锁，保留跨平台条件依赖
（exceptiongroup、tomli及其依赖）。本次使用uv0.12.22：

```bash
uv pip compile pyproject.toml requirements-build.in --extra dev --extra financial-data \
  --universal --python-version 3.10 --constraint requirements-constraints.txt \
  --index-url https://pypi.org/simple --output-file requirements.lock
```

`requirements-constraints.txt`只记录Python3.10—3.12共同解析所需的上界，不作为第二套
安装输入。锁生成后必须核对`quant-lab`实际解析至上述commit，并运行完整测试、`python scripts/check_coverage.py coverage.json`、
`pip check`及3.10/3.11/3.12 CI矩阵。全仓分支覆盖率门禁为80%，`attribution.py`承担归因、
对账和报告发布核心逻辑，其纯分支覆盖率门禁为90%。不得通过新增skip或排除核心代码规避门禁。

此版本不改变价格、Carry、Funding、Roll、FX、commission/tax/maker/taker费用、slippage、
market impact、financing或residual的归因语义。若需要回滚，
回退到上一个默认分支提交及其`requirements.lock`，并重新按该锁安装；不得移动已有tag或改写
已发布的`standard/v2`输入和归因报告。

## Adapters

| Adapter | Source projects | Output layout |
|---------|-----------------|---------------|
| `spread` | quant-futures-spread | `output/<run_id>/daily/portfolio/...` |
| `equity` | a-share-multifactor, sklearn-stock-trend | `outputs/<run_id>/capital_curves.csv` |

## Usage

### 统一研究看板

浏览已入库的研究时，用 `--lab-db` 指向 quant-lab 的实验索引。查看账户决策时，再用 `--decision-root` 指向含 `latest.json` 的目录。

```powershell
quant-report dashboard --lab-db reports/experiments.db --out reports/experiments.html
```

以下示例读取决策目录，并演示如何同时展示实验索引。

```powershell
quant-report dashboard --decision-root ../review-runs --out reports/dashboard.html

# 可选：先由 quant-lab 建立实验索引，再以只读方式接入报告。
quant-lab --db reports/experiments.db scan --root ../review-runs --project a-share-multifactor
quant-report dashboard --decision-root ../review-runs --lab-db reports/experiments.db --out reports/dashboard.html

# 持续监视来源并刷新页面；浏览器会在新快照发布后自动重载。
quant-report serve --decision-root ../review-runs --lab-db reports/experiments.db --out reports/dashboard.html --port 8767

# 生成可交接的 HTML／PDF／CSV 日报包。
quant-report daily-package --decision-root ../review-runs --lab-db reports/experiments.db --out-dir reports/daily
```

`--decision-root`可重复指定多个独立账户／策略的输出目录。浏览器打开生成的HTML即可使用，
页面内置样式与交互，无CDN、服务器或外网请求。包含按处理优先级排列的决策收件箱、最新决策、
模拟持仓、拟调仓及成本、相邻决策的目标仓位变化、计划与实际订单／成交／成本／持仓核对、
前向1／5／20日效果成熟度、风险摘要、异常清单、多账户汇总、历史运行、实验筛选和所选实验指标并列对比。
所有执行事实来自校验后的`standard/v2`，没有成交或观察期不足时明确显示不可用，不以0或历史结果替代。

- 每个目录只认`latest.json`。最新文件缺失、损坏或状态不一致时显示来源不可用，绝不自动采用旧成功结果。
- 检查`quant.decision/v1`字段、模拟范围和带时区的时点；纸面可用决策必须通过所引用`standard/v2`
  清单hash、运行身份、代码版本及完整产物校验。该检查不是对决策JSON的数字签名或策略收益认证。
- 过期、阻断、仅观察及历史记录不显示当前拟调仓。浏览器每15秒检查有效期；JavaScript关闭时拟调仓默认隐藏。
- `dashboard`发布静态HTML以及相邻的`*.alerts.json`、`*.status.json`；`serve`轮询决策、账本和实验索引，
  发现变化后原子重建三个文件，已打开页面通过状态文件自动刷新。
  服务仅绑定`127.0.0.1`或`localhost`并校验请求Host；只开放看板、状态文件及页面列出的证据类型，
  不开放目录列表、实验数据库、其他仓库文件或符号链接。`--serve-root`仅决定URL路径基准，不授予目录访问权限。
  报告生成成功只表示HTML已生成，不能根据命令退出码认定策略或数据可用，应查看各来源状态。
- SQLite索引以`mode=ro`读取，不创建／更新实验数据库。存在标准产物时重新校验并读取来源指标，
  无法验证时不采用缓存；无标准产物的旧实验明确标记为未校验缓存。
- 输出HTML必须位于决策目录、已载入实验目录之外。页面原子替换；单份JSON上限8MiB，
  每个目录最多载入200条历史记录，实验索引最多载入最近200条。
- 证据链接使用本地相对路径，原始JSON、配置、账本和验证文件需保留原目录关系。
  看板不会启动策略、修改模拟账户或发送订单。
- 决策差异只比较当前目录中最近一条可验证、曾为`paper_ready`的历史决策之目标数量和权重；
  `blocked`或`observe`的空目标不会被解释为清仓，配置和代码hash变化单独标注。
- 执行核对按`order_id`连接拟调仓与当前及后续同版本账户账本，再以`fill_id`和`cost_id`去重汇总实际结果；证券、方向、数量或
  累计成交不一致时明确告警。前向窗口仅在生产者声明足够`forward_observation_days`、单策略且标准
  净收益序列满足一日一条时计算。
- `daily-package`包含`index.html`、`daily-report.pdf`、决策／执行／效果／账户／异常CSV、JSON sidecar和
  带字节数及SHA-256的`manifest.json`。PDF使用本机Edge或Chromium打印；无浏览器的CI可显式传`--no-pdf`。

详细流程见[研究看板说明](docs/RESEARCH_DASHBOARD.md)。

### Futures spread (same as spread-backtest-viz)

```bash
quant-report run ^
  --adapter spread ^
  --output-root "<workspace>/quant-futures-spread/output" ^
  --run-id baseline_dev ^
  --out-dir "./reports/baseline_dev"
```

### A-share multifactor

```bash
quant-report run ^
  --adapter equity ^
  --output-root "D:/projects/a-share-multifactor/outputs" ^
  --run-id long_only_10k_retail_2025_now ^
  --strategy ols ^
  --plots equity
```

### Multi-run compare

```bash
quant-report compare ^
  --adapter equity ^
  --output-root "D:/projects/a-share-multifactor/outputs" ^
  --run-ids long_only_10k_retail_2025_now synthesis_compare_2025_now
```

### Standard run attribution

The attribution command consumes the immutable `standard/` run contract. Position snapshots are
applied to later return periods by default, which prevents same-day look-ahead. It produces security
contribution, transaction-cost reconciliation, factor attribution, and optional Brinson-Fachler
allocation/selection/interaction effects.

```bash
quant-report attribute ^
  --run-dir "D:/projects/a-share-multifactor/outputs/demo" ^
  --asset-returns "asset_returns.csv" ^
  --factor-returns "factor_returns.csv" ^
  --benchmark-positions "benchmark_positions.csv" ^
  --classifications "industry.csv"
```

### `standard/v2`精确归因与NAV对账

原生现金证券账本可使用独立的会计归因命令：

```bash
quant-report cash-attribution --run-dir /path/to/run --out-dir /path/to/new-report
```

此命令先完整验证`standard/v2`的hash、schema和血缘，再从期初现金分录重建每个事件时点的
现金、证券数量和分红应收，核对持仓估值、NAV及来源净收益率。它按来源`returns.event_time`
划分期间，因此可以将逐事件快照对齐到每日收益，并保留首日交易与费用。
分红在权益确认时计收益，支付时只转为现金；持仓清零后的应收也继续核验。

报告包括`instrument_pnl.csv`、`period_reconciliation.csv`、`event_reconciliation.csv`、
`fee_details.csv`、`report.html`和带文件摘要的`manifest.json`。
全部账本金额用`Decimal`重建，现金、数量、估值、应收及损益守恒要求精确相等；仅对来源
浮点净收益率允许`1e-12`误差。输出必须在源运行目录之外且尚不存在，核验失败时不发布报告。

适用范围为单账户、单策略、同币种、单位乘数的多头现金证券账本；支持买卖、原生费用及返佣、
拆并股、现金分红及应收到账、终止现金兑付。保证金、FX、外部入出金和未知账本事件会明确拒绝。
“估值与成交损益”由证券市值变化加成交/终止兑付现金计算；“公司行动收益”由分红现金加应收变化计算；
“费用现金影响”保留原生`cost_type`及符号，不将合并的maker/taker费用拆成佣金和税。
没有独立的因果参考价时，成交价中的滑点仍在估值与成交损益内。现金机会成本、信号与风控效果
仍需独立反事实回放；此命令不声称完成因果归因，也不改变下述M5受控组件的校验要求。

已有独立报价时，使用`cash-price-bridge`按订单首次接受时已可得的最新买卖报价中点，
拆分有符号成交价差与参考价估值剩余项。买卖双方均保留有利成交改善和不利成本，
逐笔现金舍入单列，与原期间/证券损益精确守恒。报价缺失、未来可得、过期或跨公司行动时拒绝输出。
该入口复用原生现金归因，不重建第二套账户、不增加费用、不修改M5已入账slippage费用契约。
报价包契约、手算示例及独立重算命令见[成交参考价归因](docs/CASH_PRICE_BRIDGE.md)。

`standard/v1`归因读取manifest中的权重和成本语义。声明
`position_return_weight=previous_decision_weight_for_return_attribution`时，使用同日
`return_weight`，缺失日期不沿用旧值；普通持仓快照仍默认使用上一期。
`tags.cost_unit=currency`表示成本金额，按各策略期初NAV换算为`cost_return`；
收益按配置资本计算而NAV仅为指数的产物，须提供同币种的`returns.return_capital`作为分母。
`tags.cost_unit=return`表示成本已是收益率。首期NAV由期末NAV及净收益率反推，
首期全损等不可反推场景须提供`opening_nav`。非零成本没有单位声明的旧产物，
须显式传入`--cost-unit currency`或`--cost-unit return`，且不能覆盖源产物的声明。

`reconcile-v2`在`run/standard`之外的独立报告目录发布`attribution.csv`、
`reconciliation.csv`和带hash的`manifest.json`；输出目录等于或位于`run/standard`
之下时会直接拒绝发布，因此不会改写历史`standard/v1`或不可变的`standard/v2`。
金额全程使用`units + scale`转换的`Decimal`，并在account、portfolio、strategy和instrument
四层检查：

```text
delta NAV = price + carry + funding + roll + fx
            - commission - tax - maker_fee - taker_fee
            - slippage - market_impact - financing + residual
```

残差上限为`max(abs(deltaNAV)*1e-8,0.01基础币种单位)`。每个成本component必须在
`costs`、`cash_ledger`和来源归因中按原币及基础币聚合后精确相等，任一侧多出、缺失或
金额不符都会拒绝发布。instrument层对账只接受可从positions、fills、costs、margin或
orders追溯的标的，并使用来源归因生成独立期望值；若有slippage，则必须提供同一
`fill_id`的因果reference CSV，包含`reference_time`、`available_at`、价格、合约乘数和FX快照。

QExec原生统一费用`maker`、`taker`在报告读入时分别规范为`maker_fee`、`taker_fee`，
`costs`与来源`attribution`使用同一映射；源文件不改写，也不拆成佣金或税。
只有原生现金账本但未提供价格等来源归因的A股产物，应使用`cash-attribution`；
`reconcile-v2`仍要求生产端归因并严格检查残差，不从NAV差分补造价格组件。

```bash
quant-report reconcile-v2 ^
  --run-dir "D:/projects/quant-crypto-basis/outputs/demo" ^
  --out-dir "D:/reports/demo-m5" ^
  --slippage-references "D:/reports/slippage_references.csv"
```

归因认证范围是研究、回测与paper trading。国内L2仅在合法数据取得后可做市场数据认证；
真实交易、券商OMS/EMS和真实订单不在本仓认证范围内。

## Plot groups

研究工作台报告先展示预登记候选是否完整；候选未完成时明确标记候选族统计结论不可用，成功项仅作单项描述。失败、中断及未结束尝试单独列表，重试成功后仍保留旧记录。当前候选均完成也不等于完整研究家族统计通过。

`quant-research-evidence`的家族证据页直接列出收集器提供的完整尝试、缺失成员及核验错误；不把它们隐藏在原始JSON中。家族审计不可用但统计方法声称可用的矛盾快照会被拒绝。页面不重算检验或变更登记，不用删除失败成员的方式恢复统计结论。

实验对比页直接显示产物声明的数据性质、观察区间、币种、年化期数和Sharpe无风险利率；合成数据明确标注为软件验证。`backtest_stats`由生产端按原始绩效口径提供，完整月末样本与完整估值区间分别展示。看板不猜测缺失指标、不统一重算收益，也不据此进行跨市场排名；全部来源指标仍可展开查看。

原生配对研究可以直接接入同一看板，无需创建虚拟决策或实验索引：

```bash
quant-report dashboard --paired-evidence /research/fold-000/paired-evidence.json EXPECTED_SHA256 --out /reports/paired.html
```

`--paired-evidence JSON SHA256`可重复传入各测试折，也支持`serve`和`daily-package`，并可与
`--decision-root`、`--lab-db`组合。页面显示候选完整性、三个基准的实际执行定义、每项干预的变更、
净收益/回撤曲线及收益差分解；可切换区间、叠加干预和参考基准。数值以百分点显示，残差保持独立，
不解释为已识别的现金机会成本或因果交互。只接入配对研究时收起无数据的账户与调仓区块。

现金缓冲与趋势筛选分别显示为独立干预，并列出实际变更字段。现金缓冲配置变化不代表
持仓上限或实际投入同步变化；不同现金情景的计划不相同，应分别查看，不能混合复合或累计效应。

读取器核对调用者指定的证据哈希、事前计划、全部尝试、执行定义、结果文件清单、完整原生
`standard/v2`账本、逐日净收益及原分解。目前接受ASM单策略单币种的独立日线测试区间，交易日
按Asia/Shanghai解释；拒绝将其他交易模型或旧版缺少执行定义的产物直接视为同一契约。
同计划、同来源、同币种/数据性质、相同配方且不重叠的折才生成描述性复合序列。任何折失败、缺失或损坏时，
保留逐折状态并使整体汇总不可用，不自动剔除该折或回退到旧指标。各折重新入场，跨折复合不代表连续持仓账户。

同名`.paired.json`提供已核验的曲线、分解、尝试与来源哈希，随日报包生成文件摘要。
本地服务器仅开放报告及明确生成的附属文件，不开放配对源目录；监视模式在原始产物变化后重新核验并撤下失效数值。
报告/日报输出必须位于配对源目录之外，读取不修改来源。此展示不重跑策略、不增加独立市场日期，也不证明原始行情真实性、
完整市场规则或策略有效性。旧`quant-research-evidence`快照页仍只是固定快照展示；上述原生账本核验由统一看板完成。

- **spread**: charts 01–15 (full futures diagnostics)
- **equity**: charts 01, 02, 12, 13, 16 (IC), 17 (synthesis curves)

## Legacy alias

`spread-viz` entry point remains available and points to the same CLI.

## Tests

成交成本支持按订单分组、按时间分离训练与留出的[可重算诊断](docs/EXECUTION_COST_DIAGNOSTICS.md)，输出有符号价差、留出偏差、预算超限及样本不足状态。合成数据不产生真实执行校准声明。

```bash
pytest -q
```

For ordinary multi-run comparison, use the native `standard` adapter and the explicit
[measurement contract](docs/measurement-comparison.md). Historical single-run reports
remain readable; unknown or incompatible economic inputs cannot certify a comparison.
