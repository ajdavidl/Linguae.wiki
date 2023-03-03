# linguae.wordVector package

## Submodules

## linguae.wordVector.wordVector module

Module to explore word similarity using pre-trained word embeddings.


### linguae.wordVector.wordVector.loadWordVectors(language)
Load word vectors from the desired language.

It uses the MUSE pre-trained word embeddings and gensim KeyedVectors model.


* **Parameters**

    **language** (*str*) – Language of the word.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘it’



* **Returns**

    A gensim model with the word vectors loaded.



* **Return type**

    gensim KeyedVectors model


### Examples

```python
>>> engVectors = linguae.loadWordVectors('en')
>>> porVectors = linguae.loadWordVectors('pt')
```


### linguae.wordVector.wordVector.similarWords(fromLanguageVectors, word, toLanguagesVectors=[])
Get similar words with word embeddings.

It receives the loaded word vectors model from one language;
Then load a vector from a given word;
and then gives the most similar words in each model given.

It uses the gensim KeyedVectors model.


* **Parameters**

    
    * **fromLanguageVectors** (*gensim KeyedVectors model*) – The model load with the function loadWordVectors.
    Alternatively, the model given by the funtion gensim.models.KeyedVectors.load_word2vec_format.


    * **word** (*str*) – word to be queried.


    * **toLanguagesVectors** (*list** of **gensim KeyedVectors models*) – MUSE models from other languages loaded by the function loadWordVectors.



* **Returns**

    String with the similar words.



* **Return type**

    str


### Examples

```python
>>> engVectors = linguae.loadWordVectors('en')
>>> porVectors = linguae.loadWordVectors('pt')
>>> spaVectors = linguae.loadWordVectors('es')
>>> print(linguae.similarWords(engVectors, 'language', [porVectors, spaVectors]))
>>> print(linguae.similarWords(porVectors, 'idioma', [engVectors, spaVectors]))
```

## Module contents

Module to explore word similarity using pre-trained word embeddings.
