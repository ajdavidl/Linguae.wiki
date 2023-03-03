# linguae.wordFrequency package

## Submodules

## linguae.wordFrequency.wordFrequency module

Module to give the frequency of a word.


### linguae.wordFrequency.wordFrequency.wordFreq(language, word)
Get the frequency of word in a given language.

It uses the wordfreq package under the hood.


* **Parameters**

    
    * **language** (*str*) – Language of the word.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘it’


    * **word** (*str*) – word to be queried.



* **Returns**

    String with with the number of frequency.



* **Return type**

    str


### Examples

```python
>>> linguae.wordFreq('en', 'the')
'0.0537'
>>> linguae.wordFreq('en', 'language')
'0.000126'
>>> linguae.wordFreq('pt', 'de')
'0.0479'
>>> linguae.wordFreq('pt', 'idioma')
'1.95e-05'
```

## Module contents

Module to give the frequency of a word.
