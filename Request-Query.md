All request classes in Websnake accept an argument args that is meant to be a dictionary
containing the request parameters or query.


~~~python
from websnake import Get, ResponseHandle, core, die

args = {
    'name': 'Iury',
    'age' : '20
}

request = Get('some-url', args=args)
request.add_map(ResponseHandle.DONE, lambda req, resp: die('Bye!'))

core.gear.mainloop()
~~~

The parameter args is accepted in the constructors of Post, Head, Get, Put and Delete.