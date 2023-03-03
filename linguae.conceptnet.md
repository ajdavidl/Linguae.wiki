# linguae.conceptnet package

## Submodules

## linguae.conceptnet.conceptnet module

”
Module to query Conceptnet, an open, multilingual knowledge graph.
[https://conceptnet.io/](https://conceptnet.io/)


### linguae.conceptnet.conceptnet.conceptnetQuery(language, word, num=20)
Query Conceptnet multilingual knowledge graph

Receive a language and a word and query the Conceptnet API.


* **Parameters**

    
    * **language** (*str*) – Language of the word.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **word** (*str*) – word to be queried.


    * **num** (*integer*) – number of edges in the knowledge graph to be returned.



* **Returns**

    String with the concepts in the knowledge graph.



* **Return type**

    str


### Examples

```python
>>> s = linguae.conceptnetQuery('en','language',5)
>>> print(s)
Concepts related to language:
1) French (en) IsA a language (en)
2) Spanish (en) IsA language (en)
3) english (en) RelatedTo language (en)
4) German (en) IsA a language (en)
5) Language (en) UsedFor communication (en)
>>> s = linguae.conceptnetQuery('pt','idioma',5)
>>> print(s)
Concepts related to idioma:
1) idioma (pt) Synonym language (en)
2) idioma (pt) Synonym dialect (en)
3) língua (pt) Synonym idioma (pt)
4) idioma (pt) Synonym natural language (en)
5) idioma (pt) Synonym língua (pt)
```

## Module contents

”
Module to query Conceptnet, an open, multilingual knowledge graph.
[https://conceptnet.io/](https://conceptnet.io/)
