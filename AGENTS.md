# quant-report-hub

Unified visualization for spread and equity research outputs.

## Commands

按 README 的 Install 安装锁定依赖。先使用 README 首节的随仓 JSON 生成归因报告并加 `--verify` 复算。
下方两条绘图命令仅在已有上游输出时使用，替换 RUN_ID 并核对目录与策略名。
Studio 的四 ETF 周频研究由 quant-pipeline 读取报告，另需检查其冻结配方和版本。

```bash
pytest -q
quant-report run --adapter equity --output-root ../a-share-multifactor/outputs --run-id RUN_ID --strategy ols --plots equity
quant-report run --adapter spread --output-root ../quant-futures-spread/output --run-id RUN_ID
```

## Related

- [spread-backtest-viz](https://github.com/PureSaber/spread-backtest-viz)（deprecated compatibility shim；2026-09-05已归档为只读）
- [quant-research-notes](https://github.com/PureSaber/quant-research-notes)
