# Qwen3 客服微调数据集

本仓库提供《大语言模型本地部署与微调实战》第15章 Qwen3 客服微调与本地应用使用的数据和评估案例。15.2 的 LLaMA Factory 本地代码实验使用本仓库中的训练、验证和测试数据。15.3 的本地客服应用使用本仓库中的应用评估案例。

## 数据文件

| 文件 | 用途 | 样本数 |
|---|---|---:|
| `customer_service_train.json` | QLoRA 训练 | 2000 条 |
| `customer_service_eval.json` | 训练过程评估 | 250 条 |
| `customer_service_test.json` | 独立测试 | 250 条 |
| `dataset_info.json` | LLaMA Factory ShareGPT 数据集注册 | 3 个数据集定义 |
| `dataset_summary.json` | 数据划分、系统提示与文件哈希摘要，供训练产物登记校验 | — |
| `evaluation/comparison_eval.json` | 基础模型与适配器回答对比 | 4 个案例 |
| `evaluation/app_eval.json` | 15.3 客服应用多轮评估 | 4 个场景、8 轮问题 |
| `application/demo_questions.json` | 界面演示问题 | 9 个场景记录 |

`dataset_summary.json` 记录与适配器登记脚本对应的任务版本、系统提示、自动检查状态和三个数据文件哈希；其中教师模型使用仓库标识，不包含本机绝对路径。克隆仓库时，`.gitattributes` 保持 JSON 文件为 LF 行尾，使哈希校验在 Windows 上保持一致。

训练、评估和测试集为从公开客服问题整理并按对话格式处理的教学数据。客服答复为本地教师模型生成并通过规则与模型审核流程处理，元数据中的 `answer_origin` 标记为 `local_teacher_rewrite`。模型生成答复仅用于微调教学和行为观察，不构成金融业务政策或专业建议。

## 来源与许可

问题素材来源于 [DianJin/DianJin-CSC-Data](https://huggingface.co/datasets/DianJin/DianJin-CSC-Data) 的 `data/RoleCS.json`。上游数据集标注 MIT 许可证。本仓库保留来源归属，并按 MIT 许可证发布本仓库整理的教学数据。请一并遵守上游仓库的许可与归属要求。

重写答复由 Qwen3-4B-Instruct-2507 在本地生成。该模型仓库使用 Apache-2.0 许可证，详见 [模型许可证](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507)。

## 下载

```bash
git clone https://github.com/Ayimon-Zhou/qwen3-customer-service-dataset.git
```

## 用于 LLaMA Factory

克隆后将仓库根目录作为 `dataset_dir`。例如在本地项目中可将仓库克隆到 `data/consultation`：

```bash
git clone https://github.com/Ayimon-Zhou/qwen3-customer-service-dataset.git data/consultation
```

训练配置中的关键项如下：

```yaml
dataset: customer_service_train
eval_dataset: customer_service_eval
dataset_dir: ./data/consultation
template: qwen3
```

在 LLaMA Factory GUI 中，将 `Data dir` 指向克隆后的仓库根目录，并选择 `customer_service_train`。验证数据集选择 `customer_service_eval`。云 Lab 中也可以把仓库克隆到项目目录下的独立文件夹，再把该文件夹填入 `Data dir`。

15.4 的评估文件位于 `evaluation/app_eval.json`。评估程序可通过 `--cases` 参数指定该文件。`application/demo_questions.json` 提供界面手工演示问题。

## 校验文件

`checksums.json` 列出发布文件的 SHA-256 和字节数，可用于核验下载完整性。

