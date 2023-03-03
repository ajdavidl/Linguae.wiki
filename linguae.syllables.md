# linguae.syllables package

## Submodules

## linguae.syllables.syllables module

Module to split words in syllables


### linguae.syllables.syllables.loadHyphenator(language)
Load the Hyphenator Model for one language.

It uses the Hyphenator package under the hood.


* **Parameters**

    **language** (*str*) – Language of the text.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘it’



* **Returns**

    
    * *class hyphen.hyphenator.Hyphenator.* – Hyphenator model for the language selected.


    * *See also* – ——–


    * **linguae.syllables** (*Split the given word in syllables.*) – .. rubric:: Examples


    * *>>> eng = linguae.loadHyphenator(‘en’)*


    * *>>> por = linguae.loadHyphenator(‘pt’)*




### linguae.syllables.syllables.syllables(model, word)
Split the given word in syllables.

It uses the Hyphenator package under the hood.


* **Parameters**

    
    * **model** (*class hyphen.hyphenator.Hyphenator.*) – Hyphenator model.


    * **word** (*str*) – word to be split



* **Returns**

    
    * *str* – String with word’s syllables.


    * *See also* – ——–


    * **linguae.loadHyphenator** (*Load the Hyphenator Model for one language.*) – .. rubric:: Examples


    * *>>> eng = linguae.loadHyphenator(‘en’)*


    * *>>> linguae.syllables(eng, ‘language’)*


    * *’lan-guage’*


    * *>>> por = linguae.loadHyphenator(‘pt’)*


    * *>>> linguae.syllables(por, ‘idioma’)*


    * *’idi-o-ma’*



## Module contents

Module to split words in syllables
