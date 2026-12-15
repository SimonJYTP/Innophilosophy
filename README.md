# InnoPhilosophy Benchmark · PhiloVista-1620

**一幅画能为哪些哲学概念提供证据？** PhiloVista-1620 是 InnoPhilosophy 项目的图像哲学抽象能力评测基准。每次给视觉语言模型一张图，让它从 **632 个候选概念**中选出画面最能支持的 **3 个**，再与参考标签比对。

[浏览 1,620 张图像](./PhiloVista-1620-images/) · [查看候选词表](./philosophical_image_label_system_formal_632.md) · [中文提示词](./主评测_prompt_中文.txt) · [English prompt](./主评测_prompt_English.txt) · [四份评测报告](./测试结果/)

## 从一张图看懂评测任务

<p align="center">
  <img src="./PhiloVista-1620-images/PHL1620_HAIV_0001.png" width="330" alt="黑色大鸟笼中有一颗带翅膀的红心，红心前方还套着一个小笼子，底部是两个人形剪影。">
</p>

[`PHL1620_HAIV_0001.png`](./PhiloVista-1620-images/PHL1620_HAIV_0001.png) 的参考标签是**消极自由（伯林）**、**爱**和**规训机制（福柯）**。为什么一幅画着笼子的图会指向“自由”？

| 层次 | 如何读这张图 |
| --- | --- |
| 具象 | 大笼子的栏杆横在带翅膀的红心前面，画面中央还有一个小笼子。 |
| 象征 | 翅膀暗示飞行的可能，栏杆限制了活动空间。两者放在一起，突出了行动与阻碍之间的冲突。 |
| 哲学概念 | 伯林的消极自由关注行动是否受到外在干涉。画面通过呈现阻碍，让人想到这种自由受到限制的情形。 |

画面对三个标签的支持程度可以不同。心形是“爱”的常见符号，而要把笼子进一步解释为福柯意义上的“规训机制”，还需要说明空间安排如何塑造行为。**标签命中率衡量模型与参考答案的一致程度**，解释是否充分则需要另行审核。

## 这个基准在项目中的作用

InnoPhilosophy 研究图像与哲学概念之间的双向联系。一个方向是从图像中识别概念并说明依据，另一个方向是从概念出发设计场景，再借助图像生成组件呈现这些场景。

本仓库聚焦第一个方向中的**概念选择**。团队用它分析通用模型在概念选择上的偏差，并计划在相同条件下比较 Qwen3-VL-8B 基底模型、监督微调（SFT）模型和进一步经过强化学习（RL）的模型。当前发布的是评测数据、双语提示词和前期测试报告。专项训练数据、模型权重、训练代码与应用演示属于整体项目的后续工作。

## 数据与概念体系

| 图像来源 | 文件名前缀 | 本基准收录 |
| --- | --- | ---: |
| HAIVMet | `PHL1620_HAIV_` | 550 |
| HL Dataset（团队自建） | `PHL1620_HL_` | 500 |
| IRFL | `PHL1620_IRFL_` | 420 |
| MM-MoralBench | `PHL1620_MM_` | 150 |
| **合计** | | **1,620** |

[参考标签表](./PhiloVista-1620_labels.csv) 的 `filename` 与图像文件名一一对应。`label_1`、`label_2`、`label_3` 保存三个不同的英文概念名。全表共 **4,860 个标签位**，实际覆盖 **440 个概念**。

| 资源 | 用途 |
| --- | --- |
| [候选词表 · Markdown](./philosophical_image_label_system_formal_632.md) | 推理时提供给模型。632 个概念分属本体论（158）、认识论（132）和价值论（342），每个概念都有唯一编号。 |
| [英文概念表](./philosophical_image_label_system_formal_632.csv) · [中文概念表](./philosophical_image_label_system_formal_632_中文版.csv) | 用编号对照中英文名称，查阅象征关键词、视觉证据模式、时间要求和标注依据等 16 个字段。 |
| [图像描述表](./PhiloVista-1620_HL.csv) | 覆盖四个来源的全部 1,620 张图像，提供场景、动作、理由和物体描述，供事后分析使用。 |

概念表将 404 个概念标为“符号中介”，196 个标为“依赖语境”，另有 32 个标为“图像不可判定”。主评测仍提供完整词表。分析判断分歧时，尤其要留意哪些概念需要画面之外的背景或持续一段时间的行为证据。

## 如何评测

1. **准备输入。** 每次提供一张原图、样本 ID、完整的 Markdown 候选词表和一份[中文](./主评测_prompt_中文.txt)或[英文](./主评测_prompt_English.txt)提示词。两种语言独立运行，互不共享回答。参考标签、图像描述和已有结果只在推理结束后使用。
2. **收集预测。** 模型原样返回 `sample_id`，并按视觉依据从强到弱输出三个互不重复的 `Concept ID`。每个样本只返回一个 JSON 对象。图内文字作为画面内容处理。
3. **离线计分。** 用英文概念表把参考名称映射到编号。按样本 ID 和提示词语言关联预测，记录无回答、格式错误、重复编号和越界编号的处理方式。

