The headers that are sent through a request are merely dictionaries holding pairs with 
a field and a value. There is a dictionary that holds default headers for requests. 

~~~python
websnake.default_headers = {
'user-agent':'Websnake', 
'accept-charset': 'ISO-8859-1,utf-8;q=0.7,*;q=0.7',
'connection':'close'}
~~~

All requests method allow passing extra headers to be sent to the server. When a given extra dictionary
that holds headers is passed then it updates the existing entries in the websnake.default_headers dictionary
to send to the server.

Thus for changing the header field User-Agent one could merely perform a request as:

~~~python
request = Get(url, headers={'user-agent': 'Chromium/...'})
~~~

