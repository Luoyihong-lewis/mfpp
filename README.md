# ml-learning

个人机器学习学习记录。第 1 周：环境搭建与诊断性 EDA。

## 项目结构

- `data/raw/`：原始数据（不纳入版本控制）
- `notebooks/week01_eda.ipynb`：泰坦尼克号 EDA
- `reports/`：EDA 报告与图表

## 本周完成内容

- 在 VSCode 中配置 Python + Jupyter，使用 `.venv` 作为内核
- 初始化 Git 仓库与项目结构
- 完成泰坦尼克号数据加载、缺失值检查、分布与分组分析
- 生成 ydata-profiling EDA 报告

## 如何复现

1. 创建并激活虚拟环境
2. `pip install -r requirements.txt`
3. 在 VSCode 中打开 `notebooks/week01_eda.ipynb`，选择 `.venv` 内核
4. 将 `titanic_train.csv` 放入 `data/raw/`

## 关键发现

- 女性生存率约 74%，男性约 19%
- 1 等舱生存率高于 2 等舱和 3 等舱
- `Cabin` 缺失约 77%，`Age` 缺失约 20%