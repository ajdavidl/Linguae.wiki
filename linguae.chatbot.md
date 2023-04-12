# linguae.chatbot package

## Submodules

## linguae.chatbot.chatbot module

Module to practice language with a chatbot.


### linguae.chatbot.chatbot.chatbot(language='en', train=True, feedback=False, readOnly=False)
Open a command line chatbot.

It uses the chatterbot package under the hood.

Press ctrl+c or ctrl+d to exit the function.


* **Parameters**

    
    * **language** (*str*) – Language of the chatbot.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’


    * **train** (*bool** (**default=True**)*) – If True, the chatbot trains with the available data.
    If False, the chatbot doesn’t train.


    * **feedback** (*bool** (**defaul=False**)*) – If True, the chatbot ask you if the answer is coherent.
    If False, it doesn’t get the feedback.


    * **readOnly** (*bool** (**default=False**)*) – If True, it doesn’t save the user’s answers.
    If False, it saves the user’s answer in a database for future use.


### Examples

```python
>>> linguae.chatbot("en")
List Trainer: [####################] 100%
Type something to begin...
You: Hi
Linguae:  Hi
You:
```

```python
>>> linguae.chatbot("pt")
List Trainer: [####################] 100%
Type something to begin...
You: Olá
Linguae:  Oi
You:
```

```python
>>> linguae.chatbot("es")
List Trainer: [####################] 100%
Type something to begin...
You: Hola
Linguae:  Hola
You:
```


### linguae.chatbot.chatbot.dialoGPT(language, numberOfLines=20)
Create a chatbot using the DialoGPT-medium model.

The code of the function was adapted from “[https://huggingface.co/microsoft/DialoGPT-medium](https://huggingface.co/microsoft/DialoGPT-medium)”.


* **Parameters**

    
    * **language** (*str*) – Language of the chatbot.
    example: ‘en’, ‘es’


    * **numberOfLines** (*integer** (**default = 20**)*) – The number of questions/sentences to send to the chatbot.


### Examples

```python
>>> linguae.dialoGPT("en")
>> User: Hi
DialoGPT: Hi!
>> User:
```

```python
>>> linguae.dialoGPT("es")
>> User: Hola
DialoGPT: hola
>> User:
```

## Module contents

Module to practice language with a chatbot.
