+++
date = '2026-11-30T17:04:59+07:00'
draft = false
title = 'Understanding Web application'
categories = ["Blue-Team"]
tags = [ "website", "defender"]
summary = "Understanding the request and response header of web application"
+++

![sourced letsdefend.io web-application](image1.png)

The Internet are made by a bunch of web applications. And maybe the sole purpose of the internet is to have the world connected and internationalize everything, almost all companies have their own web address and big companies obviously have web address. 

## Objectives
- **Understanding HTTP communication**
- **Understanding HTTP requests**
- **Understanding HTTP response**

## Understanding HTTP Communication
To identify an anomaly we should know how web application work. In order to understand that, we need to know how application communicate with each other. Application communicate with each other using Hyper-Text Transfer Protocol (HTTP).

First of all we have to know about OSI model, OSI model is the standard protocols for technology to communicate with each other, in complete words, data travels across a networks from device to another using this protocol. There are 7 layers of OSI model and HTTP part of the seventh layer which is the Application protocol layer.

![OSI model](image.png)

HTTP connection is between the server and the client. First the client ask for a specific resource from the server. The server then receives the HTTP requests and send the (HTTP response) back to the client after passing the request through a certain controls and processes. The client device receives the response and displays the requested resource in an appropriate format. Below are the example.

![http connection](http.png)

## Understadning HTTP Requests
An HTTP requests is used to retrieve a specific resource from the server. This resource can be an HTML file, video, image, JSON data and etc...

All requests must be in the HTTP standard format so that web server can understand the requests. if the web server doesn't understand the format or doesn't recognize the requests, then it will return error to the user, or the web server may not be able to provide service (which is another type of attack).

![source letsdefend.io http requests](http_requests.png)

HTTP requests consists of request line, requests headers and request message body. the HTTP line consists of the HTTP methods and the resource requested from the server. The request headers consists of certain headers that the server will process. And the request message body, contains the data to be sent to the server.

1. **GET**: This is the requests line. The GET methods is for requesting resource from the server. The '/' indicate that it requested for the main page.
2. **HOST**: It shows the main domain of a web server, nowadays there are multiple domains from a single server and the Host indicate the owner of the domain.
3. **Cookie**: It store information of the client session. when web application want to store information in the client device, they will store it in the cookie. the cookie will store the client information when the client visited the web application again, they won't need to log back in.
4. **Upgrade-Insecure-Requests**: It indicates that the client want to communicate using encryption (SSL) 1 for True, 0 for False
5. **User-Agent**: It contains the information of the client web server and the client Operating system. web server use this to send specific HTTP response to the client. some response are different in displays,features or compatibility, these are up to the web application.
6. **Accept**: The type of data requested.
7. **Accepts-Encoding**: The type of encoding accepted by the client. you can usually find the name of the accepted encryption algorithm under this header.
8. **Accept-Language**: The client device requested language, the server will displays the language of the client device.
9. **Connection**: This will show how HTTP connection is maintained. for example if it says 'close' then the connection will be closed after receiving the response, if its "keep alive", this means that the connection is maintained.
10. **GAP/ EMPTY line**: This will be inserted between the message body and the request headers information to create a partition.
10. **Message-Body**: Any other data that is sent to the web application, will be inside here. If the "POST" paramters will be found here.

## HTTP Response
When a web server recieves a http request, the web server will send the client with the http response. It performs the necessary checks and processes and then send the requested resource to the client. there are many technologies and design so there is no standard processes. the server might pull data from the server database depending on what the requested resource is, but most important of all, The HTTP response must reach the client device.

HTTP reponse message contains the status line, Response headers and Response body. Status line contains the statis code, for example ("200" OK). The response headers must follows a strict standard. But web application can also invent any customs header they want. and the response body contains the requested resource.

If a client receives a HTTP respnse, there will usually be HTML code in the response body. And in the client borwser will be the content of the HTML code.

![source letsdefend.io http resposne](http_response.png)

let's examine the HTTP response from the image above.

### Status Code

- **100-199**:Informational response
- **200-299**:Successful response
- **300-399**:Redirection message
- **400-499**:Client error response
- **500-599**:Server error response

### Response Headers

1. **Date**: The exact time the server sent the http request to the client device.
2. **Connection**: This indicates how the connection is handled. just like HTTP request headers
3. **Server**: It informs about the operating system and the version of the server
4. **Last-Modified**: It provides information about when the requested resource was modified. This will be used by the caching mechanism
5. **Content-Type**: The type of the data being sent
6. **Content-Length**: The size of the data sent

### Response Body

The response body contains the resource that the client requested and web application sent.

![source letsdefend.io response body example](response_body.png)





