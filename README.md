# Amazon Reviews Sentiment Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue)
![NLTK](https://img.shields.io/badge/NLTK-VADER-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## 项目简介
基于亚马逊商品评论数据集（20万条），完成文本清洗、VADER情感分析、
关键词提取及可视化，识别用户核心痛点并产出业务建议。

## 数据集
- 来源：[Amazon Reviews - Kaggle](https://www.kaggle.com/datasets/bittlingmayer/amazonreviews)
- 规模：200,000 条评论（正负样本均衡）
- 字段：评论文本、情感标签（positive / negative）

## 技术栈
| 工具 | 用途 |
|------|------|
| pandas | 数据加载与处理 |
| NLTK / VADER | 情感打分 |
| WordCloud | 词云可视化 |
| matplotlib | 图表绘制 |
| scikit-learn | 模型评估 |

## 分析流程
1. **数据加载** — 读取 bz2 压缩文件，解析标签与文本
2. **文本清洗** — 去除HTML、标点、停用词，转小写
3. **情感分析** — VADER打分，划分 positive / negative / neutral
4. **模型评估** — 与原始标签对比，准确率 71.8%
5. **关键词提取** — 差评高频词识别，定位用户痛点
6. **可视化** — 情感分布、词云、关键词对比图

## 核心结论
- 正负样本均衡（50.6% vs 49.4%），数据质量高
- VADER准确率 **71.8%**，正评召回率高达 93%
- 差评高频词：`bad`、`dont`、`money`、`buy` 等，反映用户对品质与性价比的关注
- 建议对 compound score < -0.3 的评论优先人工响应

## 可视化结果

### 情感分布总览
![sentiment overview](sentiment_overview.png)

### 正负评词云对比
![wordcloud](wordcloud.png)

### 高频关键词对比
![keywords](keywords_comparison.png)

## 项目结构

## 2026-09 更新

- 复盘 VADER 局限性：对中英混合、讽刺与正负混合评论识别不足（本次数据集为英文单一语料，影响有限）
- 该方法已迁移至跨市场美妆评论分析项目 [BeautyPulse](https://github.com/sjsj20060407-droid/BeautyPulse)，改用「中文情感词典 + 规则」方案以适配中文语料
- 痛点识别思路（差评高频词 → 业务建议）可复用于品牌评论监控场景
