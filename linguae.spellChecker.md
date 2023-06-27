# linguae.spellChecker package

## Submodules

## linguae.spellChecker.spellChecker module

Module to check the spelling of words.


### linguae.spellChecker.spellChecker.spellchecker(language, text, distance=1)
Check the spelling of words

It uses the pyspellchecker package under the hood.


* **Parameters**

    
    * **lang** (*str*) – Language of the model.
    example: ‘en’, ‘es’, ‘fr’, ‘pt’, ‘de’, ‘ru’, ‘ar’, ‘eu’, ‘lv’.


    * **text** (*str*) – Text to be checked.


### Examples

```python
>>> linguae.spellchecker('en','I am studing languajes!')
studing :
corrections: studying
candidates: {'studding', 'studying'}
languajes :
corrections: languages
candidates: {'languages'}
>>> linguae.spellchecker('pt','Aprendu linguaz!')
linguaz :
corrections: lingua
candidates: {'lingua', 'linguas'}
aprendu :
corrections: aprendi
candidates: {'aprenda', 'aprendeu', 'aprende', 'aprendi', 'aprendo'}
```

## Module contents

Module to check the spelling of words.
