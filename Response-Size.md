It is possible to limit the size for a given allowed response. The ResponseHandle class holds a static attribute MAX_SIZE.

~~~python
ResponseHandle.MAX_SIZE = 1024 ** 8
~~~

Just set your desired max size limit allowed for a response body by setting that attribute. When a given response
body size is greater than the defined value for MAX_SIZE it fires an ERROR event whose err argument is SIZE_ERR.

The error message can be retrieved by using the websnake.ERR_CODES dictionary as:

~~~python

def handle_err(request, response, err):
    print('Err msg:', ERR_CODES[err])
~~~
