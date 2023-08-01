# linguae.LLM package

## Submodules

## linguae.LLM.LLM module

Module with functions for open source large language models


### linguae.LLM.LLM.llmChat(language, model)
Create a chat with the large language model.

It uses the langchain and the gpt4all packages.

It uses the models available in the gpt4all site.

The function opens a chat with the language model in the python terminal. Type “QUIT” to end the conversation.


* **Parameters**

    
    * **language** (*str*) – Language to be loaded.
    examples: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘it, ‘de’


    * **model** (*str** or **<class 'langchain.llms.gpt4all.GPT4All'>*) – You can pass the string with the path of the large language model.
    Or you can pass the model loaded by the function linguae.loadLLM.


### Examples

```python
>>> linguae.llmChat('en',"ggml-gpt4all-l13b-snoozy.bin")
>>> linguae.llmChat('pt',"wizardlm-13b-v1.1-superhot-8k.ggmlv3.q4_0.bin")
or
>>> llm = linguae.loadLLM('wizardLM-13B-Uncensored.ggmlv3.q4_0.bin')
>>> linguae.llmChat('es',llm)
```


### linguae.LLM.LLM.llmDefinitions(language, word, model)
Print the definition of the word according the language model in the language asked.

It uses the langchain and gpt4all package.


* **Parameters**

    
    * **language** (*str*) – Language to be used in the answer. Not always the LLM will respect this. Sometimes it answers in English.
    examples: ‘English’, ‘Portuguese’, ‘Spanish’, ‘French’, ‘Italian, ‘German’


    * **word** (*str*) – The word that will be defined by the language model. It can be an expression.


    * **model** (*str** or **<class 'langchain.llms.gpt4all.GPT4All'>*) – You can pass the string with the path of the large language model.
    Or you can pass the model loaded by the function linguae.loadLLM.


### Examples

```python
>>> linguae.llmDefinitions('English','language','wizardlm-13b-v1.1-superhot-8k.ggmlv3.q4_0.bin')
>>> linguae.llmDefinitions('Portuguese','aprender','wizardlm-13b-v1.1-superhot-8k.ggmlv3.q4_0.bin')
or
>>> llm = linguae.loadLLM('wizardLM-13B-Uncensored.ggmlv3.q4_0.bin')
>>> linguae.llmDefinitions('French', 'parole', llm)
```


### linguae.LLM.LLM.llmStory(language, topic, model)
Print a short story written by the language model about the specified topic and in the language asked.

It uses the langchain and gpt4all package.


* **Parameters**

    
    * **language** (*str*) – Language to be used in the answer. Not always the LLM will respect this. Sometimes it answers in English.
    examples: ‘English’, ‘Portuguese’, ‘Spanish’, ‘French’, ‘Italian, ‘German’


    * **topic** (*str*) – The topic of the story that will be written by the language model.


    * **model** (*str** or **<class 'langchain.llms.gpt4all.GPT4All'>*) – You can pass the string with the path of the large language model.
    Or you can pass the model loaded by the function linguae.loadLLM.


### Examples

```python
>>> linguae.llmStory('English','the colonization of Mars by Human kind.','wizardlm-13b-v1.1-superhot-8k.ggmlv3.q4_0.bin')
>>> linguae.llmStory('Portuguese',"the exploration of the Saturn's moons.",'wizardlm-13b-v1.1-superhot-8k.ggmlv3.q4_0.bin')
or
>>> llm = linguae.loadLLM('wizardLM-13B-Uncensored.ggmlv3.q4_0.bin')
>>> linguae.llmStory('French', 'the discover of an ancient language in a cave of the Moon', llm)
```


### linguae.LLM.LLM.loadLLM(model_path)
Load a large language model.

It uses the langchain and the gpt4all packages.


* **Parameters**

    **model_path** (*str*) – The path of the large language model.



* **Return type**

    <class ‘langchain.llms.gpt4all.GPT4All’>


### Examples

```python
>>> llmWizardlm = linguae.loadLLM("wizardlm-13b-v1.1-superhot-8k.ggmlv3.q4_0.bin")
>>> llmStableVicuna = linguae.loadLLM("ggml-stable-vicuna-13B.q4_2.bin")
>>> llmMPT = linguae.loadLLM("ggml-mpt-7b-instruct.bin")
```

## Module contents

Module with functions for open source large language models
