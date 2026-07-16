# NIST Identify

本仓库用于整理和分析 NIST 无线通信数据集。目前包含 2.4 GHz Wi-Fi 与 Bluetooth I/Q 采集数据的说明和元数据。

## 目录结构

```text
.
├── data/
│   └── nist/
│       ├── README.txt
│       └── 2_4ghz_bluetooth.csv
├── AGENTS.md
└── readme.md
```

- `data/nist/README.txt`：NIST 数据集的原始说明。
- `data/nist/2_4ghz_bluetooth.csv`：2.4 GHz Bluetooth 采集参数。
- `AGENTS.md`：仓库贡献和维护指南。

## Python 环境

项目统一使用 Python 3.10 虚拟环境：

```bash
source ~/venv-3.10/bin/activate
python --version
```

## 数据管理

`data/` 用于存放原始数据集及相关元数据。该目录已通过 `.gitignore` 排除，不提交到 Git。请保留 NIST 上游文件的文件名、编码、格式和单位，避免无关的格式化修改。

可使用以下命令检查本地数据文件：

```bash
find data -maxdepth 3 -type f | sort
file data/nist/*
sha256sum data/nist/*
```
