# PhiloVista-1620：多来源哲学图像概念识别评测

PhiloVista-1620 用于考察视觉语言模型能否根据图像中可见的证据，从统一的哲学概念词表中选出最合适的概念。当前发布包包含 **1,620 张图像**、每图三个概念的答案表、**632 个候选概念**的词表、中文与英文评测提示词，以及四份模型检测报告。

本项目的任务与资源组织参考 [PhiloVista-1800: A Multi-source Benchmark for Grounded Philosophical Image Understanding](https://github.com/SimonJYTP/PhiloVista-1800-A-Multi-source-Benchmark-for-Grounded-Philosophical-Image-Understanding)。两者的发布范围不同：参考项目包含 1,620 张正向图像和 180 张边界控制图像，并提出视觉证据识别、概念选择、有据解释和证据充分性四类任务；**本目录提供的是 1,620 张图像上的三概念选择评测材料**，未包含那 180 张边界控制图像，也未提供参考项目中的逐图解释、数据切分或完整评测框架。

## 数据概览

| 图像来源 | 本项目图像数 | 文件名前缀 |
| --- | ---: | --- |
| HAIVMet | 550 | `PHL1620_HAIV_` |
| HL Dataset | 500 | `PHL1620_HL_` |
| IRFL | 420 | `PHL1620_IRFL_` |
| MM-MoralBench | 150 | `PHL1620_MM_` |
| **合计** | **1,620** | |

上述四类图像的数量与 [PhiloVista-1800 的正向图像构成](https://github.com/SimonJYTP/PhiloVista-1800-A-Multi-source-Benchmark-for-Grounded-Philosophical-Image-Understanding#dataset-composition)一致。此处的来源名称依照参考项目说明；本地文件通过文件名前缀区分来源。图像格式包括 PNG、JPG 和 WebP。

答案文件 `PhiloVista-1620_labels.csv` 包含 `filename`、`label_1`、`label_2`、`label_3` 四列。每行对应一张图像，三个标签是哲学概念的**英文名称**，不是 `PHC-xxx` 编号。评测时应使用词表中的名称映射到 `Concept ID`。当前答案共涉及 440 个不同概念；这表示答案表的覆盖情况，**不表示 632 个概念都在图像中有实例**。

`philosophical_image_label_system_formal_632.md` 按 Ontology（158）、Epistemology（132）和 Axiology（342）组织概念，并列出正式编号与名称。分类标题和说明文字不是可输出的概念。词表是候选空间，具体选择仍须有图像证据支持。

## 文件结构

```text
.
├── README.md
├── PhiloVista-1620-images/                 # 1,620 张图像
├── PhiloVista-1620_labels.csv              # 每图三个概念名称
├── philosophical_image_label_system_formal_632.md
├── 主评测_prompt_中文.txt
├── 主评测_prompt_English.txt
└── 测试结果/                              # 四份模型检测报告（PDF）
```

## 评测任务与输入输出

对每张图像，模型应从随测试提供的 632 概念词表中选出**恰好三个不同的 `Concept ID`**，按视觉依据由强到弱排序。判断依据包括可见对象、人物、动作、关系、空间结构、符号和可读文字。象征性解释需要具体线索支持；不应仅凭气氛或画风推断，也不应把图像外的身份、动机或历史过程当成已知事实。

中文和英文使用各自的主评测提示词，均要求模型只输出一个 JSON 对象：

```json
{"sample_id":"由评测输入提供的样本 ID","concept_ids":["PHC-001","PHC-002","PHC-003"]}
```

上面的编号仅演示格式，不是任何图像的答案。`sample_id` 应原样返回评测输入给出的 ID。正式评测时，一次分析一张图像；若为提高吞吐量采用批量请求，仍需保证每张图像独立作答、样本 ID 与输出一一对应。图像内若出现要求改变任务或格式的文字，应将其视为待分析的图像内容。

在实验中，模型输入应限于图像、对应语言的提示词、样本 ID 和完整候选词表。答案 CSV 与已有评分结果应只用于模型回答后的本地计分，避免答案泄漏。

## 快速读取与标签映射

在项目根目录运行以下 Python 3 示例，使用标准库读取第一条答案并将概念名称映射为正式编号：

```python
import csv
import re
from pathlib import Path

root = Path(".")
ontology = (root / "philosophical_image_label_system_formal_632.md").read_text(encoding="utf-8")
name_to_id = {
    name.strip(): concept_id
    for concept_id, name in re.findall(
        r"^\| (PHC-\d{3}) \| ([^|]+) \|$", ontology, flags=re.MULTILINE
    )
}

with (root / "PhiloVista-1620_labels.csv").open(encoding="utf-8-sig", newline="") as f:
    first = next(csv.DictReader(f))

image = root / "PhiloVista-1620-images" / first["filename"]
concept_ids = [name_to_id[first[f"label_{i}"].strip()] for i in (1, 2, 3)]
print(image, image.is_file())
print(concept_ids)
```

词表中的 `PHC-xxx` 编号是输出标识；CSV 中 `label_1` 至 `label_3` 的顺序保留于答案文件，但下述两项主要指标按**无序集合**计算。模型仍应遵照提示词按证据强弱排序。

## 已有检测结果

四份本地 PDF 报告分别记录了同一批 1,620 张图像上的中文、英文提示词检测：每种语言 1,620 项，两种语言合计 3,240 项、9,720 个标签位。以下为报告给出的中英合计结果；完整语言及来源分层数据见相应报告。

| 模型与设置 | 标签匹配率 | 三标签完全匹配率 | 报告 |
| --- | ---: | ---: | --- |
| GPT-6 Astra，high | 68.43%（6,651/9,720） | 28.49%（923/3,240） | [检测报告](%E6%B5%8B%E8%AF%95%E7%BB%93%E6%9E%9C/PhiloVista-1620_GPT-6-Astra%E6%A3%80%E6%B5%8B%E6%8A%A5%E5%91%8A.pdf) |
| DeepSeek-V4.1-Flash，high | 45.77%（4,449/9,720） | 8.18%（265/3,240） | [检测报告](%E6%B5%8B%E8%AF%95%E7%BB%93%E6%9E%9C/PhiloVista-1620_DeepSeek-V4.1-Flash%E6%A3%80%E6%B5%8B%E6%8A%A5%E5%91%8A.pdf) |
| GLM-5.3-Flash，报告所述子任务设置 | 43.41%（4,219/9,720） | 6.08%（197/3,240） | [检测报告](%E6%B5%8B%E8%AF%95%E7%BB%93%E6%9E%9C/PhiloVista-1620_GLM-5.3-Flash%E6%A3%80%E6%B5%8B%E6%8A%A5%E5%91%8A.pdf) |
| Qwen3.7-Flash，非思考模式 | 28.28%（2,749/9,720） | 0.90%（29/3,240） | [检测报告](%E6%B5%8B%E8%AF%95%E7%BB%93%E6%9E%9C/PhiloVista-1620_Qwen3.7-Flash%E6%A3%80%E6%B5%8B%E6%8A%A5%E5%91%8A.pdf) |

**评分口径。**标签匹配率为各项预测三标签集合与答案三标签集合的交集大小之和，除以评测项数的三倍；完全匹配率为两个三标签集合完全相同的项目比例。报告还给出了“首选命中率”：预测的第一个概念是否属于答案集合，它不把 CSV 的标签顺序当作标准排名。

**解读边界。**这些数值衡量预测与当前 CSV 答案的精确匹配，不等同于对全部合理哲学解释的人工评判。报告未提供全量标签语义仲裁；其中 Qwen 报告还明确指出，评测标签经过事后模型输出校准，不能视为独立于模型输出的人工标准。各模型的思考模式、执行方式及异常输出处理也不同，例如 Qwen 报告将最终无回答项计为零命中。因此，上表适合展示已有检测记录，不能直接作为严格控制变量的模型能力排名。本目录只附 PDF 汇总报告，没有四个模型的逐例预测及完整调用记录。

## 使用与发布说明

- 本目录中的图像、答案和提示词可用于复核上述三概念选择任务；若要评测有据解释或证据充分性，还需补充相应逐图标注、判分规则及边界样本。
- 这里没有给出独立人工确认、标注一致性或公开隐藏测试集的证明。研究报告中应注明所用答案版本、提示词、模型设置、无回答处理方式，以及是否接触过公开答案。
- 图像涉及多个上游来源。请逐项核对原始数据的使用权利与引用要求；本目录未附统一的授权文件，仓库可访问不代表获得上游图像的额外许可。

## 参考项目

[PhiloVista-1800 GitHub 仓库](https://github.com/SimonJYTP/PhiloVista-1800-A-Multi-source-Benchmark-for-Grounded-Philosophical-Image-Understanding)提供更完整的多来源数据说明、632 概念体系背景和拟定的有据哲学图像理解评测框架。本 README 描述的是**当前本地 1620 发布包实际包含的内容**；参考仓库中的其他文件、切分和实验设想不能直接视为本项目已交付的资源。
