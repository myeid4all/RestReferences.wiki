JAX-RS is a framework that focuses on applying Java annotations to plain Java objects. It has annotations to bind specific URI patterns and HTTP operations to individual methods of your Java class. It has parameter injection annotations so that you can easily pull in information from the HTTP request. It has message body readers and writers that allow you to decouple data format marshalling and unmarshalling from your Java data objects. It has exception mappers that can map an application-thrown exception to an HTTP response code and message. Finally, it has some nice facilities for HTTP content negotiation.

In JAX-RS, services can either be singletons or per-request objects. A singleton means that one and only one Java object services HTTP requests. Per-request means that a Java object is created to process each incoming request and is thrown away at the end of that request. Per-request also implies statelessness, as no service state is held between requests.

```
@Path("/people")
public class PeopleService {
    private Map<Integer, People> peopleDB = new ConcurrentHashMap<Integer, People>();
    private AtomicInteger peopleId = new AtomicInteger();

    @POST
    @Consumes(MediaType.APPLICATION_XML)
    public Response createPeople(InputStream is) {
        People people = new People();
        people.setId(peopleId.incrementAndGet());

        peopleDB.put(people.getId(), people);
        return Response.created(URI.create("/people/" + people.getId())).build();

    }
}
```
The @javax.ws.rs.Path annotation placed on the PeopleService class designates the class as a JAX-RS service. In JAX-RS, any non-JAX-RS-annotated parameter is considered to be a representation of the HTTP input request’s message body. In this case, we want access to the method body in its most basic form, an InputStream

> Note: Only one Java method parameter can represent the HTTP message body. This means any other parameters must be annotated with one of the JAX-RS annotations

```
@GET
    @Path("{id}")
    @Produces(MediaType.APPLICATION_XML)
    public StreamingOutput getCustomer(@PathParam("id") int id) {
        final People customer = peopleDB.get(id);
        if (customer == null) {
            throw new WebApplicationException(Response.Status.NOT_FOUND);
        }
        return new StreamingOutput() {
            public void write(OutputStream outputStream)
                    throws IOException, WebApplicationException {
                outputCustomer(outputStream, customer);
            }
        };
    }
```

javax.ws.rs.WebApplicationException. This exception will set the HTTP response code to 404, “Not Found,” meaning that the customer resource does not exist. We will write the response manually to the client through a java.io.OutputStream. In JAX-RS, when you want to do streaming manually, you must implement and return an instance of the javax.ws.rs.core.StreamingOutput interface from your JAX-RS method. StreamingOutput is a callback interface with one callback method, write()

> When the JAX-RS provider is ready to send an HTTP response body back over the network to the client, it will call back to the write() method we implemented to output the XML representation of our Customer object. In general, you will not use the StreamingOutput interface to output responses. In Chapter 6, you will see that JAX-RS has a bunch of nice content handlers that can automatically convert Java objects straight into the data format you are sending across the wire

**JAX-RS and Java Interfaces**
In JAX-RS, you are also allowed to define a Java interface that contains all your JAX-RS annotation metadata instead of applying all your annotations to your implementation class.

