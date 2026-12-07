# 系统优化课程项目（一）

本项目在 LLVM BOLT 的 ExtTSP 布局流程中加入默认关闭的 `-ext-tsp-lbr-fallback`，利用原始分支记录判断是否保留函数的基本块顺序。设计依据、实验结果和适用范围见报告。

## 交付材料

- [课程项目设计报告](./课程项目设计报告.pdf)
- [LLVM BOLT 代码补丁](./ext-tsp-lbr-fallback.patch)
- [Docker 镜像归档](https://github.com/wicode1025/bolt-course-project/releases/download/v1.0/bolt-lab-image.tar.gz)
- [硬件计数汇总](./performance.tsv)与 [LBR 筛查记录](./lbr-screen.tsv)
- [端到端原始计时](./wall-raw.tsv)与 [计时汇总](./wall-summary.tsv)

## 容器复现

从 GitHub Release 下载镜像归档并放到报告同一目录。在支持 Linux amd64 容器的 Docker 环境中运行以下命令。

```bash
docker load -i bolt-lab-image.tar.gz
docker run --rm --pull never --network none localhost/bolt-lab:submission
```

脚本检查 Zstandard、LZ4 和 GNU grep 的输出与预期触发数。性能对照数据在实验室服务器采集。
