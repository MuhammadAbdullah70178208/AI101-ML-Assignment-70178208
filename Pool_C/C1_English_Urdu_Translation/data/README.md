# Dataset: OPUS-100 English–Urdu — Task C1

- **Source**: Hugging Face (`Helsinki-NLP/opus-100`, config `en-ur`)
- **URL**: https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Baseline**: https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Citation**: Zhang, B., Williams, P., Titov, I., & Sennrich, R. (2020). Improving Massively Multilingual Neural Machine Translation and Zero-Shot Translation. ACL 2020.
- **Size**: ~750k training pairs (cleaned 50k–100k subset used), 2,000 validation pairs, 2,000 test pairs.

## How to Load
```python
from datasets import load_dataset
en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
