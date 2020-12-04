Welcome to the websnake wiki!

Websnake is a Web requests a tool to make life easier when handling more complex scenaries
when fetching content from the Web.

It is built on top of Untwisted Framework thus it takes some advantages of Untwisted event driven design.
Websnake users would feel more comfortable once a short description of Websnake classes were exposed.

Here it goes.

The class below is responsible for holding the Web Server content. It has data structures that are related
to the previously performed request.

~~~python
websnake.Response
~~~

This attribute holds the headers that were sent by the Web Server.

~~~python
Response.headers
~~~

The above attribute is an instance of the class.

~~~python
websnake.Headers
~~~


There is the class below that is a base class for all request methods in websnake.

~~~python
websnake.Request
~~~

Every Request instance is an event emitter, that means that when events happen then handles are called
with specific arguments to characterize the events itself. 

In Websnake a Web Server response code is  turned into an event thus it is possible to get handles 
mapped to specific response codes. 

Consider the situation that it is necessary to get a callback executed when a server responds with status 
code 400 and other handle to be called when the server responds with status code 200. 

Websnake makes it possible to be done in a simpler but powerful manner.

~~~python
request = Get(url) 
request.add_map('200', handle0)
request.add_map('400', handle1)
~~~

The class below is responsible for dealing with connections also parsing responses.

~~~
ResponseHandle
~~~

That is an extension that is responsible for receiving responses and firing its respective
events.

The class below makes a Get request.

~~~python
websnake.Get
~~~

The Post request.

~~~python
websnake.Post
~~~

The Put request.

~~~python
websnake.Put
~~~

The Delete request.

~~~python
websnake.Delete
~~~

The Head request.

~~~python
websnake.Head
~~~

The next class is used to take action when specific requests are finished.

~~~python
websnake.RequestPool
~~~

This one is used to dump json through a request.

~~~python
websnake.JSon
~~~


This one is used to send regular form encoded values.

~~~python
websnake.FormData
~~~

Used to perform basic authentication.

~~~python
websnake.BasicAuth
~~~

The token based authentication.


~~~python
websnake.TokenAuth
~~~
