---
name: industry-chain-research
description: >-
  为指定行业生成**产业链深度研报**，覆盖产品定义、产业链结构（上中下游）、各环节龙头公司财务数据对比、
  市场规模与增长预测、核心趋势与投资主线、政策监管、近期重大动态、技术趋势等。典型用户说法：
  "生成XX产业链研报"、"写一份XX行业深度报告"、"帮我研究XX产业"、"XX行业分析"。
  即使问法比较随意（"看看XX这个行业怎么样"、"XX产业链分析"），只要用户想对某个行业做系统性研究分析，
  就应该触发本技能。本技能不适用于单只股票分析或单个基金诊断。
---

# 产业链深度研报生成 Skill

## 概述

生成某个行业/板块的**产业链深度研报**，覆盖产业定义、产业链结构（上中下游各环节）、各环节龙头公司财务数据对比、市场规模与增长预测、核心趋势与投资主线、政策与监管、近期重大动态、技术趋势等模块。报告结构见下文"报告模板"。

**数据时效规则**：以当前日期为基准，查询上一个完整财年的年报 + 当前财年最近一期季报。例如当前为 2026 年第二季度，则查询 2025 年报 + 2026 一季报。

## 数据源与使用方式

本 skill 不重复实现数据获取的具体细节，直接调用以下专用 skill 获取数据：

| 数据类型 | 使用 skill | 说明 |
|---------|-----------|------|
| **行业研究报告**（作为参考框架） | `industry-stock-tracker` | 获取该行业的整体研报，阅读其内容了解行业概览、竞争格局等作为参考 |
| **上市公司财务数据**（营收/净利/市值/ROE/PE 等） | `mx-finance-data` | 按 A 股/港股/美股分别查询；海外公司如不覆盖则 web-search 补充 |
| **公告/研报/新闻/大事提醒** | `mx-finance-search` | 查询行业最新动态、公司扩产事件、政策变化 |
| **行业市场规模、CAGR、政策、技术趋势** | `web-search` | 上述 skill 不覆盖的市场整体数据 |

使用规范：
1. **每个 skill 只需说明查询意图和数据范围**，不写出其内部脚本或调用方式。
2. `mx-finance-data` 和 `mx-finance-search` 运行中可能产生中间文件（.xlsx / .md），**使用完毕后清理删除**，不要保留为笔记。
3. 财务数据以 `mx-finance-data` 返回的为准，与 web-search 冲突时优先采用。

## 工作流程

### Step 1: 获取行业研报作为参考框架

使用 `industry-stock-tracker` skill 获取该行业的跟踪研究报告，输入查询词如 `{行业名} 行业深度报告` 或 `{行业名} 产业链分析`。

阅读返回的研报内容，了解行业定义、市场规模、主要参与者等基础信息，作为后续深入分析的方向参考。**不要直接复制其内容**，最终报告须基于原始财务数据和独立研究产出。

### Step 2: 行业结构研究

使用 web-search 了解该行业的基本产业链结构，确定：
- **上游**：原材料/设备有哪些子环节
- **中游**：制造/加工环节及产品分类
- **下游**：应用领域及需求结构
- 各环节的**海外龙头**和**国内上市公司**及股票代码

### Step 3: 财务数据采集

对 Step 2 识别的各环节上市公司，使用 `mx-finance-data` skill 查询财务数据。

**数据需求**：市值、自由现金流、上一完整财年年报营收及同比增速、上一完整财年年报净利及同比增速、最近一期季报营收及同比增速、最近一期季报净利及同比增速、ROE、PE、PS、PB。

**注意事项**：
- `mx-finance-data` 可能对部分公司或指标返回 None，保留为 None 即可
- 港股公司市值单位可能为港元，需在表格中标注 "亿港元"
- 海外公司若 `mx-finance-data` 不覆盖，使用 web-search 查询公开数据，在表格中标注上市地

### Step 4: 资讯采集

使用 `mx-finance-search` skill 以自然语言查询行业和核心公司的：最新动态、扩产/并购/融资事件、政策变化、技术突破。

### Step 5: 市场规模与外部数据

使用 web-search 获取：全球/中国市场规模（最近年份 + 预测 CAGR）、政策法规、技术趋势、行业核心驱动因素与风险。

### Step 6: 生成报告

研报保存为 Obsidian 笔记，路径规则：`股票/{板块名}/{板块名}({行业名})产业链深度研报.md`。如果板块目录不存在，先创建目录。

所有中间文件（`mx-finance-data` 和 `mx-finance-search` 产生的 .xlsx/.md 等）使用完毕后清理删除。

---

## 报告模板

```
> **核心摘要**：一句话总览行业现状、核心驱动、市场规模。

# 1 什么是 {行业名}？

{行业定义、核心作用、产品分类}

**产品结构**

```mermaid
graph LR
{行业产品结构图，标注各子品类/细分}
```

**下游应用**：{主要应用领域及占比}

**市场概况**：{市场规模数据及增长率}

---

# 2 {行业名} 产业链结构

{产业链三级结构描述}

## 2.1 第 1 层：上下游关系概览

```mermaid
graph LR
    上游材料 --> 中游制造
    上游设备 --> 中游制造
    中游制造 --> 下游应用
