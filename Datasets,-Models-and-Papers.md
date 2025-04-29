This page documents the official and community datasets, models and research papers featuring TLDR-pages.

## Datasets

### Official Datasets

We provide and generate datasets in formats like CSV, XML, JSON and TMX (Translation Memory eXchange) using <https://github.com/tldr-pages/tldr-translation-pairs-gen> tool. And can be found under its [latest release](https://github.com/tldr-pages/tldr-translation-pairs-gen/releases/latest). These artifacts are also available with the below sources:

- [OPUS TLDR-pages Dataset](https://opus.nlpl.eu/tldr-pages/corpus/version/tldr-pages) (_TMX format_) (2023 - present)

  - OPUS is a public dataset of translated resources on the web. All translations are derived from freely available and openly licensed sources, so the translations themselves are safe to use with minimal restrictions.
  - These datasets are helpful for a variety of applications such as research and machine learning.
  - A notable project that uses the OPUS corpora is [LibreTranslate](https://libretranslate.com/) (which is powered by [argos-translate](https://www.argosopentech.com/)).

- [Kaggle Translation Pairs Dataset](https://www.kaggle.com/datasets/tldr-pages/tldr-pages-translation-pairs-dataset) (_CSV format_) (2024 - present)

  - Kaggle is a data science competition platform and online community of data scientists and machine learning practitioners under Google LLC.
  - It is popular among Students, Researchers, and Data Scientists.
  - This multilingual text dataset contains paired strings mapping various localized TLDR-pages.

### Community Datasets

> [!WARNING]
> The below links contains various datasets from the community for academic and research reference, use them at your own discretion as it's contents aren't vet by our maintainers. 

- <https://www.kaggle.com/datasets/bppuneethpai/tldr-summary-for-man-pages> (2020) - This dataset provides paired man pages and their concise tldr summaries, facilitating the development of text summarization models.
- <https://huggingface.co/datasets/neulab/tldr> (2022) ([Research paper](https://arxiv.org/abs/2207.05987)) - Natural language to bash generation dataset based on tldr pages in English, used for evaluating code generations.
- <https://huggingface.co/datasets/tmskss/linux-man-pages-tldr-summarized> (2023) - This dataset provides a small CSV of Linux man pages in English paired with their concise tldr summaries for text summarization tasks.
- <https://huggingface.co/datasets/Edoigtrd/tldr-pages> (2024) - This dataset contains Linux Bash commands from tldr along with their descriptions.