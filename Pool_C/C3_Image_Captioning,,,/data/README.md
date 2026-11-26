# Dataset: Flickr8k — Task C3

- **Source**: Kaggle (`adityajn105/flickr8k`)
- **URL**: https://www.kaggle.com/datasets/adityajn105/flickr8k
- **Citation**: Hodosh, M., Young, P., & Hockenmaier, J. (2013). Framing Image Description as a Ranking Task: Data, Models and Evaluation Metrics. JAIR, 47, 853–899.
- **Licence**: CC0 / Research Use
- **Size**: 8,091 images × 5 captions each (40,455 captions); split by image into 6,000 / 1,000 / 1,091.

## How to Download
Via `kagglehub` (used automatically in the notebook):
```python
import kagglehub
path = kagglehub.dataset_download("adityajn105/flickr8k")
```
Or via Kaggle CLI (requires API token):
```bash
kaggle datasets download -d adityajn105/flickr8k --unzip -p data/
```
