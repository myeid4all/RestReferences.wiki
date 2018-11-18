**@HeaderParam**

The @javax.ws.rs.HeaderParam annotation is used to inject HTTP request header values.
```
@GET
   @Produces("text/html")
   public String get(@HeaderParam("Referer") String referer) {
     ...
   }
```
**Raw Headers**

Sometimes you need programmatic access to view all headers within the incoming request. As with UriInfo, you can use the @Context annotation to obtain an instance of HttpHeaders. Here’s an example:

```
 @GET
   @Produces("text/html")
   public String get(@Context HttpHeaders headers) {
      String referer = headers.getRequestHeader("Referer").get(0);
      for (String header : headers.getRequestHeaders().keySet())
      {
         System.out.println("This header was set: " + header);
      }
     ...
   }
```

**@CookieParam**

Servers can store state information in cookies on the client, and can retrieve that information when the client makes its next request. The @javax.ws.rs.CookieParam annotation allows you to inject cookies sent by a client request into your JAX-RS resource methods

If you need more information about the cookie other than its base value, you can instead inject a javax.ws.rs.core.Cookie object:
```
public String get(@CookieParam("customerId") Cookie custId) {
     ...
   }
```

You can also obtain a map of all cookies sent by the client by injecting a reference to javax.ws.rs.core.HttpHeaders:
```
@GET
   @Produces("text/html")
   public String get(@Context HttpHeaders headers) {
      for (String name : headers.getCookies().keySet())
      {
         Cookie cookie = headers.getCookies().get(name);
         System.out.println("Cookie: " +
                         name + "=" + cookie.getValue());
      }
     ...
   }
```

