# 离散数学 · Haskell 与 Python

[English](README.md) · **简体中文**

《Discrete Mathematics Using a Computer》配套练习，另附用 Python 实现的 EL 描述逻辑。

| 主题 | 源码 | 语言 |
| --- | --- | --- |
| 语义树可满足性判定 | [SATbytableau.hs](SATbytableau.hs) | Haskell |
| 分配律与德摩根律 | [distributes&demorgan.hs](distributes&demorgan.hs) | Haskell |
| 有理数与集合 | [rationalnset.hs](rationalnset.hs) | Haskell |
| EL 概念与公理 | [EL.py](EL.py) | Python |

## 运行语义树程序

交互入口依赖 GHC、Haskeline 和 Parsec。在仓库根目录运行以下命令。

```bash
runghc SATbytableau.hs
```

Python 练习独立于 Haskell 程序。[EL.py](EL.py) 中包含存在限制和合取的示例。
