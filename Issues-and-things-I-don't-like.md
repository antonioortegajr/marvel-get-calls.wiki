Like every API I have enjoyed there is are issues and things I plain don't like. Here is a list of these regarding the still awesome Marvel API.

* 409 http status code over used. 409 is returned for the following errors: 
_Limit greater than 100.  _
_Limit invalid or below 1. _
_Invalid or unrecognized parameter. _
_Empty parameter. _
_Invalid or unrecognized ordering parameter. _
_Too many values sent to a multi-value list filter. _
_Invalid value passed to filter. _
Some more specific codes would be nice.


* Characters in comic array is often empty. Even when the it's an Iron Man comic the characters in the comic array is often empty. It appears this data is sporadically added to the database?


