# linguae.textGeneration package

## Submodules

## linguae.textGeneration.textGeneration module

Module to generate text using language models.


### linguae.textGeneration.textGeneration.generateText(modelPipeline, textSeed, textSize=80, numberSentences=1)
Generate text using a language model.

It receives the pipeline with the language model loaded;
It gives the text received as seed;
and generate the next words.

It uses the transformers pipeline model to generate text.


* **Parameters**

    
    * **modelPipeline** (*pipeline from transformers package with the model loaded.*) – 


    * **textSeed** (*str*) – The text to be used by the language model as a seed.


    * **textSize** (*integer*) – The number of words to be generated.


    * **numberSentences** (*integer*) – number of sentences to be generated.



* **Returns**

    String with the seed text and all text generated.



* **Return type**

    str


### Examples

```python
>>> pipelineGPTEng = linguae.loadGPTEnglish()
>>> linguae.generateText(pipelineGPTEng, "Learning languages is very important to ")
```

```python
>>> pipelineBloom = linguae.loadBloom()
>>> linguae.generateText(pipelineBloom, "Learning languages is very important to ")
```


### linguae.textGeneration.textGeneration.loadBloom()
Load Bloom Language model.

It uses the pipeline from transformers package.


* **Parameters**

    **parameters.** (*No*) – 



* **Return type**

    a Pipeline object from the transformers package with the Bloom model loaded.


### Examples

```python
>>> pipelineBloom = linguae.loadBloom()
```


### linguae.textGeneration.textGeneration.loadGPTEnglish()
Load English GPT2 Language model.

It uses the pipeline from transformers package.


* **Parameters**

    **parameters.** (*No*) – 



* **Return type**

    a Pipeline object from the transformers package with the Portuguese GPT model loaded.


### Examples

```python
>>> pipelineGPTEng = linguae.loadGPTEnglish()
```


### linguae.textGeneration.textGeneration.loadGPTPortuguese()
Load Portuguese GPT2 Language model.

It uses the pipeline from transformers package.


* **Parameters**

    **parameters.** (*No*) – 



* **Return type**

    a Pipeline object from the transformers package with the Portuguese GPT model loaded.


### Examples

```python
>>> pipelineGPTPor = linguae.loadGPTPortuguese()
```


### linguae.textGeneration.textGeneration.loadGPTSpanish()
Load Spanish GPT2 Language model.

It uses the pipeline from transformers package.


* **Parameters**

    **parameters.** (*No*) – 



* **Return type**

    a Pipeline object from the transformers package with the Portuguese GPT model loaded.


### Examples

```python
>>> pipelineGPTSpa = linguae.loadGPTSpanish()
```


### linguae.textGeneration.textGeneration.loadmGPT()
Load mGPT Language model.

It uses the pipeline from transformers package.


* **Parameters**

    **parameters.** (*No*) – 



* **Return type**

    a Pipeline object from the transformers package with the mGPT model loaded.


### Examples

```python
>>> pipelinemGPT = linguae.loadmGPT()
```

## Module contents

Module to generate text using language models.
