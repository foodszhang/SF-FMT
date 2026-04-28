# SF-FMT: FMT Forward Model Validation Experiments

本项目包含 FMT（荧光分子断层成像）正向模型验证的实验代码。

## 项目结构

```
SF-FMT/
├── e0_psf_validation/       # PSF vs MCX 点源对比验证
├── e1_single_source/        # 单源优化实验
├── e1b_atlas_mcx/           # Atlas-aware MCX 实验
├── e1b_atlas_mcx_v2/        # Atlas-aware MCX v2
├── e1b_model_mismatch/      # 模型失配分析
├── e1c_green_function_selection/  # Green 函数选择实验
├── e1d_finite_source_local_surface/  # 有限源局部表面渲染
├── paper04b_forward/        # Paper 04b 正向模型相关
├── visualization/           # 可视化脚本
└── _archive/                # 归档代码
```

## 依赖

```bash
uv sync
```

## 使用

各子目录包含独立的实验脚本和 README 说明。请参考各目录下的 README.md 了解具体实验内容。

## 关联项目

- [FMT-SimGen](../FMT-SimGen) - FMT 模拟数据集生成库
