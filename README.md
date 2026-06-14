# Amazon 乐器评论情感分析与商品推荐系统

基于 Amazon 乐器类评论数据，利用大语言模型（Qwen-Plus）进行情感分析和特征提取，并基于关联规则构建商品推荐系统。

## 项目内容

1. **数据清洗**：解析 Amazon 评论 JSON 数据，提取有效信息
2. **LLM 情感分析**：调用 Qwen-Plus API 对评论文本进行情感打分
3. **特征提取**：利用 LLM 提取商品口碑标签（优点/缺点）
4. **关联规则推荐**：基于共现关系生成 Top 100 商品推荐列表
5. **群体共性分析**：AI 生成定性分析报告

## 文件结构

```
├── Final_Project_Main.ipynb         # 主程序 Notebook
├── sample_sentiment.csv             # LLM 情感分析结果样例
├── data/
│   └── sample_reviews.json          # 原始数据样例（完整数据需自行获取）
├── output/                          # 预计算结果（可直接使用）
│   ├── recommendations.csv          # Top 100 商品推荐列表
│   ├── final_project_top100_recent.csv
│   ├── AI分析_群体共性报告_Best.txt
│   └── AI分析_群体共性报告_Overrated.txt
├── requirements.txt
└── README.md
```

## 运行方式

```bash
pip install -r requirements.txt
```

在 Jupyter Notebook 中打开 `Final_Project_Main.ipynb`，运行全部单元格。

**注意**：
- Notebook 已设置自动检测机制：若 `output/` 目录中存在预计算结果，将跳过 LLM API 调用环节
- Mac 环境下已处理代理问题，Windows 运行可能需要调整网络配置

## 依赖

- pandas, numpy
- matplotlib, seaborn
- openai, dashscope
- tqdm