以下用首张图片演示一次**假设预测**。这里采用文件名作为样本 ID，刻意将第三个概念换成“积极自由（伯林）”，以说明部分命中如何计分。

```json
{"sample_id":"PHL1620_HAIV_0001.png","concept_ids":["PHC-417","PHC-369","PHC-418"]}
```

参考集合为 `{PHC-417, PHC-369, PHC-486}`。这次预测命中两个标签，首选也命中，三个标签未全部匹配。参考标签的排列顺序不参与计分。

| 指标 | 计算方式 | 本例 |
| --- | --- | ---: |
| 标签匹配率 | 各项预测集合与参考集合的交集大小之和 ÷（评测项数 × 3） | 2/3 |
| 首选命中率 | 第一个预测编号属于参考集合的项数 ÷ 评测项数 | 1/1 |
| 三标签完全匹配率 | 预测集合与参考集合相同的项数 ÷ 评测项数 | 0/1 |

<details>
<summary>用 Python 复核示例（仅需标准库）</summary>

在仓库根目录运行以下代码，读取参考标签并计算这一次预测的命中情况。

```python
import csv
from pathlib import Path

def rows(filename):
    with Path(filename).open(encoding="utf-8-sig", newline="") as f:
        return list(csv.DictReader(f))

concepts = rows("philosophical_image_label_system_formal_632.csv")
name_to_id = {r["Philosophical Concept"]: r["Concept ID"] for r in concepts}
labels = rows("PhiloVista-1620_labels.csv")
reference = {
    r["filename"]: {name_to_id[r[f"label_{i}"]] for i in (1, 2, 3)}
    for r in labels
}

sample_id = "PHL1620_HAIV_0001.png"
prediction = ["PHC-417", "PHC-369", "PHC-418"]
gold = reference[sample_id]
print(sorted(gold))                    # ['PHC-369', 'PHC-417', 'PHC-486']
print(len(set(prediction) & gold))     # 2
print(prediction[0] in gold)           # True
print(set(prediction) == gold)         # False
```

</details>

## 通用模型的前期测试

每个模型对同一批 1,620 张图像分别使用中文和英文提示词，共 **3,240 个评测项、9,720 个标签位**。下表合并两种语言的结果，点击模型名可查看各语言和图像来源的明细。

| 模型与报告 | 测试设置 | 标签匹配率 | 首选命中率 | 三标签完全匹配率 |
| --- | --- | ---: | ---: | ---: |
| [GPT-6 Astra](./测试结果/PhiloVista-1620_GPT-6-Astra检测报告.pdf) | 高思考强度 | 68.43% | 84.54% | 28.49% |
| [DeepSeek-V4.1-Flash](./测试结果/PhiloVista-1620_DeepSeek-V4.1-Flash检测报告.pdf) | 高思考强度 | 45.77% | 63.52% | 8.18% |
| [GLM-5.3-Flash](./测试结果/PhiloVista-1620_GLM-5.3-Flash检测报告.pdf) | ZCode 子任务 | 43.41% | 63.02% | 6.08% |
| [Qwen3.7-Flash](./测试结果/PhiloVista-1620_Qwen3.7-Flash检测报告.pdf) | 非思考模式 | 28.28% | 45.46% | 0.90% |

首选命中率按四个来源各自的评测项数加权汇总。以 GPT-6 Astra 为例，84.54% 的回答在第一个概念上命中参考集合，三个概念全部命中的比例为 28.49%。两个指标的差距提示我们，分析模型表现时值得单独检查第二、第三个选择的依据。

**解读限制。** 四次测试的推理设置和异常处理有差异，不能据此做严格的模型排名。Qwen 报告将中英文各 5 个无回答项计为零命中，并说明参考标签曾依据模型输出做过事后校准。因此，这些标签与模型输出并非完全独立。仓库提供汇总报告，尚未公开逐例预测与完整调用日志。

## 使用说明与相关项目

- 复现实验时，请记录仓库提交号、标签版本、提示词语言、模型配置及异常处理规则。参考标签已经公开，若用于训练或调参，请另设独立测试集。
- 同一画面可能支持多种合理解释。涉及真实人物时，请区分画面呈现的关系与对人物动机、品格或责任的判断。
- 使用图像时，请核对各来源的许可和引用要求。有关多来源数据与扩展评测任务，可参阅相关项目 [PhiloVista-1800](https://github.com/SimonJYTP/PhiloVista-1800-A-Multi-source-Benchmark-for-Grounded-Philosophical-Image-Understanding)。本基准仅包含上述 1,620 张图片，不含该项目的 180 张边界控制图像。