```

## 2.2 第 2 层：各层内部构成

{用多个 Mermaid subgraph 展示各层内部结构}

---

# 3 产业链全景图（含龙头公司标注）

## 3.1 {上游材料子环节1}

```mermaid
graph TB
    classDef domestic fill:#e1f5fe,stroke:#0288d1
    classDef overseas fill:#fff3e0,stroke:#f57c00

    {环节名}
    {环节名} --> 海外
    {环节名} --> 国内
    海外 --> O1[{公司1}]
    O1 --> O2[{公司2}]
    国内 --> D1[{公司1}]
    D1 --> D2[{公司2}]
    D2 --> D3[{公司3}]

    class 海外,O1,O2,... overseas
    class 国内,D1,D2,D3,... domestic
```

{每个子环节重复上述结构}

---

# 4 龙头公司详表

## 4.1 {上游材料子环节1}

{环节简介：技术趋势、核心变化}

| 海外/国内 | 公司名 | 环节 | 排名 | 核心竞争力 | 市值(亿) | 自由现金流 | XX营收(亿)/同比 | XX净利(亿)/同比 | XXQ1营收(亿)/同比 | XXQ1净利(亿)/同比 | ROE% | PE | PS | PB | 大事提醒 |
|---        |---     |---   |---  |---          |---       |---         |---              |---              |---                |---                |---   |--- |--- |--- |---      |
| **海外** | **{公司名}** | {环节} | {排名} | {核心竞争力} | {市值} | {自由现金流} | {营收}/{同比} | {净利}/{同比} | {Q1营收}/{同比} | {Q1净利}/{同比} | {ROE} | {PE} | {PS} | {PB} | {大事提醒} |
| **国内** | **{公司名}** | {环节} | {排名} | {核心竞争力} | {市值} | {自由现金流} | {营收}/{同比} | {净利}/{同比} | {Q1营收}/{同比} | {Q1净利}/{同比} | {ROE} | {PE} | {PS} | {PB} | {大事提醒} |

{表格后可选添加 Mermaid pie 饼图和 matplotlib 组合柱状图}

---

# 5 核心趋势与投资主线

## 5.1 {趋势标题1}

{趋势描述 + 关键数据表}

## 5.2 {趋势标题2}
...

---

# 6 {下游应用/市场规模/政策/动态/技术趋势等，按行业需要扩展}

## 6.1 {需求结构}
## 6.2 {产能分布}
## 6.3 {核心企业梯队}
...

---

# 7 市场规模与增长预测

## 7.1 全球市场规模

| **年份** | **产值** | **同比增长** | **数据来源** |
|---------|---------|-----------|-----------|
| {年份} | {数值} | {同比} | {来源} |

## 7.2 区域市场结构

---

# 8 政策与环保监管

## 8.1 产业政策

## 8.2 环保/监管要求

---

# 9 近期重大动态与行业展望

## 9.1 扩产与并购事件

## 9.2 核心矛盾与展望

---

# 10 技术发展趋势

## 10.1 {技术方向1}

## 10.2 {技术方向2}
```

---

## 报告结构说明

按行业特点调整章节数量和顺序，**必须覆盖以下内容**：

1. 产品/行业定义与分类
2. 产业链结构（三级或四级，含 Mermaid 图）
3. 全景图（按环节分节，标注国内/海外公司）
4. 龙头公司详表（含财务数据，标准表格格式）
5. 核心趋势与投资主线
6. 市场规模与增长预测
7. 政策与监管
8. 近期动态
9. 技术趋势

## 表格格式规范

1. 市值单位为 "亿"（港元需标注"亿港元"）
2. 营收/净利数据格式为 `{数值}/{同比%}`，同比为空时填"—"
3. 海外上市公司无详细数据的填"—"，无市值填上市地
4. 自由现金流单位为 "亿"，负数直接写负值
5. ROE/PE/PS/PB 无数据填"—"
6. 同一表格同列单位必须一致，不一致的在表下加注说明
7. 财务数据以 `mx-finance-data` 返回为准，不一致时优先采用
8. 财务指标同比增速由实际财报数值推算，保留一位小数

## Mermaid 规范

1. 产业链全景图（第3章）用 `graph TB` 布局
2. 国内外公司分列不同分支，链式串联
3. 海外节点用 `classDef overseas`（橙底），国内用 `classDef domestic`（蓝底）
4. 饼图（Mermaid pie）可选用于展示市值和营收分布
5. 基础上下游关系（第2章）用 `graph LR`

## matplotlib 组合图表

**每张数据表后必须生成对应的 matplotlib 组合柱状图**，嵌入笔记的 Python 代码块中，用于 Obsidian Execute Code 插件执行。

