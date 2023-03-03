# linguae.textSamples package

## Submodules

## linguae.textSamples.textSamples module

Module to present text samples


### linguae.textSamples.textSamples.textSamples(listSentences, expression, num=20)
Return the text samples of an expression in a list of sentences.


* **Parameters**

    
    * **listSentences** (*list*) – List of sentences.


    * **expression** (*str*) – words


    * **num** (*integer*) – number of examples to show.



* **Returns**

    String with the examples of sentences with the given expression.



* **Return type**

    str


### Examples

```python
>>> engList = linguae.loadLanguageTatoeba('eng')
>>> print(linguae.textSamples(engList, 'language'))
>>> porList = linguae.loadLanguageTatoeba('por')
>>> print(linguae.textSamples(porList, 'idioma'))
```

## Module contents

Module to present text samples given words
