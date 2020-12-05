The response object contains the method content that returns the response body. The encoding of 
the body is determined by the header in the response. Websnake automatically performs
the decoding of the response content. In case it fails it returns a byte string containing
the response body.


~~~python
def handle_response(request, response):
    print('Body:', response.content())

~~~