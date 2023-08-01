# linguae.languages package

## Submodules

## linguae.languages.english module

English Class language


### _class_ linguae.languages.english.English()
Bases: `Language`

Class English Language to centralize functions


#### BertEnglish()

* **Type**

    a Pipeline object from the transformers package with the Bloom model loaded.



#### GPTEnglish()

* **Type**

    a Pipeline object from the transformers package with the GPT-2 model loaded.



#### Sentiment_()

* **Type**

    a python dictionary with the English Lexicon.



#### deleteBertEnglish()
Delete the Bert English Language model


#### deleteGPTEnglishModel()
Delete the English GPT Language model.


#### dialoGPT(numberOfLines=20)
Create a chatbot using the DialoGPT-medium model.

The code of the function was adapted from “[https://huggingface.co/microsoft/DialoGPT-medium](https://huggingface.co/microsoft/DialoGPT-medium)”.


* **Parameters**

    **numberOfLines** (*integer** (**default = 20**)*) – The number of questions/sentences to send to the chatbot.



#### dictionary_com(word)
Open browser and query the English dictionary.com.


* **Parameters**

    **word** (*str*) – word



#### fillMaskBert(maskedSentence)
Fill the mask tag on the masked Sentence.


* **Parameters**

    **maskedSentence** (*str*) – The masked sentence to be used by the language model.



* **Returns**

    String with the words that fill the mask and their score.



* **Return type**

    str



#### generateTextGPTEnglish(textSeed, textSize=80)
Generate texts using the English GPT language model.


* **Parameters**

    
    * **textSeed** (*str*) – The text to be used by the language model as a seed.


    * **textSize** (*integer*) – The number of words to be generated.



* **Returns**

    String with the seed text and all text generated.



* **Return type**

    str



#### sentenceSentiment(sentence)
Get the sentiment associated to a sentence.

It loads TextBlob sentiment analysis model and prints the polarity and subjectivity of a sentence.


* **Parameters**

    **sentence** (*str*) – String with a sentence to be analysed.



* **Return type**

    Prints the polarity and subjectivity of a word.



#### stem(token)
Stem a given token.


* **Parameters**

    **token** (*str*) – The word to be used in the task.



* **Returns**

    String with the root of the token.



* **Return type**

    str



#### thesaurus(word)
Open browser and query the English Thesaurus dictionary.


* **Parameters**

    **word** (*str*) – word



#### wordReference(word)
Open browser and query the WordReference dictionary.


* **Parameters**

    **word** (*str*) – word



#### wordSentiment(word)
Get the sentiment associated to a word.


* **Parameters**

    **word** (*string*) – String with the word to be queried.



* **Return type**

    Print the polarity of a word.


## linguae.languages.french module

French Class language


### _class_ linguae.languages.french.French()
Bases: `Language`

Class French Language to centralize functions


#### Sentiment_()
python dictionary with the French Lexicon


* **Type**

    dict



#### sentiment(word)
Get the sentiment associated to a word.


* **Parameters**

    **word** (*string*) – String with the word to be queried.



* **Return type**

    Print the polarity of a word.


## linguae.languages.german module

German Class language


### _class_ linguae.languages.german.German()
Bases: `Language`

Class German Language to centralize functions


#### Sentiment_()
python dictionary with the German Lexicon


* **Type**

    dict



#### sentiment(word)
Get the sentiment associated to a word.


* **Parameters**

    **word** (*string*) – String with the word to be queried.



* **Return type**

    Print the polarity of a word.


## linguae.languages.italian module

Italian Class language


### _class_ linguae.languages.italian.Italian()
Bases: `Language`

Class Italian Language to centralize functions


#### Sentiment_()
python dictionary with the Italian Lexicon


* **Type**

    dict



#### sentiment(word)
Get the sentiment associated to a word.


* **Parameters**

    **word** (*string*) – String with the word to be queried.



* **Return type**

    Print the polarity of a word.



#### wordReference(word)
Open browser and query the WordReference dictionary


* **Parameters**

    **word** (*str*) – word


## linguae.languages.language module

Class Language


### _class_ linguae.languages.language.Language(name, code2, code3)
Bases: `object`

Class Language to centralize functions.


#### name()
Name of the language.


* **Type**

    str



#### code2()
2 letters abbreviation of the language.


* **Type**

    str



#### code3()
3 letters abbreviation of the language.


* **Type**

    str



#### spacyModel()
SpaCy model for the language selected.


* **Type**

    class spacy.lang



#### wordVectorModel()
A gensim model with the word vectors loaded.


* **Type**

    gensim KeyedVectors model



#### Bloom()

* **Type**

    a Pipeline object from the transformers package with the Bloom model loaded.



#### GPT()

* **Type**

    a Pipeline object from the transformers package with the GPT monolingual model loaded.



#### mGPT()

* **Type**

    a Pipeline object from the transformers package with the mGPT (multilingual GPT) model loaded.



#### tatoeba()
list of sentences from tatoeba site.


* **Type**

    list



#### BertMultilingual()

* **Type**

    a Pipeline object from the transformers package with the Bert multilingual model loaded.



#### XLMRoberta()

* **Type**

    a Pipeline object from the transformers package with the XLM-Roberta model loaded.



#### hyphenatorModel()
Hyphenator model.


* **Type**

    class hyphen.hyphenator.Hyphenator



#### sentenceVectorModel()
Sentence transformer model


* **Type**

    ‘sentence_transformers.SentenceTransformer.SentenceTransformer’ model.



#### tatoebaTensorsEmbeddings()

* **Type**

    tensor encoded by sentence_transformers.SentenceTransformer.SentenceTransformer model.



#### LLM()

* **Type**

    ‘langchain.llms.gpt4all.GPT4All’ large language model.



#### ConceptnetNumberbatch()

* **Type**

    gensim KeyedVectors model with the Conceptnet numberbatch vectors loaded.



#### audio(word)
Open browser and query Forvo audios.


* **Parameters**

    **word** (*str*) – word to be queried.



#### chatbot(train=True, feedback=False, readOnly=False)
Open a command line chatbot.

It uses the chatterbot package under the hood.

Press ctrl+c or ctrl+d to exit the function.


* **Parameters**

    
    * **train** (*bool** (**default=True**)*) – If True, the chatbot trains with the available data.
    If False, the chatbot doesn’t train.


    * **feedback** (*bool** (**defaul=False**)*) – If True, the chatbot ask you if the answer is coherent.
    If False, it doesn’t get the feedback.


    * **readOnly** (*bool** (**default=False**)*) – If True, it doesn’t save the user’s answers.
    If False, it saves the user’s answer in a database for future use.



#### conceptnet(word, num=20)
Query Conceptnet multilingual knowledge graph.


* **Parameters**

    
    * **word** (*str*) – word to be queried.


    * **num** (*integer*) – number of edges in the knowledge graph to be returned.



* **Returns**

    String with the concepts in the knowledge graph.



* **Return type**

    str



#### conceptnetSite(word)
Open the Conceptnet Site.


* **Parameters**

    **word** (*str*) – word to be queried.



#### concordance(word)
Return the concordances of a word


* **Parameters**

    **word** (*str*) – word



* **Returns**

    String with the text of the word concordances.



* **Return type**

    str



#### conjugation(verb)
Conjugate a verb.


* **Parameters**

    **verb** (*str*) – verb to be conjugated.



* **Returns**

    String with the verb conjugation in json format.



* **Return type**

    str



#### dbpediaEntityLink(sentence)
Link entities from sentence to dbpedia knowledge base.


* **Parameters**

    **sentence** (*str*) – Sentence to be queried.



* **Returns**

    string with the entities extracted from the sentence.



* **Return type**

    str



#### deleteBert()
Delete the Monolingual Bert Language model.


#### deleteBertMultilingual()
Delete the Multilingual Bert Language model.


#### deleteBloomModel()
Delete the Bloom Language model.


#### deleteConceptnetNumberbatch()
Delete the vectors of the conceptnet numberbatch


#### deleteGPTModel()
Delete the GPT Language model.


#### deleteLLM()
Delete the Large Language model.


#### deleteMGPTModel()
Delete the mGPT Language model.


#### deleteSentenceVectorModel()
Delete the Sentence Vector Model.


#### deleteTatoebaList()
Delete the tatoeba word list.


#### deleteWordVectorsModel()
Delete the word vectors model.


#### deleteXLMRoberta()
Delete the XLM Roberta Language model.


#### emmNewsBrief(num=None)
Return the news’ title from emm.newsbrief.eu using RSS feeds.


* **Parameters**

    **num** (*integer*) – Maximum number of news to be returned.



* **Returns**

    String with the titles of the news.



* **Return type**

    str



#### encodeSentences()
Computes sentence embeddings using of the tatoeba list of sentences.


#### fillMaskBert(maskedSentence)
Fill the mask tag on the masked Sentence.

It uses the monolingual Bert Model.


* **Parameters**

    **maskedSentence** (*str*) – The masked sentence to be used by the language model.



* **Returns**

    String with the words that fill the mask and their score.



* **Return type**

    str



#### fillMaskBertMultilingual(maskedSentence)
Fill the mask tag on the masked Sentence.

It uses the Multilingual Bert.


* **Parameters**

    **maskedSentence** (*str*) – The masked sentence to be used by the language model.



* **Returns**

    String with the words that fill the mask and their score.



* **Return type**

    str



#### fillMaskXLMRoberta(maskedSentence)
Fill the mask tag on the masked Sentence.


* **Parameters**

    **maskedSentence** (*str*) – The masked sentence to be used by the language model.



* **Returns**

    String with the words that fill the mask and their scores.



* **Return type**

    str



#### fillMaskmBert(maskedSentence)
Fill the mask tag on the masked Sentence.

It uses the Multilingual Bert.


* **Parameters**

    **maskedSentence** (*str*) – The masked sentence to be used by the language model.



* **Returns**

    String with the words that fill the mask and their score.



* **Return type**

    str



#### generateTextBloom(textSeed, textSize=80)
Generate texts using the Bloom language model.


* **Parameters**

    
    * **textSeed** (*str*) – The text to be used by the language model as a seed.


    * **textSize** (*integer*) – The number of words to be generated.



* **Returns**

    String with the seed text and all text generated.



* **Return type**

    str



#### generateTextGPT(textSeed, textSize=80)
Generate texts using the GPT language model.


* **Parameters**

    
    * **textSeed** (*str*) – The text to be used by the language model as a seed.


    * **textSize** (*integer*) – The number of words to be generated.



* **Returns**

    String with the seed text and all text generated.



* **Return type**

    str



#### generateTextGPTMultilingual(textSeed, textSize=80)
Generate texts using the multilingual GPT language model.


* **Parameters**

    
    * **textSeed** (*str*) – The text to be used by the language model as a seed.


    * **textSize** (*integer*) – The number of words to be generated.



* **Returns**

    String with the seed text and all text generated.



* **Return type**

    str



#### generateTextMGPT(textSeed, textSize=80)
Generate texts using the mGPT language model.


* **Parameters**

    
    * **textSeed** (*str*) – The text to be used by the language model as a seed.


    * **textSize** (*integer*) – The number of words to be generated.



* **Returns**

    String with the seed text and all text generated.



* **Return type**

    str



#### glosbeFrom(from_language, word)
Open browser and query word from the informed language using Glosbe dictionary.


* **Parameters**

    
    * **from_language** (*str*) – Language from the word that will be translated
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **word** (*str*) – word to be queried.



#### glosbeTo(to_language, word)
Open browser and query word to the informed language using Glosbe dictionary.


* **Parameters**

    
    * **to_language** (*str*) – Language that the text will be translated
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **word** (*str*) – word to be queried.



#### googleNews(num=None)
Return the news’ title from Google news using RSS feeds.


* **Parameters**

    **num** (*integer*) – Maximum number of news to be returned.



* **Returns**

    String with the titles of the news.



* **Return type**

    str



#### googleTranslateFrom(from_language, text)
Open browser and query Google translate site.


* **Parameters**

    
    * **from_language** (*str*) – Language that the text will be translated
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **text** (*str*) – Text to be translated



#### googleTranslateTo(to_language, text)
Open browser and query Google translate site.


* **Parameters**

    
    * **to_language** (*str*) – Language that the text will be translated
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **text** (*str*) – Text to be translated



#### image(query, websearch='google')
Open browser and query Images from Internet.


* **Parameters**

    
    * **query** (*str*) – 


    * **websearch** (*str*) – search engine to be used: google or duckduckgo
    deafault : google



#### lingueeFrom(from_language, word)
Open browser and query word from the informed language using Linguee dictionary.


* **Parameters**

    
    * **from_language** (*str*) – Language from the word that will be translated
    examples: ‘english’, ‘portuguese’, ‘spanish’, ‘french’


    * **word** (*str*) – word to be queried.



#### lingueeTo(to_language, word)
Open browser and query word to the informed language using Linguee dictionary.


* **Parameters**

    
    * **to_language** (*str*) – Language that the text will be translated
    examples: ‘english’, ‘portuguese’, ‘spanish’, ‘french’


    * **word** (*str*) – word to be queried.



#### llmChat()
Create a chat with the large language model.

The function opens a chat with the language model in the python terminal. Type “QUIT” to end the conversation.


#### llmDefinitions(word)
Print the definition of the word according the language model in the language asked.


* **Parameters**

    **word** (*str*) – The word that will be defined by the language model. It can be an expression.



#### llmStory(topic)
> Print a short story written by the language model about the specified topic and in the language asked.


* **Parameters**

    **topic** (*str*) – The topic of the story that will be written by the language model.



#### loadBark()
Load all suno-bark models.


#### loadConceptnetNumberbatch()
Load word vectors from the Conceptnet Numberbatch.

It uses the Conceptnet word embeddings and gensim KeyedVectors model.


#### loadLLM(model_path)
Load a large language model.


* **Parameters**

    **model_path** (*str*) – The path of the large language model.



#### loadTatoebaList()
Load the tatoeba word list.


#### loadWordVectorsModel()
Load the MUSE word vectors model.


#### nerSpacy(sentence)
Get entities from text using spaCy model.


* **Parameters**

    
    * **model** (*spacy.lang*) – SpaCy Language model. Load from linguae.parsing.parse.loadSpacyModel function


    * **sentence** (*str*) – Text to be parsed



* **Returns**

    String with the entities.



* **Return type**

    str



#### num2words(number)
This function takes a language and an integer between 0 and 999,999 and returns a string with the cardinal number spelling for that language.


* **Parameters**

    **number** (*int*) – The integer to be converted to words. Must be between 0 and 999,999.



* **Returns**

    **str**



* **Return type**

    A string with the cardinal number spelling in the languages asked.



#### parse(text)
Parse text using spaCy model.


* **Parameters**

    **sentence** (*str*) – Text to be parsed



* **Returns**

    String with with the token, pos, tags and dependencies in a table format.



* **Return type**

    str



#### playBark(text, voice=None)
Generate and play the audio from the text.


* **Parameters**

    
    * **text** (*str*) – The text that will be converted to audio.


    * **voice** (*str*) – The voice preset that the bark model will use to generate the sound. Default = None
    Ex: “en_speaker_0”, “en_speaker_1”, “en_speaker_2”, …, “en_speaker_9”,
    “es_speaker_0”, “es_speaker_1”, “es_speaker_2”, …, “es_speaker_9”,
    “pt_speaker_0”, “pt_speaker_1”, “pt_speaker_2”, …, “pt_speaker_9”,
    “it_speaker_0”, “it_speaker_1”, “it_speaker_2”, …, “it_speaker_9”,
    “fr_speaker_0”, “fr_speaker_1”, “fr_speaker_2”, …, “fr_speaker_9”,
    “de_speaker_0”, “de_speaker_1”, “de_speaker_2”, …, “de_speaker_9”.



#### ponsFrom(from_language, word)
Open browser and query word from the informed language using Pons dictionary.


* **Parameters**

    
    * **from_language** (*str*) – Language from the word that will be translated
    examples: ‘english’, ‘portuguese’, ‘spanish’, ‘french’


    * **word** (*str*) – word to be queried.



#### ponsTo(to_language, word)
Open browser and query word to the informed language using Pons dictionary.


* **Parameters**

    
    * **to_language** (*str*) – Language that the text will be translated
    examples: ‘english’, ‘portuguese’, ‘spanish’, ‘french’


    * **word** (*str*) – word to be queried.



#### similarConcepts(word, topn=20)
Get similar words with Conceptnet Numberbatch word embeddings.


* **Parameters**

    
    * **word** (*str*) – word to be queried.


    * **topn** (*int*) – The number of words to be returned.



* **Returns**

    String with the similar words.



* **Return type**

    str



#### similarSentences(querySentence, nrSentencesReturned=10)
Gives the most similar sentences from a query sentence using the sentence transformer model.


* **Parameters**

    
    * **querySentence** (*str*) – sentence to be queried


    * **nrSentencesReturned** (*int*) – number of sentences to be returned



* **Returns**

    String with the most similar sentences.



* **Return type**

    str



#### similarWords(word, otherLanguages=[])
Give the most similar words in each word vector model.


* **Parameters**

    
    * **word** (*str*) – word to be queried.


    * **otherLanguages** (*list** of **gensim KeyedVectors models in other languages*) – MUSE models from other languages loaded by the function loadWordVectors.



* **Returns**

    String with the similar words and their scores.



* **Return type**

    str



#### stem(token)
Stem a given token.


* **Parameters**

    **token** (*str*) – The word to be used in the task.



* **Returns**

    String with the root of the token.



* **Return type**

    str



#### syllables(word)
Split the given word in syllables.


* **Parameters**

    **word** (*str*) – word to be split



* **Returns**

    String with word’s syllables



* **Return type**

    str



#### tatoebaSite(text, languageTo=None)
Open browser and query tatoeba site.


* **Parameters**

    
    * **text** (*str*) – Text to be queried


    * **languageTo** (*str** (**optional**)*) – Language that the text will be translated
    example: ‘eng’, ‘por’, ‘spa’, ‘fre’, ‘deu’



#### textSamples(expression, num=20)
Return the text samples of an expression.


* **Parameters**

    
    * **expression** (*str*) – words


    * **num** (*integer*) – number of examples to show.



* **Returns**

    String with the examples of sentences with the given expression.



* **Return type**

    str



#### translateFrom(from_language, text)
Translate text from the informed language.


* **Parameters**

    
    * **from_language** (*str*) – Language that the text will be translated
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **text** (*str*) – Text to be translated



* **Returns**

    String with the text translated in the language of the class.



* **Return type**

    str



#### translateTo(to_language, text)
Translate text to the informed language.


* **Parameters**

    
    * **to_language** (*str*) – Language that the text will be translated
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **text** (*str*) – Text to be translated



* **Returns**

    String with the text translated in the language asked.



* **Return type**

    str



#### trimTatoebaList(NrSentences)
Trim the tatoeba list sentences


* **Parameters**

    **NrSentences** (*int*) – the new list’s number of sentences



#### tts(text)
Convert text to speech.

It uses the gTTS package under the hood.


* **Parameters**

    **text** (*str*) – Text to be convert



* **Return type**

    Stream of the sound generated by the converter.



#### verbix(verb)
Open browser and query the Verbix site.


* **Parameters**

    **verb** (*str*) – verb to be conjugated



#### wikipedia(query)
Query Wikipedia.


* **Parameters**

    **query** (*str*) – words to be queried.



* **Returns**

    String with the wikipedia page summary.



* **Return type**

    str



#### wiktionary(word)
Give definitions from Wiktionary.


* **Parameters**

    **word** (*str*) – word to be queried.



* **Returns**

    String with the definitions.



* **Return type**

    str



#### wiktionaryEnglish(word)
Give definitions from English Wiktionary.

English Wiktionary has the most words.


* **Parameters**

    **word** (*str*) – word to be queried.



* **Returns**

    String with the definitions.



* **Return type**

    str



#### wikwik(word)
Open browser and query wikwik site.


* **Parameters**

    **word** (*str*) – Word to be queried



#### wordFreq(word)
Get the frequency of word.


* **Parameters**

    **word** (*str*) – word to be queried.



* **Returns**

    String with with the number of frequency.



* **Return type**

    str


## linguae.languages.portuguese module

Portuguese Class language


### _class_ linguae.languages.portuguese.Portuguese()
Bases: `Language`

Class Portuguese Language to centralize functions


#### BertPortuguese()

* **Type**

    a Pipeline object from the transformers package with the Bloom model loaded



#### GPTPortuguese()

* **Type**

    a Pipeline object from the transformers package with the Bloom model loaded



#### Sentiment_()
python dictionary with the Portuguese Lexicon


* **Type**

    dict



#### deleteBertPortuguese()
Delete the Bert Portuguese Language model


#### deleteGPTPortugueseModel()
Delete the Portuguese GPT Language model


#### fillMaskBert(maskedSentence)
Fill the mask tag on the masked Sentence


* **Parameters**

    **maskedSentence** (*str*) – The masked sentence to be used by the language model.



* **Returns**

    String with the words that fill the mask and their score.



* **Return type**

    str



#### generateTextGPTPortuguese(textSeed, textSize=80)
Generate texts using the Portuguese GPT language model.


* **Parameters**

    
    * **textSeed** (*str*) – The text to be used by the language model as a seed.


    * **textSize** (*integer*) – The number of words to be generated.



* **Returns**

    String with the seed text and all text generated.



* **Return type**

    str



#### priberam(word)
Open browser and query the Portuguese Priberam dictionary


* **Parameters**

    **word** (*str*) – word



#### sentiment(word)
Get the sentiment associated to a word.


* **Parameters**

    **word** (*string*) – String with the word to be queried.



* **Return type**

    Print the polarity of a word.



#### sinonimos(word)
Open browser and query the Portuguese Sinonimos dictionary


* **Parameters**

    **word** (*str*) – word



#### stem(token)
Stem a given token.


* **Parameters**

    **token** (*str*) – The word to be used in the task.



* **Returns**

    String with the root of the token.



* **Return type**

    str


## linguae.languages.spanish module

Spanish Class language


### _class_ linguae.languages.spanish.Spanish()
Bases: `Language`

Class Spanish Language to centralize functions


#### BertSpanish()

* **Type**

    a Pipeline object from the transformers package with the Bloom model loaded



#### GPTSpanish()

* **Type**

    a Pipeline object from the transformers package with the Bloom model loaded



#### Sentiment_()
python dictionary with the Spanish Lexicon


* **Type**

    dict



#### deleteBertSpanish()
Delete the Bert Spanish Language model


#### deleteGPTSpanishModel()
Delete the Spanish GPT Language model


#### dialoGPT(numberOfLines=20)
Create a chatbot using the DialoGPT-medium model.

The code of the function was adapted from “[https://huggingface.co/microsoft/DialoGPT-medium](https://huggingface.co/microsoft/DialoGPT-medium)”.


* **Parameters**

    **numberOfLines** (*integer** (**default = 20**)*) – The number of questions/sentences to send to the chatbot.



#### dlerae(word)
Open browser and query the Diccionario de la lengua española


* **Parameters**

    **word** (*str*) – word



#### fillMaskBert(maskedSentence)
Fill the mask tag on the masked Sentence


* **Parameters**

    **maskedSentence** (*str*) – The masked sentence to be used by the language model.



* **Returns**

    String with the words that fill the mask and their score.



* **Return type**

    str



#### generateTextGPTSpanish(textSeed, textSize=80)
Generate texts using the Spanish GPT language model.


* **Parameters**

    
    * **textSeed** (*str*) – The text to be used by the language model as a seed.


    * **textSize** (*integer*) – The number of words to be generated.



* **Returns**

    String with the seed text and all text generated.



* **Return type**

    str



#### sentiment(word)
Get the sentiment associated to a word.


* **Parameters**

    **word** (*string*) – String with the word to be queried.



* **Return type**

    Print the polarity of a word.



#### wordReference(word)
Open browser and query the WordReference dictionary


* **Parameters**

    **word** (*str*) – word


## Module contents

Class Language
