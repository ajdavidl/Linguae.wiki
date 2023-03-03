# linguae.parsing package

## Submodules

## linguae.parsing.parse module

Module to parse sentences and give the part-of-speech tags.


### linguae.parsing.parse.loadSpacyModel(language)
Load the Spacy Model for one language.


* **Parameters**

    **language** (*str*) – Language of the text.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘it’



* **Returns**

    SpaCy model for the language selected.



* **Return type**

    class spacy.lang


### Examples

```python
>>> import linguae
>>> eng = linguae.loadSpacyModel('en')
>>> por = linguae.loadSpacyModel('pt')
```


### linguae.parsing.parse.parse(language, sentence)
Parse text from given language.

It uses the SpaCy package under the hood.


* **Parameters**

    
    * **language** (*str*) – Language of the text.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘it’


    * **sentence** (*str*) – Text to be parsed



* **Returns**

    String with the token, pos, tags and dependencies in a table format.



* **Return type**

    str


### Examples

```python
>>> import linguae
>>> print(linguae.parse('en','I love languages.'))
>>> print(linguae.parse('pt','Eu amo idiomas.'))
```


### linguae.parsing.parse.parseSpacy(model, sentence)
Parse text using spaCy model.


* **Parameters**

    
    * **model** (*spacy.lang*) – SpaCy Language model.


    * **sentence** (*str*) – Text to be parsed.



* **Returns**

    String with the token, pos, tags and dependencies in a table format.



* **Return type**

    str


### Examples

```python
>>> import linguae
>>> eng = linguae.loadSpacyModel('en')
>>> print(linguae.parseSpacy(eng,'I love languages.'))
>>> por = linguae.loadSpacyModel('pt')
>>> print(linguae.parseSpacy(por,'Eu amo idiomas.'))
```

## Module contents

Module to parse sentences and give the part-of-speech tags.
