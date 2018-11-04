### Will you make source corpora available?

Unfortunately, we cannot provide the corpora due to the copyrights. The PubMed abstracts can be downloaded from https://www.ncbi.nlm.nih.gov/pubmed. The MIMIC-III Clinical Database can be downloaded from https://physionet.org/works/MIMICIIIClinicalDatabase/access.shtml.

### Where can I find the code to preprocess the text?

The preprocessing methods can be found in the [`src`](https://github.com/ncbi-nlp/BioSentVec/tree/master/src) folder. In general, the text was first tokenized using NLTK and then lowercased.

### Where can I find the code to generate the models?

The bash scripts can be found in the [`src`](https://github.com/ncbi-nlp/BioSentVec/tree/master/src) folder.

### How do I cite BioSentVec?

```
@article{chen2018biosentvec,
  title={BioSentVec: creating sentence embeddings for biomedical texts},
  author={Chen, Qingyu and Peng, Yifan and Lu, Zhiyong},
  journal={arXiv preprint arXiv:1810.09302},
  year={2018}
}
```
