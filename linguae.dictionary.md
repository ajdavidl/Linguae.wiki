# linguae.dictionary package

## Submodules

## linguae.dictionary.dictionaries module

Module with functions that query dictionaries


### linguae.dictionary.dictionaries.dictionary_com(word)
Open browser and query the English dictionary.com.


* **Parameters**

    **word** (*str*) – word


### Examples

```python
>>> linguae.dictionary_com('language')
https://www.dictionary.com/browse/language
```


### linguae.dictionary.dictionaries.dlerae(word)
Open browser and query the Diccionario de la lengua española.


* **Parameters**

    **word** (*str*) – word


### Examples

```python
>>> linguae.dlerae('idioma')
https://dle.rae.es/idioma?m=form
```


### linguae.dictionary.dictionaries.glosbe(from_language, to_language, word)
Open browser and query the multilingual Glosbe dictionary.


* **Parameters**

    
    * **from_language** (*str*) – Language of the text.
    examples: ‘en’, ‘pt’, ‘es’, ‘fr’


    * **to_language** (*str*) – Language that the text will be translated
    examples: ‘en’, ‘pt’, ‘es’, ‘fr’


    * **word** (*str*) – word


### Examples

```python
>>> linguae.glosbe('pt','en','idioma')
https://glosbe.com/pt/en/idioma
>>> linguae.glosbe('en','es','language')
https://glosbe.com/en/es/language
```


### linguae.dictionary.dictionaries.linguee(from_language, to_language, word)
Open browser and query the multilingual Linguee dictionary.


* **Parameters**

    
    * **from_language** (*str*) – Language of the text.
    examples: ‘english’, ‘portuguese’, ‘spanish’, ‘french’


    * **to_language** (*str*) – Language that the text will be translated
    examples: ‘english’, ‘portuguese’, ‘spanish’, ‘french’


    * **word** (*str*) – word


### Examples

```python
>>> linguae.linguee('portuguese','english','idioma')
https://www.linguee.com/portuguese-english/search?source=portuguese&query=idioma
>>> linguae.linguee('english','spanish','language')
https://www.linguee.com/english-spanish/search?source=english&query=language
```


### linguae.dictionary.dictionaries.pons(from_language, to_language, word)
Open browser and query the multilingual Pons dictionary.


* **Parameters**

    
    * **from_language** (*str*) – Language of the text.
    examples: ‘english’, ‘portuguese’, ‘spanish’, ‘french’, ‘german’


    * **to_language** (*str*) – Language that the text will be translated
    examples: ‘english’, ‘portuguese’, ‘spanish’, ‘french’, ‘german’


    * **word** (*str*) – word


### Examples

```python
>>> linguae.pons('portuguese','english','idioma')
https://en.pons.com/translate/portuguese-english/idioma
>>> linguae.pons('english','spanish','language')
https://en.pons.com/translate/english-spanish/language
```


### linguae.dictionary.dictionaries.priberam(word)
Open browser and query the Portuguese Priberam dictionary.


* **Parameters**

    **word** (*str*) – word


### Examples

```python
>>> linguae.priberam('idioma')
https://dicionario.priberam.org/idioma
```


### linguae.dictionary.dictionaries.sinomimos(word)
Open browser and query the Portuguese Sinonimos dictionary.


* **Parameters**

    **word** (*str*) – word


### Examples

```python
>>> linguae.sinomimos('idioma')
https://www.sinonimos.com.br/idioma/
```


### linguae.dictionary.dictionaries.thesaurus(word)
Open browser and query the English thesaurus dictionary.


* **Parameters**

    **word** (*str*) – word


### Examples

```python
>>> linguae.thesaurus('language')
https://www.thesaurus.com/browse/language
```


### linguae.dictionary.dictionaries.wordReference(language, word)
Open browser and query the WordReference dictionary.


* **Parameters**

    
    * **language** (*str*) – Language of the word.
    examples: ‘en’, ‘es’, ‘ca’, ‘it’


    * **word** (*str*) – word


### Examples

```python
>>> linguae.wordReference('en','language')
https://www.wordreference.com/definition/language
>>> linguae.wordReference('es','idioma')
https://www.wordreference.com/definicion/idioma
```

## linguae.dictionary.wiktionary module

Module to query Wiktionary


### linguae.dictionary.wiktionary.wiktionaryQuery(language, word)
Receive a language and a word and gives definitions from Wiktionary.

Use WiktionaryParser package under the hood.


* **Parameters**

    
    * **language** (*str*) – Language of the text.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘it’


    * **word** (*str*) – word to be queried.



* **Returns**

    String with the definitions.



* **Return type**

    str


### Examples

```python
>>> s = linguae.wiktionaryQuery('en', 'language')
>>> print(s)
Definitions: language (countable and uncountable, plural languages)
(countable) A body of words, and set of methods of combining them (called a grammar), understood by a community and used as a form of communication.
(uncountable) The ability to communicate using words.
(uncountable) A sublanguage: the slang of a particular community or jargon of a particular specialist field.
(countable, uncountable, figuratively) The expression of thought (the communication of meaning) in a specified way; that which communicates something, as language does.
(countable, uncountable) A body of sounds, signs and/or signals by which animals communicate, and by which plants are sometimes also thought to communicate.
(computing, countable) A computer language; a machine language.
(uncountable) Manner of expression.
(uncountable) The particular words used in a speech or a passage of text.
(uncountable) Profanity.
>>> s = linguae.wiktionaryQuery('pt', 'idioma')
>>> print(s)
Definitions: idioma m (plural idiomas)
language (form of communication using words and structured with grammar)
```

## Module contents

Module with functions that queries dictionaries
