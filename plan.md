We want to finetune a series of reasoning models from the series of LLama finetuned models https://www.arxiv.org/abs/2508.03716 . Steps:
1. Do some inferences on the HF models introduced in this paper to get a basic understanding of the model capabilities
2. Identify a good dataset to GRPO train on, in order to enhance reasoning and thinking capabilities of these models
3. GRPO train the models and evaluate on some good eval benchmark, contrasting with the models before training