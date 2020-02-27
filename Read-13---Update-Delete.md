# Sending Form Data
- At its most basic, the web uses a client/server architecture that can be summarized as follows. A client (the web browser) sends a request to a server using the HTTP protocol. The server answers the request using the same protocol.
- On the client side, the <form> element defines how the data will be sent. All of its attributes are designed to let you configure the request to be sent when a user hits a submit button. The two most important attributes are action and method.
       - Attribute defines where the data gets sent. Its value must be a valid relative or absolute URL.
       - The method attribute defines how data is sent. The most common methods of form data transfer are the GET and POST methods.
 - The **GET** method is used by the browser to ask the server to send back a given resource.
- The **POST** method is the one the browser uses to talk to the server when asking for a response that takes into account the data provided in the body of the HTTP request. (Look at this data and send me back the correct result). If a form is sent using this method, the data is appended to the body of the HTTP request.
- Whichever HTTP method is chosen, the server receives a string that will be parsed in order to get the data as a list of key value pairs. The way you access the list depends on the development platform you use and on any specific frameworks you use with it.
## Sending files
 - Sending files with HTML forms is a special case. Because HTTP is a text protocol, there are special requirements for handling binary data.
- The enctype attribute lets you specify the value of the Content-Type HTTP header included in the request generated when the form is submitted. This header is important because it tells the server what kind of data is being sent. 
- Each time you send data to a server, you need to consider security. HTML forms are by far the most common server attack vectors. The problems never come from the HTML forms themselves - they come from how the server handles the data.

