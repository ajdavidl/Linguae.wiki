# linguae.stemming package

## Submodules

## linguae.stemming.stemming module

Module to do stemming task


### linguae.stemming.stemming.stem(language, token)
Stem a given token.

This function receives the language name and the token and performs the stemming task.
It uses the nltk.stem module.


* **Parameters**

    
    * **language** (*str*) – Language of the stemming model. Only Portuguese and English is supported.
    example: ‘en’, ‘pt’


    * **token** (*str*) – The word to be used in the task.



* **Returns**

    String with the root of the token.



* **Return type**

    str


### Examples

```python
>>> linguae.stem('en','languages')
'languag'
>>> linguae.stem('pt','idiomas')
'idiom'
```

## Module contents

Module to do stemming task
