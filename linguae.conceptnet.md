# linguae.conceptnet package

## Submodules

## linguae.conceptnet.conceptnet module

”
Module to query Conceptnet, an open, multilingual knowledge graph.
[https://conceptnet.io/](https://conceptnet.io/)


### linguae.conceptnet.conceptnet.conceptnetQuery(language, word, num=20)
Query Conceptnet multilingual knowledge graph

Receive a language and a word and query the Conceptnet API.


* **Parameters**

    
    * **language** (*str*) – Language of the word.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **word** (*str*) – word to be queried.


    * **num** (*integer*) – number of edges in the knowledge graph to be returned.



* **Returns**

    String with the concepts in the knowledge graph.



* **Return type**

    str


### Examples

```python
>>> s = linguae.conceptnetQuery('en','language',5)
>>> print(s)
Concepts related to language:
1) French (en) IsA a language (en)
2) Spanish (en) IsA language (en)
3) english (en) RelatedTo language (en)
4) German (en) IsA a language (en)
5) Language (en) UsedFor communication (en)
>>> s = linguae.conceptnetQuery('pt','idioma',5)
>>> print(s)
Concepts related to idioma:
1) idioma (pt) Synonym language (en)
2) idioma (pt) Synonym dialect (en)
3) língua (pt) Synonym idioma (pt)
4) idioma (pt) Synonym natural language (en)
5) idioma (pt) Synonym língua (pt)
```


### linguae.conceptnet.conceptnet.conceptnetSite(language, word)
Open browser and query the Conceptnet site.


* **Parameters**

    
    * **language** (*str*) – Language of the word.
    examples: ‘en’, ‘es’, ‘fr’, ‘it’, ‘de’, ‘pt, ‘nl’


    * **word** (*str*) – word


### Examples

```python
>>> linguae.wikwik('en','language')
https://en.wikwik.org/language
>>> linguae.wikwik('es','idioma')
https://es.wikwik.org/idioma
```


### linguae.conceptnet.conceptnet.loadConceptnetNumberbatch()
Load word vectors from the Conceptnet Numberbatch.

It uses the Conceptnet word embeddings and gensim KeyedVectors model.


* **Returns**

    A gensim model with the word vectors loaded.



* **Return type**

    gensim KeyedVectors model


### Examples

```python
>>> numberbatch = linguae.loadConceptnetNumberbatch()
```


### linguae.conceptnet.conceptnet.similarConcepts(conceptnetVectors, language, word, topn=20)
Get similar words with Conceptnet Numberbatch word embeddings.

It receives the loaded word vectors model from one language;
Then load a vector from a given word;
and then gives the most similar words in each model given.

It uses the gensim KeyedVectors model.


* **Parameters**

    
    * **conceptnetVectors** (*gensim KeyedVectors model*) – The model load with the function loadConceptnetNumberbatch.
    Alternatively, the model given by the funtion gensim.models.KeyedVectors.load_word2vec_format.


    * **language** (*str*) – Language of the word.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘it’


    * **word** (*str*) – word to be queried.


    * **topn** (*int*) – The number of words to be returned.



* **Returns**

    String with the similar words.



* **Return type**

    str


### Examples

```python
>>> numberbatch = linguae.loadConceptnetNumberbatch()
>>> s = linguae.similarConcepts(numberbatch, 'en', 'language', 20)
>>> print(s)
```

## Module contents

”
Module to query Conceptnet, an open, multilingual knowledge graph.
[https://conceptnet.io/](https://conceptnet.io/)
