# I1 材料假设证伪流水线（FLORA 模式的材料推广） · 千界花园（I 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-10 · 提交数 — · **千界花园 I1 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

把「AI/文献提议掺杂或配比 → 编译成可核对约束 → 匹配随机零模型对照 → 多种子判 null → null 入 H9 登记」做成材料领域的通用流水线。本仓只产出协议、零模型工具与判据；性能核对外协或公开数据。

**文档**：docs/立项说明书.md、docs/数据纪律.md、docs/复用矩阵.md、templates/、ledger/。**专利**：patents/ 专利判定：可立模板 —— 「AI 提议—约束编译—匹配随机零模型对照」的筛选系统：须突出零模型机械构造、对齐校验与判 null 锁定的技术特征，并声明智力规则客体风险由代理人评估

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 材料假设证伪流水线（FLORA 模式的材料推广） |
| 所属体系 | 千界花园 I1 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 提交数 — / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `patents/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `tools/` | `zero_model.py`：同位点匹配随机零模型生成器（种子必须来自预注册） |
| `docs/` | 立项说明书、数据纪律、复用矩阵等治理文档 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 自测（与 CI 一致）
python3 tools/zero_model.py --selftest

# 生成 5 个对照组合
python3 tools/zero_model.py --base '{"W":0.5,"Nb":0.5}' --pool Ta,Mo,Cr --n 5 --seed 7
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-null-registry](https://github.com/YIMENGLAOSHI/garden-null-registry) | null 结果输出 |
| [garden-memristor](https://github.com/YIMENGLAOSHI/garden-memristor) | 统计方法学 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
