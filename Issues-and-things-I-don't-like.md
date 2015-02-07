Like every API I have enjoyed there is are issues and things I plain don't like. Here is a list of these regarding the still awesome Marvel API.

* **409 http status code over used.** 409 is returned for the following errors: 
Limit greater than 100.
Limit invalid or below 1.
Invalid or unrecognized parameter.
Empty parameter.
Invalid or unrecognized ordering parameter.
Too many values sent to a multi-value list filter.
Invalid value passed to filter.
Some more specific codes would be nice.


* **Characters in comic array is often empty.** Even when the it's an Iron Man comic the characters in the comic array is often empty. It appears this data is sporadically added to the database? Example from a Spider-Man return:
 "characters": {
          "available": 0,
          "collectionURI": "http://gateway.marvel.com/v1/public/comics/52184/characters",
          "items": [],
          "returned": 0
        }




