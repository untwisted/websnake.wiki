When the server replies it is built a class instance of websnake.Response. Such a class holds
several attributes that are related to the response. The Response.headers is an instance of websnake.Headers.

The headers in the response contain information about encoding, cookies etc. In order to retrieve a given
header field one has to use the Headers.get method.

~~~python
def handle_done(request, response):
    print('Content-length:', response.headers.get('content-length'))
~~~

It also implements a __str__ and __repr__ method.

~~~python
def handle_done(request, response):
    print('Headers:', response)
~~~

The Response.headers attribute is not a dictionary despite of it using a dictionary internally to hold
the pairs of fields and values.

It is also important to mention that both calls below would return the same value. It is case insensitive.

1)

~~~python
response.headers.get('CONTENT_LENGTH')
~~~

2)

~~~python
response.headers.get('CONTENT_length')

~~~
