# linguae.numspell package

## Submodules

## linguae.numspell.numspell module

Module that converts integer numbers in its spelling.


### linguae.numspell.numspell.num2words(lang, num)
This function takes a language and an integer between 0 and 999,999 and returns a string with the cardinal number spelling for that language.


* **Parameters**

    
    * **language** (*str*) – Language desired.
    example: ‘en’, ‘pt’, ‘es’, ‘it’, ‘fr’, ‘de’


    * **num** (*int*) – The integer to be converted to words. Must be between 0 and 999,999.



* **Returns**

    **str**



* **Return type**

    A string with the cardinal number spelling in the languages asked.


### Examples

```python
>>> linguae.num2words('en', 123456)
'one hundred twenty three thousand four hundred fifty six'
>>> linguae.num2words('es', 123456)
'ciento veinte y tres mil cuatrocientos cincuenta y seis'
>>> linguae.num2words('pt',123456)
'cento e vinte e três mil quatrocentos e cinquenta e seis'
```

## Module contents

Module that converts integer numbers in its spelling.
