# linguae.ner package

## Submodules

## linguae.ner.ner module

Named Entity Recognition module


### linguae.ner.ner.dbpediaEntityLink(language, sentence)
Link entities from sentence to dbpedia knowledge base.


* **Parameters**

    
    * **language** (*str*) – Language of the text.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘it’


    * **sentence** (*str*) – Sentence to be queried.



* **Returns**

    String with the entities extracted from the sentence.



* **Return type**

    str



### linguae.ner.ner.nerSpacy(model, sentence)
Get entities from text using spaCy model.


* **Parameters**

    
    * **model** (*spacy.lang*) – SpaCy Language model. Load from linguae.parsing.parse.loadSpacyModel function.


    * **sentence** (*str*) – Text to be parsed.



* **Returns**

    String with the entities.



* **Return type**

    str


### Examples

```python
>>> nlp_en = linguae.loadSpacyModel('en')
>>> s = linguae.nerSpacy(nlp_en,'The English language is spoken in England.')
>>> print(s)
Token → Label
English → LANGUAGE
England → GPE
```

```python
>>> nlp_pt = linguae.loadSpacyModel('pt')
>>> s = linguae.nerSpacy(nlp_en,'A língua portuguesa é falada no Brasil.')
>>> print(s)
Token → Label
Brasil → GPE
```

## Module contents

Named Entity Recognition module
