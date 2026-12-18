# MICOS-2024

MICOS-2024 是一个宏基因组分析命令行工具。它把质控、物种分类、多样性分析、功能注释和 HTML 汇总报告串成一条流程，并记录每次运行的输入、参数、软件版本和阶段状态。

项目起源于 2024“猛犸杯”国际生命科学数据创新大赛，现在处于维护模式，主要修复正确性、构建、安全和文档问题。文档站：<https://holtwood-genomics.github.io/micos-2024/>

## 能做什么

`micos full-run` 串联以下步骤：

```text
原始 FASTQ
  -> FastQC / KneadData 质控
  -> Kraken2 物种分类
  -> kraken-biom / Krona 转换与可视化
  -> QIIME2 Alpha / Beta 多样性
  -> HUMAnN 功能注释
  -> run_manifest.json + micos_summary_report.html
```

每个阶段也可以单独执行，便于调试或接入外部分析流程。

## 安装

### 本地开发：uv

```bash
git clone https://github.com/holtwood-genomics/micos-2024.git
cd micos-2024
uv sync --extra dev
uv run micos doctor
```

### 完整生信工具链：Conda

```bash
git clone https://github.com/holtwood-genomics/micos-2024.git
cd micos-2024
mamba env create -f environment.yml
conda activate micos-2024
pip install -e .
micos doctor
./scripts/verify_installation.sh
```

`environment.yml` 安装外部生信工具，`pip install -e .` 安装 `micos` 命令本身；两步都需要。

## 运行

先准备双端 FASTQ，文件名形如：

```text
sample_R1.fastq.gz
sample_R2.fastq.gz
```

然后运行：

```bash
micos full-run \
  --input-dir data/raw_input \
  --results-dir results \
  --threads 16 \
  --kneaddata-db /path/to/kneaddata_db \
  --kraken2-db /path/to/kraken2/standard
```

`/path/to/...` 只是占位符，必须换成本机真实数据库目录。Kraken2 和 HUMAnN 数据库通常会占用数十到上百 GB 磁盘。

正式运行前，可以先检查环境并做一次 dry-run 预检：

```bash
micos doctor
micos validate-config --config config/analysis.yaml
micos --dry-run full-run \
  --input-dir data/raw_input \
  --results-dir results \
  --kneaddata-db /path/to/kneaddata_db \
  --kraken2-db /path/to/kraken2/standard
```

配置模板在 `config/`：

```bash
cp config/analysis.yaml.template config/analysis.yaml
cp config/databases.yaml.template config/databases.yaml
cp config/samples.tsv.template config/samples.tsv
```

样本元数据可选；按 `sample-id` 或 QIIME 风格的 `#SampleID` 列与样本名匹配。

## 输出

| 产物 | 位置 | 内容 |
|---|---|---|
| 运行清单 | `results/run_manifest.json` | 版本、数据库、输入、参数、阶段状态和耗时 |
| 汇总报告 | `results/micos_summary_report.html` | 概览、Top taxa、Alpha 表、运行清单和产物索引 |
| 质量控制 | `results/quality_control/` | FastQC 报告、KneadData 输出和日志 |
| 物种分类 | `results/taxonomic_profiling/` | Kraken2 报告、BIOM 表、Krona 图 |
| 多样性 | `results/diversity_analysis/` | QIIME2 产物、Alpha TSV、Beta 距离矩阵 |
| 功能注释 | `results/functional_annotation/` | HUMAnN 基因家族和通路表 |

`run_manifest.json` 是排错和复现运行条件的主要依据。当前不支持断点续传；失败后保留 `results/` 和 manifest，再从新的 `--results-dir` 重新运行。

## 当前边界

- 主流程按双端测序设计
- 单机多线程运行；可以放进 Slurm/PBS 作业，但没有原生调度器集成
- WDL 任务定义（实验性）：`steps/` 里的文件只是实验性单步骤参考，不是生产 workflow
- `containers/` 里的容器定义只覆盖部分步骤，不是一键全流程镜像
- `scripts/` 里的扩展分析脚本不属于稳定 CLI 接口

需要完整流程时请使用 `micos full-run`；不要把 `steps/` 或 `containers/` 当作已验证的一键交付形态。

## 开发与测试

```bash
pytest tests/ -v
pytest tests/ --cov=micos --cov-report=html
```

更多架构、配置和故障排除文档：

- [快速开始](docs/zh/guides/getting-started.md)
- [配置系统](docs/zh/configuration.md)
- [CLI 参考](docs/zh/reference/cli.md)
- [系统总览](docs/zh/architecture/system-overview.md)
- [测试策略](docs/zh/architecture/testing-strategy.md)
- [故障排除](docs/zh/troubleshooting.md)

## 引用与致谢

如果本项目对研究有帮助，请按 [CITATION.cff](CITATION.cff) 引用；使用上游工具时，也请同时引用 Kraken2、QIIME2、KneadData、HUMAnN、Krona 等项目。

感谢华大生命科学研究院、深圳国家基因库和崖州湾科技城管理局提供的赛事平台与支持。

## 许可证

[MIT](LICENSE)。
