# linguae.sentiment package

## Submodules

## linguae.sentiment.sentiment module

Module to get the sentiment/polarity of words and sentences.


### linguae.sentiment.sentiment.loadSentiment(language)
Load sentiments lexicon of different languages.

It reads the xml file with the sentiments of a word.


* **Parameters**

    **language** (*str*) – Language to be loaded.
    examples: ‘en’, ‘fr’, ‘pt’, ‘it’, ‘es’, ‘de’



* **Returns**

    
    * *Python Dictionary*


    * *Dictionary with the word on keys and polarities on values*


    * *None if language not supported.*



### Examples

```python
>>> engLex = linguae.loadSentiment('en')
>>> porLex = linguae.loadSentiment('pt')
```


### linguae.sentiment.sentiment.polarity(dictionary, word)
Get the sentiment associated to a word.

It receives a dictionary with sentiments and it prints the polarity of a word.


* **Parameters**

    
    * **dictionary** (*dict*) – Dictionary with the sentiments. The dictionary is loaded in function “loadSentiment”.


    * **word** (*string*) – String with the word to be queried.



* **Return type**

    Prints the polarity of a word.


### Examples

```python
>>> engLex = linguae.loadSentiment('en')
>>> linguae.polarity(engLex, 'good')
0.7
>>> linguae.polarity(engLex, 'bad')
-0.7
>>> porLex = linguae.loadSentiment('pt')
>>> linguae.polarity(porLex, 'bom')
1
>>> linguae.polarity(porLex, 'ruim')
-1
```


### linguae.sentiment.sentiment.sentenceSentiment(sentence)
Get the sentiment associated to a sentence.

Only English language.

It loads TextBlob sentiment analysis model and prints the polarity and subjectivity of a sentence.


* **Parameters**

    **sentence** (*str*) – String with a sentence to be analysed.



* **Return type**

    Prints the polarity and subjectivity of a word.


### Examples

```python
>>> linguae.sentenceSentiment('Learning languages is good.')
Sentiment(polarity=0.7, subjectivity=0.6000000000000001)
```

## Module contents

Module to get the sentiment/polarity of words and sentences.
