# linguae.tatoeba package

## Submodules

## linguae.tatoeba.tatoeba module

Module to load tatoeba data and query tatoeba site


### linguae.tatoeba.tatoeba.loadLanguageTatoeba(language)
Load tatoeba sentences.

It reads the csv file from Tatoeba and returns a list with the sentences.


* **Parameters**

    **language** (*str*) – Language desired.
    example: ‘eng’, ‘por’, ‘spa’, ‘fra’, ‘deu’, ‘ron’, ‘ita’



* **Returns**

    List of sentences from the desired language.



* **Return type**

    list


### Examples

```python
>>> engList = linguae.loadLanguageTatoeba('eng')
>>> print(engList[:5])
>>> porList = linguae.loadLanguageTatoeba('por')
>>> print(porList[:5])
```


### linguae.tatoeba.tatoeba.loadTatoeba()
Load tatoeba sentences.

It reads the csv file from Tatoeba and returns a Pandas dataframe with the sentences.


* **Parameters**

    **parameters** (*No*) – 



* **Returns**

    **Pandas data frame with 3 columns**



* **Return type**

    “index”, “language”, “sentence”


### Examples

```python
>>> dfTatoeba = linguae.loadTatoeba()
>>> dfTatoeba.info()
```


### linguae.tatoeba.tatoeba.tatoebaSite(text, from_language, to_language=None)
Open browser and query tatoeba site.


* **Parameters**

    
    * **text** (*str*) – Text to be queried


    * **from_language** (*str*) – Language of the text.
    example: ‘eng’, ‘por’, ‘spa’, ‘fre’, ‘deu’


    * **to_language** (*str** (**optional**)*) – Language that the text will be translated
    example: ‘eng’, ‘por’, ‘spa’, ‘fre’, ‘deu’


### Examples

```python
>>> linguae.tatoebaSite('language','eng')
https://tatoeba.org/en/sentences/search?from=eng&query=language
>>> linguae.tatoebaSite('idioma','por','eng')
https://tatoeba.org/en/sentences/search?from=por&query=idioma&to=eng
```

## Module contents

Module to load and tatoeba data and query tatoeba site
