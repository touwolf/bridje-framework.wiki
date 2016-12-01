# Introduction

Bridje HTTP is a small lightweight http server based on netty.

```xml
    <dependencies>
        ....
        <dependency>
            <groupId>org.bridje</groupId>
            <artifactId>bridje-http</artifactId>
            <version>0.2.3</version>
        </dependency>
        ....
    </dependencies>
```

## Handlers

**Bridje HTTP** will take care of the http protocol but your application must handle the requests. The request are handled by a group of bridje-ioc Components that they implements the HttServerHandler interface. They receive an HttpServerContext object with holds the data for the current request and returns a boolean value indicating when ever the request was handled or not.

```java
@Component
@Priority(1)
class HelloHandler implements HttpServerHandler
{
    @Override
    public boolean handle(HttpServerContext context) throws IOException
    {
        HttpServerResponse resp = context.get(HttpServerResponse.class);
        resp.setStatusCode(200);
        try (OutputStreamWriter writer = new OutputStreamWriter(resp.getOutputStream()))
        {
            writer.append("<h1>Hello</h1>");
            writer.flush();
        }
        return true;            
    }
}
```

The previous example show how you can create a handler for your application, the handle method will be called by bridje http every time an http request hits the server, the handler will be instantiated only once and this object will handle all the request so you must take care of the multi-thread environment in with it will run.

## Handler Chain
Handler can be chained together using bridje ioc @InjectNext annotation like this:

```java
@Component
@Priority(1)
class Handler1 implements HttpServerHandler
{
    @InjectNext
    private HttpServerHandler nextHandler;

    @Override
    public boolean handle(HttpServerContext context) throws IOException
    {
        if(nextHandler != null)
        {
            return nextHandler.handle(context);
        }
        else
        {
            // no next handler found, the request must be handled by this object or it must return false.
        }
        return true;            
    }
}

@Component
@Priority(2)
class Handler2 implements HttpServerHandler
{
    @Override
    public boolean handle(HttpServerContext context) throws IOException
    {
        //output some results
        HttpServerResponse resp = context.get(HttpServerResponse.class);
        resp.setStatusCode(200);
        try (OutputStreamWriter writer = new OutputStreamWriter(resp.getOutputStream()))
        {
            writer.append("<h1>Hello</h1>");
            writer.flush();
        }
        return true;            
    }
}
```

In this example Handler1 has a priority of 1 and Handler2 has priority of 2 so what this means is that brije ioc 
will inject Handler1 in the internal RootHandler component provided by bridje http, and Handler2 will be injected into Handler1, so all the requests passed to this application will take this route.

HTTP Request: RootHandler (Priority 0) -> Handler1  (Priority 1) -> Handler2  (Priority 2)

You can add as many handlers as you wish, but take care of the @Priority annotation, the value you put in it will decide the order in witch the handlers will be chained. To avoid two handlers having the same priority, witch can cause that one of then is no injected, we advise you put numbers more separated 10, 20, 30. The priority value must be greater than 0 and can be up to Integer.MAX_VALUE.

## HttpServerContext 

All handlers receive a HttpServerContext object, This object holds all the data for the current request, the HttpServerContext  object is created for each request. The framework will provide two objects that you can use to control the request, those are HttpServerRequest and HttpServerResponse. You can obtain this objects from the context like this:

```java
    public boolean handle(HttpServerContext context) throws IOException
    {
        HttpServerRequest resp = context.get(HttpServerRequest.class);
        HttpServerResponse resp = context.get(HttpServerResponse.class);
    }
```

 * HttpServerRequest holds the request headers and body and provides useful methods to access all the http request data.
 * HttpServerResponse holds the data for the http response, you can use this object to set the response headers and render the body of the response.

You can put information in the HttpServerContext by using the set method like this:

```java
    public boolean handle(HttpServerContext context) throws IOException
    {
        MyData myData = new MyData();
        context.set(MyData.class, myData);
    }
```

The the same handler or any other handler in the chain can use the get method to retrieve the MyData instance.

```java
    public boolean handle(HttpServerContext context) throws IOException
    {
        MyData myData = context.get(MyData.class);
    }
```

The get method will return null if no instance of the class was put in the context previously.

## Configuration

To configure bridje http you can create an **http.xml** file in the **etc** virtual folder the file.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<http:http
    xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'
    xmlns:http='http://www.bridje.org/schemas/http-server'
    xsi:schemaLocation='http://www.bridje.org/schemas/http-server http://repo1.maven.org/maven2/org/bridje/bridje-http/0.2.2/bridje-http-0.2.2-config.xsd'>
    <http:name>My Server</http:name>
    <http:port>8080</http:port>
    <!-- Listen on all ips -->
    <http:listen></http:listen>
</http:http>
```

The framework specs that the http.xml file is in the etc virtual folder you can mount any folder to the etc virtual folder at runtime like this:

```java
Ioc.context().find(VfsService.class).mountFile("/etc", new File("path/to/my/config/folder"));
```