# linguae.translation package

## Submodules

## linguae.translation.translate module

Module to translate sentences between languages.


### linguae.translation.translate.googleTranslate(from_language, to_language, text)
Open browser and query Google translate site.


* **Parameters**

    
    * **from_language** (*str*) – Language of the text.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **to_language** (*str*) – Language that the text will be translated
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **text** (*str*) – Text to be translated


### Examples

```python
>>> linguae.googleTranslate('pt','en','Aprender idiomas é divertido.')
https://translate.google.com.br/?sl=pt&tl=en&text=Aprender%20idiomas%20é%20divertido.&op=translate
```


### linguae.translation.translate.translate(from_language, to_language, text)
Translate text from one language to another.

It uses the textblob package under the hood.


* **Parameters**

    
    * **from_language** (*str*) – Language of the text.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **to_language** (*str*) – Language that the text will be translated
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **text** (*str*) – Text to be translated



* **Returns**

    String with the text translated in the language asked.



* **Return type**

    str


### Examples

```python
>>> linguae.translate('pt','en','Aprender idiomas é divertido.')
'Learning languages is fun.'
```

## Module contents

Module to translate sentences between languages.
