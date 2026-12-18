# Natural Language Processing for Indian Languages

**Companion repository for the textbook *Natural Language Processing for
Indian Languages***\
**Author:** Prof. Sudeshna Sani

This repository is intended to support students, instructors, and
researchers using the textbook. It provides Python code, Jupyter
notebooks, example data, and setup guidance for learning and
experimenting with Natural Language Processing (NLP), with particular
attention to Indian languages such as **Hindi, Bengali, and Telugu**.

> **Book structure:** 16 chapters\
> **Repository:** https://github.com/SSanpui/NLP_Text_book

## What this repository contains

The repository is intended to organise the practical material
accompanying the textbook:

-   Chapter-wise Python examples and Jupyter notebooks.
-   Small example datasets used in explanations and exercises.
-   Scripts for text preprocessing, tokenisation, language modelling,
    classification, parsing, embeddings, neural NLP, machine
    translation, dialogue systems, and speech processing.
-   Examples involving Indian-language text, including Unicode
    normalisation.
-   Installation instructions and dependency information.

The contents may be added or updated as the textbook and its code
examples are finalised. Check the repository folders for the material
currently available.

## Getting started

### 1. Clone the repository

``` bash
git clone https://github.com/SSanpui/NLP_Text_book.git
cd NLP_Text_book
```

### 2. Create a virtual environment

**Windows**

``` bash
python -m venv nlpbook
nlpbook\Scripts\activate
```

**Linux / macOS**

``` bash
python3 -m venv nlpbook
source nlpbook/bin/activate
```

Use **Python 3.10 or later**.

### 3. Install dependencies

If a `requirements.txt` file is available in the repository, install the
listed packages:

``` bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If no `requirements.txt` is available, install only the packages
required for the chapter or notebook you intend to run. Common packages
used in the textbook include:

``` bash
pip install numpy pandas matplotlib scikit-learn
pip install nltk spacy indic-nlp-library stanza
pip install torch transformers sentencepiece sentence-transformers
pip install gensim fasttext
pip install sacrebleu jiwer librosa pyiwn
```

**PyTorch note:** The appropriate PyTorch installation command depends
on your operating system and whether you use a CPU, NVIDIA GPU, or Apple
Silicon. Follow the official installation selector at
https://pytorch.org/get-started/locally/ rather than assuming that one
CUDA command works on every computer.

Some libraries also require separate language-model or dataset
downloads. Follow the instructions in the relevant notebook and the
textbook appendix.

## Running the notebooks

1.  Install the required dependencies.

2.  Start Jupyter Notebook or JupyterLab:

    ``` bash
    pip install jupyter
    jupyter notebook
    ```

3.  Open the notebook for the relevant chapter.

4.  Run the cells in order, checking any chapter-specific setup notes
    first.

Some transformer and speech models are large and may require substantial
memory, storage, or GPU resources. Google Colab or another supported
cloud notebook environment can be used when a suitable local GPU is
unavailable. Runtime requirements vary by model and task.

## Working with Indian-language text

Indian-language text should be handled carefully to avoid
Unicode-related mismatches. Where appropriate, normalise text before
processing:

``` python
import unicodedata

text = unicodedata.normalize("NFC", text)
```

The textbook includes examples in Hindi, Bengali, and Telugu. Check that
your editor, terminal, notebook, and data files use UTF-8 encoding and a
font that supports the relevant scripts.

## Datasets and model resources

The textbook discusses or demonstrates resources such as IndicCorp,
Samanantar, FLORES-200, BHT25, IndicGLUE, IndicXTREME, IndoWordNet,
Universal Dependencies treebanks, IndicTTS, and Shrutilipi.

Dataset availability, versions, language coverage, and licence terms may
change. Before downloading, redistributing, or using a dataset or
pretrained model:

-   Consult its official project page or model card.
-   Check the licence and permitted uses.
-   Follow any attribution, citation, or access requirements.
-   Do not assume that a resource suitable for research is automatically
    cleared for commercial use.

Large datasets and model weights may not be stored in this GitHub
repository. Use the original resource providers' download instructions
where applicable.

## Reproducibility

For reproducible experiments:

-   Record your Python and package versions.
-   Use the same preprocessing and evaluation settings when comparing
    systems.
-   Set random seeds where supported.
-   Record the dataset version, model checkpoint, and
    train/validation/test split.
-   Report the hardware and relevant training settings for
    computationally intensive experiments.

After setting up a working environment, you can save its package
versions with:

``` bash
pip freeze > requirements.txt
```

## How to use this repository with the textbook

The notebooks and scripts are supplementary learning materials. Read the
relevant textbook section first, then use the corresponding code to
reproduce the example or explore it further. Small illustrative examples
are intended to explain concepts; they should not automatically be
treated as benchmark experiments or production-ready systems.

If a notebook uses a dataset or pretrained model that is not included
here, refer to the source and download instructions cited in the
notebook or textbook.

## Contributions and issue reports

Suggestions, corrections, and reports of reproducible code issues are
welcome. When reporting an issue, please include:

-   The chapter and notebook or script name.
-   Your operating system and Python version.
-   The command or notebook cell that produced the issue.
-   The complete error message, with private information removed.
-   Relevant package and model versions.

Please avoid uploading copyrighted datasets, private information,
credentials, or large model files without confirming that redistribution
is permitted.

## Citation

If you use this repository in teaching, research, or another academic
work, please cite the textbook once its final bibliographic details are
available. Until then, a provisional citation is:

> Sani, Sudeshna. *Natural Language Processing for Indian Languages*.
> Companion code repository, https://github.com/SSanpui/NLP_Text_book.

Please replace this provisional citation with the final publisher, year,
edition, and ISBN details after publication.

## Licence

A repository licence has not been specified in this README. Until a
licence is added by the repository owner, **do not assume that the code
or other materials are released for unrestricted reuse or
redistribution**. Any third-party datasets, pretrained models, and other
resources remain subject to their own licences and terms.

------------------------------------------------------------------------

**Author:** Prof. Sudeshna Sani\
**Repository:** https://github.com/SSanpui/NLP_Text_book
