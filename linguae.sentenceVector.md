# linguae.sentenceVector package

## Submodules

## linguae.sentenceVector.sentenceVector module

Module to explore sentence similarity using sentence transformer python package (SBERT).


### linguae.sentenceVector.sentenceVector.encodeSentence(model, sentences)
Computes sentence embeddings using sentence_transformers package.


* **Parameters**

    
    * **model** (*'sentence_transformers.SentenceTransformer.SentenceTransformer' model.*) – Sentence transformer model


    * **sentences** (*Union**[**str**, **List**[**str**]**]*) – The sentences to embed.



* **Return type**

    A list of tensors is returned.


### Examples

```python
>>> sentTransfModel = linguae.loadSentenceTransformerModel()
>>> linguae.encodeSentence(sentTransfModel, 'Learn languages is good.')
```

It’s also possible to encode a list of sentences.

```python
>>> sentTransfModel = linguae.loadSentenceTransformerModel()
>>> linguae.encodeSentence(sentTransfModel, ['Learn languages is good.', 'I like to learn languages.'])
```


### linguae.sentenceVector.sentenceVector.loadSentenceTransformerModel()
Load a SentenceTransformer model.

It uses the sentence_transformers package to load a multilingual model.


* **Returns**

    A ‘sentence_transformers.SentenceTransformer.SentenceTransformer’ model.



* **Return type**

    SentenceTransformer model


### Examples

```python
>>> sentTransfModel = linguae.loadSentenceTransformerModel()
>>> linguae.encodeSentence(sentTransfModel, 'Learn languages is good.')
```


### linguae.sentenceVector.sentenceVector.similarSentences(model, querySentence, listSentences, querySentenceTensor=None, listSentencesTensors=None, nrSentencesReturned=10)
Gives the most similar sentences from a query sentence using the sentence transformer model.


* **Parameters**

    
    * **model** (*'sentence_transformers.SentenceTransformer.SentenceTransformer' model.*) – Sentence transformer model.


    * **querySentence** (*str*) – Sentence to be queried.


    * **listSentences** (*List**[**str**]*) – Sentences to be searched.


    * **querySentenceTensor** (*torch.Tensor*) – The query sentence embedding. If None, the tensor is calculated.


    * **listSentencesTensors** (*torch.Tensor*) – The list sentences’ tensors. If None, the tensor is calculated.


    * **nrSentencesReturned** (*int** (**default=10**)*) – number of sentences to be returned.



* **Returns**

    String with the most similar sentences.



* **Return type**

    str


### Examples

```python
>>> sentTransfModel = linguae.loadSentenceTransformerModel()
>>> listEnglishSentences = linguae.loadLanguageTatoeba('eng')
>>> listEnglishSentencesSample = listEnglishSentences[:10000]
>>> print(linguae.similarSentences(sentTransfModel, 'Learn languages is good', listEnglishSentencesSample))
```

You can pass the tensors of the query sentence and the tensors of the sentences in the list.

```python
>>> sentTransfModel = linguae.loadSentenceTransformerModel()
>>> listEnglishSentences = linguae.loadLanguageTatoeba('eng')
>>> myListOfSentences = listEnglishSentences[:10000]
>>> myListOfSentencesTensors = linguae.encodeSentence(sentTransfModel, myListOfSentences)
>>> mySentenceQuery = 'Learning languages is good.'
>>> mySentenceQueryTensor = linguae.encodeSentence(sentTransfModel, mySentenceQuery)
>>> print(linguae.similarSentences(sentTransfModel, mySentenceQuery, myListOfSentences, mySentenceQueryTensor, myListOfSentencesTensors))
```

## Module contents

Module to explore sentence similarity using sentence transformer python package (SBERT).