**图表规范：**
- 5 柱群组：市值 / 年报营收 / 年报净利 / 最新一季营收 / 最新一季净利
- 2 线右轴：营收同比增速 / 净利同比增速
- 颜色：柱用 `['#34495e','#3498db','#e74c3c','#2ecc71','#f39c12']`，线用 `['#9b59b6','#e67e22']`
- 仅包含有数据的公司
- 柱上标注数值（旋转 90 度，字号 7），线数据点上方标注百分比
- 文件名：`chart_{英文环节名}.png`，保存到笔记所在目录

**字体规则：** 使用 `CJK` / `Hei` / `Song` / `Ming` 等精确匹配中文字体，排除 `'Noto'` 通配符。

**代码块格式：**
````
```run-python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm
import numpy as np
import os

vault = os.path.join("@vault_path", "股票", "{板块名}")
base = vault

cjk_fonts = [f.name for f in fm.fontManager.ttflist if any(k in f.name for k in ['Hei','Song','Ming','Fang','Kai','CJK','Source Han','WenQuanYi'])]
if cjk_fonts:
    plt.rcParams['font.sans-serif'] = [cjk_fonts[0]] + plt.rcParams['font.sans-serif']
plt.rcParams['axes.unicode_minus'] = False

bar_colors = ['#34495e','#3498db','#e74c3c','#2ecc71','#f39c12']
line_styles = ['#9b59b6','#e67e22']

def combo_chart(filename, title, companies, data):
    n = len(companies); x = np.arange(n); w = 0.17
    fig, ax1 = plt.subplots(figsize=(max(n*1.3, 9), 5.5))
    fig.patch.set_facecolor('#fafafa'); ax1.set_facecolor('#fafafa')
    ax1.spines['top'].set_visible(False); ax1.spines['right'].set_visible(False)
    bar_handles = []; bar_labels_list = []
    for i, (label, d_idx, c) in enumerate([('市值',0,-1),('年报营收',1,0),('年报净利',3,1),('最新一季营收',5,2),('最新一季净利',7,3)]):
        vals = [row[d_idx] for row in data]
        if all(v is None for v in vals): continue
        valid = [v if v is not None else 0 for v in vals]
        bars = ax1.bar(x + (i-2)*w, valid, w, label=label, color=bar_colors[c+1] if c>=0 else bar_colors[0], edgecolor='white', linewidth=0.5)
        bar_handles.append(bars); bar_labels_list.append(label)
        max_v = max(valid) if max(valid) > 0 else 1
        for bar, v in zip(bars, vals):
            if v is not None:
                ax1.text(bar.get_x()+bar.get_width()/2, bar.get_height()+max_v*0.015, f'{v:.1f}', ha='center', va='bottom', fontsize=7, fontweight='bold', color=bar_colors[c+1] if c>=0 else bar_colors[0], rotation=90)
    ax1.set_xticks(x); ax1.set_xticklabels(companies, fontsize=10); ax1.set_ylabel('亿元', fontsize=11)
    if bar_handles: ax1.legend(bar_handles, bar_labels_list, loc='upper left', fontsize=7)
    ax2 = ax1.twinx(); ax2.spines['top'].set_visible(False); ax2.spines['right'].set_position(('axes', 1.02))
    ax2.set_ylabel('同比增速（%）', fontsize=11)
    line_handles = []; line_labels_list = []
    for label, d_idx, c, marker in [('营收同比',2,line_styles[0],'o'),('净利同比',4,line_styles[1],'s')]:
        vals = [row[d_idx] for row in data]; mask = [v is not None for v in vals]
        if not any(mask): continue
        xp = [x[i] for i in range(n) if mask[i]]; yp = [vals[i] for i in range(n) if mask[i]]
        if not xp: continue
        line = ax2.plot(xp, yp, color=c, marker=marker, linewidth=1.5, markersize=5, label=label, zorder=5)
        line_handles.append(line[0]); line_labels_list.append(label)
        for xi, yi in zip(xp, yp):
            ax2.annotate(f'{yi:.1f}%', (xi, yi), textcoords="offset points", xytext=(0,10), ha='center', fontsize=7, color=c, fontweight='bold')
    if line_handles: ax2.legend(line_handles, line_labels_list, loc='upper right', fontsize=7)
    plt.title(title, fontsize=13, fontweight='bold', pad=12)
    fig.tight_layout(); plt.savefig(os.path.join(base, filename), dpi=150, bbox_inches='tight')
    plt.close(fig); print(f'✓ {filename}')

# Chart data: (市值, 年报营收, 营收同比%, 年报净利, 净利同比%, 最新一季营收, 最新一季营收同比%, 最新一季净利, 最新一季净利同比%)
combo_chart('chart_ccl.png', '覆铜板(CCL)', ...)
```
````

## Obsidian 集成

1. 研报保存路径：`股票/{板块名}/{板块名}({行业名})产业链深度研报.md`
2. 图表图片保存在笔记同级目录下
3. 如果板块目录不存在，先创建目录

## 输出要求

1. 向用户展示最终生成的文件路径
2. 不得将中间文件（mx-finance-data/mx-finance-search 产生的 .xlsx/.md）留存在笔记中
3. 不要在报告中添加评论或解释——只输出报告本身
4. 如果行业复杂、查询量大，告知用户进度
