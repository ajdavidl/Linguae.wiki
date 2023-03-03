# linguae.news package

## Submodules

## linguae.news.news module

Module to bring news from RSS Feeds


### linguae.news.news.emmNewsBrief(language, num=None)
Return the news’ title from emm.newsbrief.eu using RSS feeds.


* **Parameters**

    
    * **language** (*str*) – Language of the news.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **num** (*integer*) – Maximum number of news to be returned.



* **Returns**

    String with the titles of the news.



* **Return type**

    str


### Examples

```python
>>> linguae.emmNewsBrief('en')
```

It’s possible to define the number of news

```python
>>> linguae.emmNewsBrief('en', 20)
```


### linguae.news.news.googleNews(language, num=None)
Return the news’ title from Google news using RSS feeds.


* **Parameters**

    
    * **language** (*str*) – Language of the news.
    example: ‘en’, ‘pt’, ‘es’, ‘fr’, ‘de’, ‘ro’, ‘ca’, ‘it’, ‘nl’


    * **num** (*integer*) – Maximum number of news to be returned.



* **Returns**

    String with the titles of the news.



* **Return type**

    str


### Examples

```python
>>> linguae.googleNews('en')
```

It’s possible to define the number of news

```python
>>> linguae.googleNews('en', 20)
```


### linguae.news.news.strip_html_tags(text)
Strip html tags in a given text.

It removes html tags like <p> and <a>.


* **Parameters**

    **text** (*str*) – Text to be cleaned.



* **Returns**

    String with the text cleaned.



* **Return type**

    str


## Module contents

Module to bring news from RSS Feeds
