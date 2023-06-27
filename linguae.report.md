# linguae.report package

## Submodules

## linguae.report.report module

Module to generate a command line report


### linguae.report.report.sentenceReport(language, sentence)
Makes a report about sentences.


* **Parameters**

    
    * **language** (*str*) – Language of the text.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘it’


    * **sentence** (*str*) – Thw sentence that will be analysed in the report.


### Examples

```python
>>> linguae.sentenceReport('en', 'Learn languages is good')
>>> linguae.sentenceReport('pt', 'Aprender idiomas é divertido.')
```


### linguae.report.report.wordReport(language, word)
Makes a report about words.


* **Parameters**

    
    * **language** (*str*) – Language of the text.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘it’


    * **word** (*str*) – Thw word that will be analysed in the report.


### Examples

```python
>>> linguae.wordReport('en','language')
>>> linguae.wordReport('pt','idioma')
```

## Module contents

Module to generate a command line report
