# linguae.verbConjugation package

## Submodules

## linguae.verbConjugation.verbConjugation module

Module for verb conjugation of any Verb using Machine Learning for French, Spanish, Portuguese, Italian and Romanian.
It uses verbecc package under the hood.
[https://github.com/bretttolbert/verbecc](https://github.com/bretttolbert/verbecc)


### linguae.verbConjugation.verbConjugation.conjugation(language, verb)
Conjugate a verb from given language.

It uses the verbecc package under the hood.


* **Parameters**

    
    * **language** (*str*) – Language of the text.
    example: ‘pt’, ‘es’, ‘fr’, ‘ro’, ‘it’


    * **verb** (*str*) – verb to be conjugated.



* **Returns**

    String with the verb conjugation in json format.



* **Return type**

    str


### Examples

```python
>>> linguae.conjugation('pt','aprender')
>>> linguae.conjugation('es','aprender')
>>> linguae.conjugation('it','imparare')
```


### linguae.verbConjugation.verbConjugation.verbix(language, verb)
Open browser and query the Verbix site


* **Parameters**

    
    * **language** (*str*) – Language of the text.
    examples: ‘portuguese’, ‘spanish’, ‘french’, ‘english’, ‘italian’, ‘german’


    * **verb** (*str*) – verb to be conjugated


### Examples

```python
>>> linguae.verbix('english','learn')
https://www.verbix.com/webverbix/english/learn
>>> linguae.verbix('portuguese','aprender')
https://www.verbix.com/webverbix/portuguese/aprender
>>> linguae.verbix('spanish','aprender')
https://www.verbix.com/webverbix/spanish/aprender
```

## Module contents
